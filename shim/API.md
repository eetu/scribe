# shim API contract

The shim is a Python FastAPI service that wraps `mkb79/audible`. It speaks JSON on port 3004, and the backend is its only client.

- **Access.** Binding to loopback is the primary control. With `SHIM_TOKEN` set, every request except `/health` needs `Authorization: Bearer <token>` and gets 401 otherwise. The backend sends the token from `SCRIBE_SHIM_TOKEN`.
- **Storage.** All Audible state (tokens, RSA private key, cookies) lives in one encrypted file per account, `$SHIM_DATA_DIR/accounts/<account_id>.json`. `SHIM_PASSPHRASE` is the encryption secret.

The other settings are in [Configuration](../docs/configuration.md#shim).

---

## Account model

The shim holds any number of accounts. Each is scoped by `account_id = sha256(locale + ":" + customer_id)[:16]`, which is 16 hex characters. The customer id comes from Amazon after the login.

Auth file fields (mirrors `mkb79/audible.Authenticator.to_dict()`):

```
adp_token                       string  long-lived, device-bound, signing
device_private_key              string  RSA PEM, long-lived
access_token                    string  ~60 min
refresh_token                   string  ~1 yr
expires                         int     unix epoch when access_token dies
store_authentication_cookie     string
website_cookies                 object  Amazon session cookies
device_info                     object  marketplace + device metadata
customer_info                   object  account_id + name
locale_code                     string  us, uk, de, fr, jp, au, ca, it, in, es
with_username                   bool    legacy pre-Amazon Audible account
activation_bytes                string  deprecated, AAX-only
```

---

## Endpoints

### `GET /health`
Liveness. No deps touched.

```json
→ 200 { "ok": true, "version": "0.1.0", "audible_lib": "1.x.y" }
```

### `GET /accounts`
List local accounts.

```json
→ 200 [
  { "account_id": "ab12cd34ef567890", "locale": "us", "email_masked": "j***@example.com",
    "customer_name": "Jane Doe", "expires_at": 1748567890,
    "needs_refresh": false, "needs_relogin": false }
]
```

`needs_relogin` is always `false` here. Only a failed `/refresh` sets it. An account file that can't be read, for example because the passphrase is wrong, is left out of the list and logged.

### `POST /login/start`
Begin interactive login. Uses `from_login_external` flow — most robust for current Amazon push-approval default.

```json
← { "locale": "us", "with_username": false }

→ 200 { "session_id": "uuid",
        "open_url": "https://amazon.com/ap/signin?openid....",
        "instructions": "Open the URL in a browser. ..." }
→ 502 { "error": "timeout_building_oauth_url" | "login_start_failed", "detail": "..." }
```

An `email` field is accepted and ignored. The session expires after 15 minutes without a `/login/finish`.

### `POST /login/finish`
User pasted the redirect URL after Amazon completed.

```json
← { "session_id": "uuid",
    "redirect_url": "https://amazon.com/ap/maplanding?openid.oa2.authorization_code=..." }

→ 200 { "account_id": "ab12cd34ef567890", "customer_name": "Jane Doe", "locale": "us" }
→ 400 { "error": "unknown_session" | "login_failed" | "session_already_finished" | "no_result", "detail": "..." }
```

`login_failed` also covers a missing `SHIM_PASSPHRASE`, because the account file is written at this point.

### `POST /login/cancel`
Drop session_id state. Idempotent.

```json
← { "session_id": "uuid" }

→ 200 { "cancelled": true }    // false for an unknown session
```

### `POST /accounts/{account_id}/deregister`
Revoke device with Amazon + delete local file.

```json
→ 200 { "deregistered": true }
→ 502 { "error": "deregister_failed", "detail": "..." }
```

The local file is kept when Amazon refuses.

### `POST /accounts/{account_id}/refresh`
Force `refresh_access_token(force=True)`. Returns new expiry.

```json
→ 200 { "expires_at": 1748571490 }
→ 401 { "error": "refresh_failed", "needs_relogin": true }
```

### `GET /accounts/{account_id}/library`
List the account's library.

Query: `page` (default 1), `num_results` (default 50, max 1000), `status` (`Active`|`Revoked`, default both). Upstream errors return 502 `library_failed`.

```json
→ 200 {
  "total_results": 412,
  "page": 1,
  "items": [
    {
      "asin": "B0...",
      "title": "Book Title",
      "subtitle": "...",
      "authors": ["Author Name"],
      "narrators": ["Narrator Name"],
      "series": [{ "title": "Series Name", "sequence": "3" }],
      "runtime_length_min": 480,
      "release_date": "2024-03-15",
      "publisher_name": "...",
      "language": "english",
      "cover_url": "https://m.media-amazon.com/.../cover.jpg",
      "is_aaxc": true,
      "is_aax": false,                        // always false
      "is_listenable": true,
      "purchase_date": "2024-04-01T00:00:00Z",
      "status": "Active",
      "content_delivery_type": "MultiPartBook" | "SinglePartBook"
    }
  ]
}
```

Underlying call: `GET /1.0/library` with `response_groups=product_desc,product_attrs,media,series,product_extended_attrs,relationships,contributors,price`, `sort_by=-PurchaseDate`.

### `GET /accounts/{account_id}/books/{asin}/voucher`
Fetch AAXC license + content URL + chapters + voucher (decrypted key + iv).

Underlying: `POST /1.0/content/{asin}/licenserequest` body:
```json
{ "quality": "High",
  "consumption_type": "Download",
  "drm_type": "Adrm",
  "response_groups": "chapter_info,content_reference,certificate",
  "supported_media_features": {
    "codecs": ["mp4a.40.2", "mp4a.40.42", "ec+3", "ac-4"],
    "drm_types": ["Adrm"] } }
```

The shim decrypts the licence with mkb79's `audible.aescipher.decrypt_voucher_from_licenserequest` and returns:

```json
→ 200 {
  "asin": "B0...",
  "content_url": "https://download.audible.com/...AAX",
  "codec": "mp4a.40.2",
  "key": "0123456789abcdef0123456789abcdef",   // 32 hex, AES-128 key
  "iv":  "fedcba9876543210fedcba9876543210",   // 32 hex
  "chapters": [
    { "title": "Chapter 1", "length_ms": 1234567, "start_offset_ms": 0 }
  ],
  "runtime_length_ms": 17280000,
  "cover_url": null,                           // always null, covers come from /library
  "refresh_date": "2026-08-21T00:00:00Z"
}
→ 410 { "error": "license_not_granted", "detail": "<status>: <message>" }
→ 502 { "error": "voucher_failed" | "decrypt_helper_missing", "detail": "..." }
```

410 means that Audible refused the licence, for example because the title left the Plus catalogue. The backend treats it as final and doesn't retry.

### `GET /accounts/{account_id}/books/{asin}/metadata`
Chapter info + extended metadata (separate endpoint, useful when voucher already cached).

Underlying: `GET /1.0/content/{asin}/metadata?response_groups=chapter_info&chapter_titles_type=Flat&quality=High`.

```json
→ 200 { "chapters": [...], "runtime_length_ms": ..., "is_brand_intro_present": true }
→ 502 { "error": "metadata_failed", "detail": "..." }
```

### `GET /accounts/{account_id}/books/{asin}/pdf`
Not implemented. Always returns 404 `pdf_not_implemented`.

---

## Shared error shape

Errors are wrapped in FastAPI's `detail` key. The examples above show only the inner object.

```json
{ "detail": { "error": "snake_case_code", "detail": "human readable", "needs_relogin": false } }
```

The missing or wrong `SHIM_TOKEN` is the exception, with `{ "error": "unauthorized" }` and no wrapper. For upstream errors, `detail` is only the class name of the Python exception. The full message goes to the shim's log, because it can contain tokens or signed URLs. Login errors carry the message itself.

Status codes:
- 200: ok
- 400: the login could not be finished
- 401: wrong bearer token, or `refresh_failed` with `needs_relogin: true`
- 404: unknown account (`unknown_account`), or `/pdf`
- 410: Audible refused the licence
- 422: malformed request (FastAPI's own validation)
- 502: Amazon or Audible error

---

## Sequencing for scribe

```
new account:
  user picks a region
  POST /login/start → open_url + instructions, shown to the user
  user pastes the redirect URL
  POST /login/finish → account_id
  GET /accounts/{id}/library → fill scribe.db

download a book:
  GET /accounts/{id}/books/{asin}/voucher
  POST to press with { content_url, drm, asin, title, ... }
  scribe streams the result to the NAS

periodic:
  GET /accounts/{id}/library with a small num_results, newest first
```

Access tokens live about 60 minutes. `POST /accounts/{id}/refresh` is for a user's explicit request, and the polling loop doesn't call it.

---

## Not handled by shim

The backend owns the database, the polling schedule, the NAS paths and file names, sign-in and per-user isolation, and the audiobookshelf rescan. Press owns the download and ffmpeg. The pipeline is described in [CLAUDE.md](../CLAUDE.md).

---

## DRM field in press jobs

The press worker accepts both modern AAXC and legacy AAX DRM. The `drm`
field is a tagged union:

```json
{ "drm": "aaxc", "key_hex": "...", "iv_hex": "..." }
{ "drm": "aax",  "activation_bytes": "deadbeef" }
```

`activation_bytes` is the 8-hex-char account-wide secret used to
decrypt any AAX file purchased by a given Audible account. mkb79
exposes it via `auth.activation_bytes` once an account is registered.

`content_url` accepts `https://` (Audible CDN) or `file://` (local
path on the press host, for local testing without the CDN). Press rejects
`file://` unless `PRESS_ALLOW_FILE_URL=1`, because it lets a job read any
file on the press host.
