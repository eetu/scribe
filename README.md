# scribe

scribe keeps a copy of your Audible library on your own server. It watches your Audible
accounts for new purchases, downloads each book, and turns it into a plain M4B file that
keeps its chapters and cover. An [audiobookshelf](https://www.audiobookshelf.org) server
picks the files up from there, and so can any other player that reads M4B. The original
downloads are archived in a folder of their own.

scribe removes the DRM from the books. Use it only on books you have bought, and within
your rights as the purchaser.

## Why it exists

OpenAudible does a similar job, but it is a desktop app with its own idea of how files
should be laid out, and it isn't open source. scribe runs without a desktop on a home
server, and you decide the folder and file names. Playback is left to audiobookshelf.

The conversion copies the audio as it is instead of encoding it again. The sound quality
stays the same, and a Raspberry Pi is fast enough for the job.

## Try it

You need Rust, Node, [uv](https://docs.astral.sh/uv/), [just](https://github.com/casey/just)
and ffmpeg. Yarn is included in the repository.

```sh
just install
cp backend/.env.example backend/.env
```

Edit `backend/.env` before you start:

- Set `SCRIBE_PRESS_URL` to `http://127.0.0.1:3005`.
- Point `SCRIBE_LIBRARY_DIR` and `SCRIBE_ORIGINAL_DIR` at two separate folders.
- Set `SCRIBE_BIND` to `127.0.0.1:3003`. Signing in needs no password in development, so
  the app should not be open to your network.

Then start everything with a passphrase of your choice:

```sh
SHIM_PASSPHRASE='a long secret' just dev
```

scribe encrypts your Audible sign-in with the passphrase, so use the same one every
time. Open <http://localhost:5173>, sign in and link an Audible account. Your books
appear in the library, and nothing is downloaded until you ask for it.

Files you downloaded from Audible some other way can't be imported yet.

## Documentation

- [Setting up a server](docs/setup.md): the services, the folders, sign-in, and bringing
  back a lost file
- [Configuration](docs/configuration.md): every setting and the file name templates
- [Shelf](docs/shelf.md): playing the library from audiobookshelf apps without an
  audiobookshelf server
- [Security](SECURITY.md): what protects your Audible account, and the known risks

## Develop

```sh
just check          # formatting, lint and types
just test           # Rust and Python tests
just e2e            # starts the real services and probes them
```

[CLAUDE.md](CLAUDE.md) describes how the code is organised, and
[shim/API.md](shim/API.md) is the contract between scribe and its Audible helper.
