# backend — Pi-side scribe service

axum 0.8 service running on the raspi. Hosts the React UI, owns SQLite
state, talks to shim (loopback :3004) for Audible-side work, and
orchestrates scribe-press (HTTP+bearer; co-located or a separate LAN host) for ffmpeg.

## Routes

Mirrors `router()` in `src/routes.rs` — keep them in step.

| Method | Path | Notes |
|---|---|---|
| GET | `/status` | upstream health (shim + press + shelf), version, auth flags |
| GET | `/auth/login` | OIDC start (or DEV_AUTH cookie set) |
| GET | `/auth/callback` | OIDC return |
| POST | `/auth/logout` | clear session |
| GET | `/api/me` | session probe |
| GET PATCH | `/api/settings` | per-profile settings read / partial update |
| DELETE | `/api/settings/{key}` | reset one setting to its default |
| GET | `/api/accounts` | proxy GET shim /accounts |
| POST | `/api/accounts/login/start` | proxy POST shim /login/start |
| POST | `/api/accounts/login/finish` | proxy POST shim /login/finish |
| POST | `/api/accounts/{id}/refresh` | re-sync one Audible account |
| POST | `/api/accounts/{id}/deregister` | drop the account + its shim credentials |
| GET | `/api/library` | union of all accounts' books, joined with job state |
| POST | `/api/library/sync` | manual refresh trigger (full paginated walk) |
| POST | `/api/library/reconcile` | reconcile DB against what's on the NAS |
| POST | `/api/library/refresh` | re-fetch metadata for the whole library |
| GET | `/api/library/removed` | tombstoned books (snapshot title/authors/cover) |
| DELETE | `/api/books/{asin}` | remove book + tombstone it in `removed_books` |
| GET | `/api/books/{asin}/cover` | cached cover bytes, ETag + 304 |
| POST | `/api/books/{asin}/refresh` | re-fetch metadata for one book |
| POST | `/api/books/{asin}/purge` | forget book + jobs, clear tombstone — next sync re-adds it fresh |
| POST | `/api/books/{asin}/restore` | clear tombstone + re-sync that one book now (then detached reconcile) |
| GET | `/api/jobs` | recent jobs + active queue |
| POST | `/api/jobs` | enqueue download of a specific asin |
| POST | `/api/jobs/enqueue_all` | queue every Active book with no job row |
| GET | `/api/jobs/{id}/sse` | per-job progress stream |
| POST | `/api/jobs/{id}/cancel` | stop / dequeue |
| POST | `/api/jobs/{id}/reconvert` | re-run ffmpeg from the kept original |
| GET | `/internal/aaxc/{token}` | local AAXC bytes for press; one-shot path token, no session. Range-aware (206 + `Content-Range`) because press sizes the file with a `bytes=0-0` probe |
| * | anything else | SPA fallback — `ServeDir` over `STATIC_DIR`, `index.html` for unknown paths |

## SQLite schema

`SCHEMA` in `src/db.rs` is the source of truth, and the migrations for older databases are
next to it.

| Table | Key | Holds |
|---|---|---|
| `profile` | `id`, unique `user_sub` | one row per OIDC subject |
| `profile_settings` | `(profile_id, key)` | per-user overrides |
| `accounts` | `id` (shim's `account_id`) | Audible accounts, `profile_id` is the isolation boundary |
| `books` | `(asin, account_id)` | library metadata, probed audio quality, chapters |
| `jobs` | `id` (uuid) | downloads and the absolute paths of their files |
| `removed_books` | `(asin, account_id)` | tombstones, so a leftover sidecar can't bring a book back |

`shelf` reads `jobs.m4b_path` directly, so a changed path format breaks it.

## Polling loop

Mimics human library opens, not a scraper timer. Each tick computes the
next sleep as `base · (1 ± jitter)` where base = `SCRIBE_POLL_INTERVAL_MIN`
(default 60) and jitter = `SCRIBE_POLL_JITTER_PERCENT / 100` (default 0.5).
Outside the active window — `SCRIBE_POLL_ACTIVE_HOUR_START` to
`SCRIBE_POLL_ACTIVE_HOUR_END` (default 07:00–23:00 local) — the loop
sleeps until the next start with a random 0–30 min wake jitter so multiple
hosts don't pile on at the same minute.

Each tick: for each account, GET shim
`/library?num_results=10&sort_by=-PurchaseDate`, compare against
`MAX(purchase_date) WHERE account_id=?`, enqueue any new ASINs as jobs
when the owner profile's effective `auto_enqueue` is true. Manual
`/api/library/sync` does a full paginated walk and bypasses the timer.

## First deploy

Linking an Audible account runs `sync::full` in the background and
populates `books` for every Active title. **No jobs are auto-queued
for the existing backlog** — the poller's incremental tick fires
auto-enqueue only when it observes a *new* book purchase, and after
the full sync `MAX(purchase_date)` already covers everything visible
right now. Two choices for the backlog:

- **"download all"** button on the library page — one confirm dialog,
  queues every Active book that has no job row. Worker takes it from
  there at the throttled pace below.
- **Per-book download** — same code path, scoped to one ASIN.

After that, any future Audible purchase triggers auto-enqueue on the
next poll tick (provided `SCRIBE_AUTO_ENQUEUE=1`). When it fires it
catches the new book *and* any older books still missing a job, so
forgetting to "download all" on day one isn't terminal — buying
anything new sweeps the backlog in.

A 51 GB library is roughly 100–200 books; at the default inter-job
floor (30–90 s jitter) and ~1–3 min per book, expect the backlog to
trickle over **6–24 hours**. Worker concurrency stays at 1 so it never
bursts. Throughput is intentionally low so each voucher fetch + CDN
download looks like a deliberate user action rather than a scraper
window. Raise `SCRIBE_JOB_CONCURRENCY` and/or zero
`SCRIBE_JOB_INTERJOB_DELAY_S` if you need it faster on a private
deploy behind a stable Amazon session.

## Auth model

kanidm is the bouncer. Anyone kanidm admits gets a scribe profile
auto-created on first call to `/api/me`. No role distinction, no
admin/user split, no closed-registration env. Cookie payload is
`sub|email` signed with `SESSION_KEY`. Sessions survive restarts as
long as `SESSION_KEY` stays put; the v1 schema doesn't persist
sessions anywhere else.

OIDC discovery is **lazy + retried**, not done at boot. kanidm may boot
concurrently with scribe; a one-shot boot discovery that failed would
leave auth wedged until a manual restart (and `/status` would still
return 200). Instead the first `/auth/login` and every `/status` poll
route through `OidcLazy::ctx`, which discovers + caches on demand and
re-attempts while the issuer is down — so it self-heals once kanidm is
up, no restart needed. `/status` reports `oidc_configured` + `oidc_ready`
(it stays 200 either way; a 503 there would just make the orchestrator
kill a container that can recover on its own). While configured but not
yet reachable, `/auth/login` returns a retryable 503 in prod rather than
silently downgrading to DEV_AUTH.

Profile model holds one row per OIDC sub. Audible accounts hang off
`accounts.profile_id` — same profile can own multiple regions of the
same Audible identity, and per-account isolation in queries always
joins through `accounts.profile_id`.

## Future: multi-library

v1 hardwires the output paths (`SCRIBE_LIBRARY_DIR`, `SCRIBE_ORIGINAL_DIR`)
via env, so one deployment serves exactly one library. The household
multi-user case — every kanidm user gets their own audiobookshelf
library on the NAS — is a real roadmap item:

- new `libraries` table: `id, name, library_path, original_path,
  filename_template_m4b, filename_template_original`
- `profile.library_id` FK pinning each profile to a library
- IaC seeds rows (one per kanidm person) + creates the directories
- UI gains a library-create flow for new kanidm users to claim a
  library on first login
- per-library audiobookshelf scan path (one `Volume=...` per library
  in the ABS quadlet) so each user's library is its own ABS root

Not v1. Document so the next pass doesn't reach for the role/admin
machinery that was already torn out.

## Environment

`docs/configuration.md` lists every variable with its default. Two need care on deploy:

- `SCRIBE_SHUTDOWN_GRACE_S` (default 9, read by all three Rust binaries in
  `shared/src/shutdown.rs`) stays under podman's 10 s stop timeout. Raising it needs a
  matching `StopTimeout` in the quadlet, or podman SIGKILLs mid-drain.
- The active polling hours use `chrono::Local`. The scratch image has no tzdata, so they are
  UTC in the container.
