# Local setup

How to go from a fresh clone to the site running locally with a small test library.

The site needs a **web library**: a folder of browser-ready videos plus a metadata file. It isn't in git. You rebuild it from the originals with [abridged-convert](https://github.com/blekmus/abridged-convert).

## 1. What you need

- [Go](https://go.dev/dl/) (version in `go.mod`), [Bun](https://bun.sh), [uv](https://docs.astral.sh/uv/), and `ffmpeg` with `ffprobe`
- The original archive: the `Abridged` folder on the external drive. It has `Series`, `Shots`, `Shorts`, `Songs`, `Other` and an `info.md` with its naming rules.
- About 3 GB free for the test library

## 2. Install and build

Clone both repos next to each other, then:

```sh
uv tool install -e ./abridged-convert
cd abridged-web
bun install
bun run build
```

Don't skip the build: the Go server won't compile until `frontend/dist` exists.

## 3. Make the test library

Set these two paths first. They work in both bash and fish.

```sh
export ORIGINALS="/path/to/Abridged"
export WEB="/path/to/web"
```

Then convert the test selection. Add `--dry-run` after `convert` to preview it.

```sh
abridged-convert convert "$ORIGINALS" "$WEB" \
  --entry "$ORIGINALS/Series/[2GS BootLegged] Fire Hoez" \
  --entry "$ORIGINALS/Series/[BlueDrakma] Fate Apocrabridged" \
  --entry "$ORIGINALS/Series/[PhatDogStudios] Sword Art Online Abridged One-Shots" \
  --entry "$ORIGINALS/Shorts/[AFY-Sama] Why Dark Skinned..." \
  --entry "$ORIGINALS/Shorts/[BlueDrakma] Fate Stay Night UBW - Hero" \
  --entry "$ORIGINALS/Shorts/[_Qnx] When Giorno's theme gets stuck in your head" \
  --entry "$ORIGINALS/Shorts/[acrytala] discombobulate" \
  --entry "$ORIGINALS/Shots/[Churlz] Meh-kaku city actorz" \
  --entry "$ORIGINALS/Shots/[Earl of Bassington] Black Butler Abridged Super Series - Book of Bukkake" \
  --entry "$ORIGINALS/Songs/[IDLEGLANCE] 9MM x LOLI SHIGURE UI" \
  --entry "$ORIGINALS/Songs/[~] AMVs/[Fain] More.mkv" \
  --entry "$ORIGINALS/Songs/[~] AMVs/[JocoBesT] Lose Control.mkv"
```

It lists the whole archive before converting anything, so expect a few silent minutes at the start, especially from WSL.

This also writes `.abridged-video-metadata.json` into `$WEB`, which the server reads at startup.

## 4. Run it

Run these in two terminals, from this repo:

```sh
ARCHIVE_ROOT="$WEB" go run .
```

```sh
bun run dev
```

Open the address `bun run dev` prints. It reloads as you edit the frontend and passes API, video, thumbnail and subtitle requests to the Go server on port 8080. `http://localhost:8080` shows the last `bun run build` instead.

`$WEB` only exists in the terminal where you set it. Restart the Go server after changing the library.

## The test selection

A small, hand-picked mix covering every type: 12 entries, 22 videos. Paths are relative to the `Abridged` folder.

| Type | Original | Videos | What it covers |
| --- | --- | --- | --- |
| Series | `Series/[2GS BootLegged] Fire Hoez` | 3 | Episodes with numbers but no titles |
| Series | `Series/[BlueDrakma] Fate Apocrabridged` | 7 | Titled episodes, a decimal episode (3.5), a 65-minute compilation, subtitles on episodes 1, 2 and 6 |
| Series | `Series/[PhatDogStudios] Sword Art Online Abridged One-Shots` | 3 | A WebM video (episode 1) next to MP4s, titled and untitled episodes together |
| Short | `Shorts/[AFY-Sama] Why Dark Skinned...` | 1 | A title ending in dots |
| Short | `Shorts/[BlueDrakma] Fate Stay Night UBW - Hero` | 1 | A creator who also has a series |
| Short | `Shorts/[_Qnx] When Giorno's theme gets stuck in your head` | 1 | An apostrophe, and a creator starting with an underscore |
| Short | `Shorts/[acrytala] discombobulate` | 1 | An all-lowercase name |
| Shot | `Shots/[Churlz] Meh-kaku city actorz` | 1 | A short title |
| Shot | `Shots/[Earl of Bassington] Black Butler Abridged Super Series - Book of Bukkake` | 1 | A very long title |
| Song | `Songs/[IDLEGLANCE] 9MM x LOLI SHIGURE UI` | 1 | A regular song |
| AMV | `Songs/[~] AMVs/[Fain] More.mkv` | 1 | AMVs: single files in the originals, moved to `Songs/AMV/<name>/1.mp4` |
| AMV | `Songs/[~] AMVs/[JocoBesT] Lose Control.mkv` | 1 | Same |

If you change the selection, update both this table and the command above.
