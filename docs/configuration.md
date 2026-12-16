# Configuration

Every scribe service reads its settings from environment variables. For development each
service also reads a `.env` file in its own folder, and the `.env.example` beside it is a
starting point. The exception is the shim, which reads `shim/.env` only when you start it
with `uv run shim`. Under `just dev` it sees only the variables of your shell.

Put single quotes around any value that contains a space. The Rust services stop reading
`.env` at the first line they can't parse, and every setting after it is ignored without
a message.

## Backend

| Variable | Default | Meaning |
| --- | --- | --- |
| `SCRIBE_BIND` | `0.0.0.0:3003` | Address and port to listen on |
| `SCRIBE_DB_PATH` | `scribe.db` (image: `/data/scribe.db`) | SQLite database file |
| `SCRIBE_LIBRARY_DIR` | `/mnt/audiobooks/library` | Folder for the finished M4B files |
| `SCRIBE_ORIGINAL_DIR` | `/mnt/audiobooks/original` | Folder for the encrypted originals and their `.scribe.json` files |
| `SCRIBE_COVERS_DIR` | `covers` | Cached cover images |
| `STATIC_DIR` | `./dist` | Folder with the built web app |
| `SCRIBE_SHUTDOWN_GRACE_S` | `9` | Seconds that running requests get to finish at shutdown. Press and shelf read it too. Keep it below the stop timeout of your container runtime, which is 10 seconds in Podman |
| `RUST_LOG` | `info,scribe_backend=debug` | Log level |

### Connections to the other services

| Variable | Default | Meaning |
| --- | --- | --- |
| `SCRIBE_SHIM_URL` | `http://127.0.0.1:3004` | Address of the shim |
| `SCRIBE_SHIM_TOKEN` | not set | Must match the shim's `SHIM_TOKEN`, see [Shim](#shim) |
| `SCRIBE_PRESS_URL` | not set | Address of press. Downloads fail without it |
| `SCRIBE_PRESS_TOKEN` | not set | Must match press's `PRESS_TOKEN` |
| `SCRIBE_INTERNAL_URL` | not set | Address of the backend as press sees it. Converting a book again is disabled without it, also when press is on the same machine |
| `SCRIBE_SHELF_URL` | not set | Public address of shelf |
| `SCRIBE_SHELF_API_KEY` | not set | Must match shelf's `SHELF_API_KEY`. With both set, the settings page shows them to every signed-in user |
| `ABS_URL`, `ABS_TOKEN`, `ABS_LIBRARY_ID` | not set | The audiobookshelf library to rescan after a download. All three are needed |

### Sign-in settings

| Variable | Default | Meaning |
| --- | --- | --- |
| `SESSION_KEY` | none | Signs the session cookies: at least 64 bytes in hex, from `openssl rand -hex 64`. The backend refuses to start without it unless `DEV_AUTH=1`, in which case it makes up a new key at every start |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URL` | not set | The OpenID Connect provider. All four are needed |
| `DEV_AUTH` | `0` | `1` lets anyone sign in as any user without a password. For development only |

### Checking for purchases

scribe checks at uneven intervals and rests at night, to look like a person opening the
app.

| Variable | Default | Meaning |
| --- | --- | --- |
| `SCRIBE_POLL_INTERVAL_MIN` | `60` | Average minutes between checks |
| `SCRIBE_POLL_JITTER_PERCENT` | `50` | How much each interval varies, up or down |
| `SCRIBE_POLL_ACTIVE_HOUR_START` | `7` | First hour of the day when scribe checks |
| `SCRIBE_POLL_ACTIVE_HOUR_END` | `23` | Hour when it stops. Use the same value for both hours to check around the clock |
| `SCRIBE_AUTO_ENQUEUE` | `0` | `1` downloads new purchases automatically. Each user can override it in the settings view |

The hours are in the server's local time. The container image has no time zone data, so
they are in UTC there.

The settings view also has a poll interval for each user. It is saved but has no effect
yet, and `SCRIBE_POLL_INTERVAL_MIN` applies to everyone.

### The download queue

| Variable | Default | Meaning |
| --- | --- | --- |
| `SCRIBE_JOB_CONCURRENCY` | `1` | Books processed at the same time. Keep it at 1 on a Raspberry Pi |
| `SCRIBE_JOB_RETRY_MAX` | `3` | Retries after a temporary failure |
| `SCRIBE_JOB_INTERJOB_DELAY_S` | `60` | Pause after each book, in seconds |
| `SCRIBE_JOB_INTERJOB_JITTER_PERCENT` | `50` | How much the pause varies, up or down |

## File names

Two templates decide where files go, below the library folder and the originals folder:

```sh
SCRIBE_FILENAME_TEMPLATE_M4B='{author?}/{series_title?}/[#{series_num} - ]{title}/{title}.m4b'
SCRIBE_FILENAME_TEMPLATE_ORIGINAL='{author?}/{series_title?}/{title}-{asin}.aaxc'
```

These are the defaults. A book in a series ends up as `Author/Series/#03 - Title/Title.m4b`,
and a book on its own as `Author/Title/Title.m4b`.

| Placeholder | Value |
| --- | --- |
| `{title}` | Full title |
| `{short_title}` | Title up to the first ` - ` or ` (`, otherwise its first 64 characters |
| `{subtitle}` | Subtitle |
| `{author}`, `{authors}` | First author, or all of them separated by commas |
| `{narrator}` | First narrator |
| `{series_title}` | Series name |
| `{series_num}` | Number in the series, with two digits |
| `{asin}` | Audible's id for the book |
| `{year}` | Release year |

Two notations handle missing values. With a question mark, as in `{author?}`, the whole
folder level is left out when the value is empty. Square brackets drop only the text
inside them, so `[#{series_num} - ]` disappears for a book that isn't in a series.

scribe replaces characters that file systems don't allow, and removes "(Unabridged)" from
the end of names. If two editions would get the same M4B name, the second one gets its
ASIN added in brackets.

## Shim

| Variable | Default | Meaning |
| --- | --- | --- |
| `SHIM_PASSPHRASE` | none | Encrypts the Audible account files. Accounts can't be linked or read without it |
| `SHIM_DATA_DIR` | `./data` (image: `/data`) | The account files go to `accounts/` below this folder |
| `SHIM_TOKEN` | not set | When set, every request except `/health` needs it as a bearer token |
| `SHIM_HOST` | `127.0.0.1` (image: `0.0.0.0`) | Address to listen on |
| `SHIM_PORT` | `3004` | Port to listen on |
| `SHIM_RELOAD` | `1` (image: `0`) | Restarts the shim when its source changes |
| `SHIM_LOG` | `info` | Log level |
| `SHIM_DEV` | not set | `1` allows a missing passphrase by using one that is public in the source code. Never use it with a real Audible account |

With `SHIM_TOKEN` set, the backend can't currently refresh or unlink an account, because
those two requests are sent without the token.

## Press

| Variable | Default | Meaning |
| --- | --- | --- |
| `PRESS_BIND` | `127.0.0.1:3005` (image: `0.0.0.0:3005`) | Address and port to listen on |
| `PRESS_TOKEN` | not set | Bearer token for every request except `/health`. Press accepts anyone without it, and warns in its log |
| `PRESS_TMP_DIR` | `scribe-press` in the system's temporary folder | Working files. Each book is here in full, twice, while it is converted |
| `PRESS_MAX_JOBS` | `2` | Conversions at the same time |
| `FFMPEG_BIN` | `ffmpeg` | Path to ffmpeg |
| `PRESS_ALLOW_FILE_URL` | `0` | `1` lets a job read any file on the press machine. For local testing only |

## Shelf

| Variable | Default | Meaning |
| --- | --- | --- |
| `SHELF_API_KEY` | none | Key for the apps, from `openssl rand -hex 32`. Shelf refuses to start without it. To change the key, set a new one and restart |
| `SHELF_BIND` | `0.0.0.0:3006` | Address and port to listen on |
| `SHELF_DB_PATH` | `/data/scribe.db` | scribe's database, opened read-only |
| `SHELF_COVERS_DIR` | `/data/covers` | The same folder as `SCRIBE_COVERS_DIR` |
| `SHELF_LIBRARY_DIR` | `/mnt/audiobooks/audible/books` (image: `/library`) | Library folder reported to the apps. Audio is read from the path scribe recorded, see [Shelf](shelf.md#run-shelf) |
| `SHELF_LIBRARY_NAME` | `Audiobooks` | Library name shown in the apps |
