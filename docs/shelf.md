# Shelf

Shelf lets audiobookshelf apps browse and play scribe's library, so you don't have to run
an audiobookshelf server. It offers the read-only part of the audiobookshelf API that
such apps need, and reads everything from scribe's database. It is made for
[Listen This](https://github.com/eetu/listen-this), and other apps may ask for parts that
aren't there.

Listening progress is not stored in shelf. The app has to keep it.

## Who can see what

Shelf has one key, and the key opens the whole library. scribe itself shows each person
only the books from their own accounts, but anyone with the shelf key can see and
download the books of everyone in the household. scribe shows the key to every user who
signs in.

Cover images can be fetched without the key.

## Run shelf

Shelf needs three things from the machine where scribe runs:

- scribe's data folder, for the database and the covers. Mount it read-only.
- The library folder, at **the same path** as in the backend's container. scribe stores
  the full path of each M4B file, and shelf opens that path.
- A key in `SHELF_API_KEY`. Create it with `openssl rand -hex 32`.

Then set `SCRIBE_SHELF_URL` and `SCRIBE_SHELF_API_KEY` in the backend, and the settings
view shows both with a copy button. The backend works the same without shelf.

On your own machine, copy `shelf/.env.example` to `shelf/.env`, set the key, and point
`SHELF_DB_PATH` and `SHELF_COVERS_DIR` at the files in `backend/`. `just dev` doesn't
start shelf, so start it yourself:

```sh
cd shelf && cargo run
```

## Connect an app

Enter the address and the key from scribe's settings view in the app, as the server
address and the API key.

## API

Send the key as `Authorization: Bearer <key>`.

| Path | Answer |
| --- | --- |
| `GET /ping` | Shows that shelf is running. No key needed |
| `GET /api/me` | A fixed user with permission to read and download |
| `GET /api/libraries` | One library, named by `SHELF_LIBRARY_NAME` |
| `GET /api/libraries/{id}/items` | Downloaded books. `search` filters them, and `limit` and `page` divide the list. Everything is returned without a limit |
| `GET /api/items/{id}` | One book with a single audio track |
| `GET /api/items/{id}/file/{ino}` | The M4B file. Also takes the key as `?token=`, for players that can't send headers |
| `GET /api/items/{id}/cover` | The cover from scribe's cache, or from Audible if it isn't cached. No key needed |

An item's id is `<account_id>:<asin>`, so the US and UK editions of a book are separate
items. The `ino` is derived from that id, and apps should pass it on unchanged.

### Interrupted downloads

An app that loses its connection can continue where it stopped. Shelf answers a `Range`
request with 206 and `Content-Range`, and sends an accurate `Content-Length`, an `ETag`
and a `Last-Modified` date with every file. iOS throws away a half-finished download when
the last two are missing.

`If-Range` is supported too. If scribe has converted the book again in the meantime, the
app gets the whole new file instead of a mix of two versions.
