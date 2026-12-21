# yt-dlp Dropper

A drag-and-drop video downloader: a PySide6 tray app on Windows sends URLs to a
Dockerized `yt-dlp` backend, which can run on the same PC or on a home server
(e.g. Unraid). Phones can queue downloads too — see [IPHONE_SETUP.md](IPHONE_SETUP.md).

## Architecture

- `backend/`: Flask + Flask-SocketIO server inside Docker (also serves a small
  PWA for phones)
- `app.py`: PySide6 tray app with drag/drop queue, progress, cancel/retry, and
  socket updates

## Setup

### Option A — backend on a server (e.g. Unraid)

1. On the server, clone the repo and configure it:
   ```bash
   git clone https://github.com/jwellmeier/yt-dlp-dropper.git
   cd yt-dlp-dropper
   cp .env.unraid.example .env   # then edit port and folders
   docker compose -p yt-dlp-dropper up -d --build
   ```
   The first build takes a few minutes (it installs ffmpeg and deno).
2. On Windows, point the tray app at the server (persists across reboots;
   restart the app afterwards):
   ```powershell
   setx YTDLP_BACKEND_URL "http://<server>:<HOST_PORT>"
   ```
3. Update later with:
   ```bash
   git pull && docker compose -p yt-dlp-dropper up -d --build
   ```

### Option B — backend on the Windows PC

1. Start the backend from the project root:
   ```powershell
   docker compose up --build
   ```
2. Run the tray app (defaults to `http://127.0.0.1:5000`):
   ```powershell
   python app.py
   ```

Then drag URLs or file paths into the app window.

## Configuration

`docker-compose.yml` reads these optional settings from a `.env` file next to
it. With no `.env`, it behaves like Option B's defaults.

| Variable | Default | Meaning |
|---|---|---|
| `HOST_PORT` | `5000` | Port the backend is published on |
| `DOWNLOAD_HOST_DIR` | `%USERPROFILE%\OneDrive\Downloads` | Host folder mounted as `/output`; downloads go to its `ytdlp` subfolder |
| `PUID` / `PGID` | `0` / `0` (root) | User the container runs as; on Unraid use `99` / `100` so files match the shares |
| `COMPOSE_FILE` | — | Set to `docker-compose.yml:docker-compose.final.yml` to turn on the library move below |
| `FINAL_HOST_DIR` | — | Library folder that finished files are moved into (needs the line above) |

The tray app reads `YTDLP_BACKEND_URL` (default `http://127.0.0.1:5000`).

## Where downloads land

The backend downloads into `DOWNLOAD_HOST_DIR/ytdlp`, creating that folder on
startup if needed.

If the library move is turned on (`COMPOSE_FILE` + `FINAL_HOST_DIR`), each file
is moved into `FINAL_HOST_DIR` once downloading, merging and converting are all
done, so the download folder only holds work in progress. The move copies to a
temporary `.moving` name and renames it at the end, so media servers like Plex
or Jellyfin never pick up a half-written file. If a file with the same name is
already there, the new one gets a ` (1)` suffix instead of replacing it.

## Output format

The backend requests mp4-native streams and merges to an `.mp4` container
(`bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best` with
`merge_output_format="mp4"`). This avoids the `.webm` output you get when
AV1 video is paired with Opus audio.

## Important: always start with Compose

Start the backend with `docker compose` **from the project root** so the folder
mounts and `.env` settings are applied. Don't start the container from Docker
Desktop's "Run" button, Unraid's Docker tab, or a bare `docker run`: without
the bind mounts, downloads stay inside the container and never reach your
folders. On Windows, run it from a normal PowerShell session so `USERPROFILE`
is set.

Rebuild after any backend change so the container isn't running stale code
(add `-p yt-dlp-dropper -d` on a server):

```powershell
docker compose up --build
```
