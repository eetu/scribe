# Setting up scribe on a server

scribe is made of small services that talk to each other over HTTP. This guide starts
them one by one, links an Audible account and downloads the first books.
[Configuration](configuration.md) lists every setting mentioned here.

| Service | Image | Port | What it does |
| --- | --- | --- | --- |
| backend | `ghcr.io/eetu/scribe` | 3003 | The web app, the library database and the download queue |
| shim | `ghcr.io/eetu/scribe-shim` | 3004 | Signs in to Audible and fetches the library and the keys |
| press | `ghcr.io/eetu/scribe-press` | 3005 | Downloads each book and converts it with ffmpeg |
| shelf | `ghcr.io/eetu/scribe-shelf` | 3006 | Optional: serves the library to audiobookshelf apps |

CI publishes the images for 64-bit ARM only, tagged `main`. On other machines, build them
from the `Dockerfile`, which has a target for each service: `runner`, `shim-runner`,
`press-runner` and `shelf-runner`. The containers run as user 1000, so that user must be
able to write to the folders you mount.

[eetu/raspi](https://github.com/eetu/raspi) is a working example. It deploys the backend,
shim and shelf to a Raspberry Pi with Podman.

## Prepare two folders

scribe writes to two separate trees, usually on a NAS share mounted on the server:

- `SCRIBE_LIBRARY_DIR` gets the finished M4B files. Point audiobookshelf at this folder
  and no other.
- `SCRIBE_ORIGINAL_DIR` gets the encrypted originals, each with a small `.scribe.json`
  file beside it. Never let audiobookshelf scan this one.

The `.scribe.json` file records what the book is and where its files are, and it holds
the key that decrypts the original. Include the originals in your backups, and don't
share the folder.

## Start the shim

The shim holds your Audible sign-in, so nothing but the backend should reach it. The
image listens on all interfaces. Set `SHIM_HOST=127.0.0.1` if the container shares the
host's network, and don't publish its port to your LAN.

Set `SHIM_PASSPHRASE` to a long random string and keep a copy of it. The shim encrypts
the account files in `/data` with it, and can't read them again without it. If it is
missing, the shim still starts, but linking an account fails at the last step.

## Start press

Give press a secret in `PRESS_TOKEN`:

```sh
openssl rand -hex 32
```

Without a token press accepts requests from anyone who can reach it, and only writes a
warning to its log. The image listens on all interfaces, so set the token even when press
runs on the same machine.

The work is light enough for a Raspberry Pi. [Press on another
machine](#press-on-another-machine) explains how to move it elsewhere.

## Start the backend

These settings are needed on a server:

| Setting | Value |
| --- | --- |
| `SCRIBE_PRESS_URL` | Where press answers, such as `http://127.0.0.1:3005` |
| `SCRIBE_PRESS_TOKEN` | The same secret as `PRESS_TOKEN` |
| `SCRIBE_INTERNAL_URL` | Where press reaches the backend, such as `http://127.0.0.1:3003` |
| `SCRIBE_LIBRARY_DIR`, `SCRIBE_ORIGINAL_DIR` | The two folders |
| `SESSION_KEY` | The output of `openssl rand -hex 64` |
| `OIDC_*` | Your sign-in provider, see below |

If the containers don't share the host's network, also set `SCRIBE_SHIM_URL` to the shim's
address. The default is `http://127.0.0.1:3004`.

The database is at `/data/scribe.db` in the container. Set `SCRIBE_COVERS_DIR` to
`/data/covers` to keep the cover images beside it.

### Sign-in

scribe has no passwords of its own. It sends people to an OpenID Connect provider such as
[kanidm](https://kanidm.com), and everyone the provider lets in gets a library of their
own. Register scribe there with the redirect address `https://<your-scribe>/auth/callback`
and fill in the four `OIDC_*` settings.

The provider may start after scribe. Until it answers, signing in returns an error that
goes away on its own. `/status` shows `oidc_configured` and `oidc_ready`.

Never set `DEV_AUTH=1` on a server. It lets anyone who can open the page sign in as any
user.

### Rescans in audiobookshelf

With `ABS_URL`, `ABS_TOKEN` and `ABS_LIBRARY_ID` set, scribe asks audiobookshelf to
rescan the library after every download. If one of them is missing, the rescan is skipped
without a warning.

## Link an account and download

1. Sign in, open **accounts** and choose the region of your Audible account.
2. Open the Amazon link and sign in there. The last page looks broken, which is
   expected. Copy its whole address and paste it into scribe.
3. Wait for the library to fill. Nothing is downloaded at this point.
4. Press **download all** on the library page, or pick single books.

The queue is slow on purpose, so that the downloads look like a person using the app. By
default it waits 30 to 90 seconds after each book, and a library of 200 books can take
most of a day.

To download new purchases automatically, turn on auto-enqueue in **settings**, or for
everyone with `SCRIBE_AUTO_ENQUEUE=1`. The first new purchase on an account also queues
every older book on it that you haven't downloaded yet.

## Press on another machine

Press can run on any machine in your network. Three things change:

- Set `SCRIBE_PRESS_URL` to that machine's address. Put a reverse proxy with TLS in front
  of press, because the requests carry the token and the decryption keys.
- Set `SCRIBE_INTERNAL_URL` to the server's LAN address, such as
  `http://<scribe-lan-ip>:3003`, and let the backend listen there with
  `SCRIBE_BIND=0.0.0.0:3003`, which is the default.
- Open port 3003 on the server to the press machine. With UFW:

  ```sh
  sudo ufw allow from <press-host-ip> to any port 3003 proto tcp comment 'scribe reconvert from press'
  ```

Downloads work without the last two. They are needed for converting a book again, because
press then fetches the original from scribe.

## Bring back a missing book

If an M4B file disappears from the library folder, scribe marks the book as `missing` and
shows a **re-convert** button. It makes the file again from the archived original, and
doesn't download anything from Audible. That works even after Audible has withdrawn the
book, as long as the key is in the `.scribe.json` file.

Converting again needs `SCRIBE_INTERNAL_URL`, even when press runs on the same machine.
When the original is gone too, download the book again.

A lost database doesn't cost you the downloads either. At startup, scribe reads the
`.scribe.json` files and marks the books it finds as downloaded. The same scan corrects
the recorded paths if you have moved the folders.
