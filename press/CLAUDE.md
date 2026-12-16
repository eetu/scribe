# press — ffmpeg worker

axum 0.8 service. Receives JobSpecs from scribe over LAN (or loopback when
co-located), downloads AAXC from Audible CDN to local disk, decrypts +
remuxes to M4B via ffmpeg subprocess, exposes both
artifacts to scribe over HTTP, then cleans up on DELETE.

Runs on any LAN host — a separate box for headroom, or right on the Pi
alongside scribe. The ffmpeg step is a lossless remux (`-c copy`), not a
re-encode, so it's light enough that a Pi handles it; a dedicated host is
an optional throughput choice, not a requirement.

Stateless across restarts — any in-flight job on boot is lost and must be
re-enqueued by scribe.

## Routes

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | liveness |
| POST | `/jobs` | body: `shared::JobSpec` → `{ job_id }`. Starts work. |
| GET | `/jobs/{id}` | status snapshot |
| GET | `/jobs/{id}/sse` | progress events stream |
| GET | `/jobs/{id}/aaxc` | byte-stream raw AAXC (Content-Type: audio/vnd.audible.aaxc) |
| GET | `/jobs/{id}/m4b` | byte-stream final M4B (Content-Type: audio/mp4) |
| DELETE | `/jobs/{id}` | remove tmp files + state |

All non-`/health` routes require `Authorization: Bearer <PRESS_TOKEN>` when the
variable is set. Unset only logs a warning and turns the guard off.

## ffmpeg invocation

```
# AAXC
ffmpeg -hide_banner -loglevel error -nostdin \
       -audible_key $HEX_KEY -audible_iv $HEX_IV \
       -i raw.aaxc -c copy -movflags +faststart \
       -metadata title=... -metadata artist=... -metadata asin=... \
       -f mp4 out.m4b

# AAX: no +faststart, AVFoundation rejects the rewritten moov
ffmpeg ... -activation_bytes $BYTES -i raw.aaxc -c copy -metadata ... -f ipod out.m4b
```

`run_ffmpeg` in `src/ffmpeg.rs` has the full metadata list. `composer` holds the narrator,
which is what audiobookshelf and Apple Books expect. Press adds no chapters or cover of its
own: they survive only because `-c copy` keeps what the Audible file carries. The `chapters`
and `cover_url` fields of a job are unused.

## Concurrency

`PRESS_MAX_JOBS` (default 2). tokio semaphore around the ffmpeg
subprocess. Remux saturates a core and CDN downloads benefit from
sequencing, so keep this low on the Pi; raise it on a beefier host.

## Tmp layout

`PRESS_TMP_DIR` (default `/var/folders/.../scribe-press/`) — one
subdirectory per job: `{job_id}/raw.aaxc`, `{job_id}/out.m4b`,
`{job_id}/cover.jpg`. Deleted on DELETE; aged-out after 24h by background
sweep (in case scribe never DELETEs).

## Environment

| Var | Default | Purpose |
|---|---|---|
| `PRESS_BIND` | `127.0.0.1:3005` | listen address |
| `PRESS_TOKEN` | unset | bearer expected on Authorization header; unset = no auth, warns at boot |
| `PRESS_TMP_DIR` | `/var/folders/.../scribe-press/` | scratch root |
| `PRESS_MAX_JOBS` | `2` | concurrent jobs |
| `PRESS_ALLOW_FILE_URL` | `0` | accept `file://` content URLs (local testing only) |
| `FFMPEG_BIN` | `ffmpeg` | path to ffmpeg binary |
