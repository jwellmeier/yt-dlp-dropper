# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A media downloader: a PySide6 system-tray GUI frontend (`app.py`, Windows) paired with a Dockerized Flask + yt-dlp backend (`backend/server.py`) that runs locally or on a home server. The frontend communicates with the backend over HTTP REST and Socket.IO for real-time progress events.

## Running the App

The backend can run on any Docker host. `docker-compose.yml` reads `HOST_PORT`, `DOWNLOAD_HOST_DIR` and `PUID`/`PGID` from an optional `.env`; with none, it uses the Windows defaults (port 5000, `%USERPROFILE%\OneDrive\Downloads\ytdlp`, root).

Remote (e.g. Unraid) — clone the repo on the server, then:
```bash
cp .env.unraid.example .env   # adjust port / download folder
docker compose -p yt-dlp-dropper up -d --build
```
Point the tray app at it with a persistent user env var:
```powershell
setx YTDLP_BACKEND_URL "http://<server>:<HOST_PORT>"
```

Local on Windows:
```powershell
docker compose up --build
python app.py   # defaults to http://127.0.0.1:5000
```

## Architecture

**Frontend (`app.py`)** — runs on Windows, no tests:
- `DownloadTask` — pure data model for a single download (id, url, status, progress, filename, error)
- `BackendClient(QObject)` — wraps `socketio.Client` in a daemon thread; exposes `submit_task`, `cancel_task`; emits `task_event` / `request_failed` Qt signals back to the UI thread
- `ProgressWindow(QMainWindow)` — owns `tasks: dict[id, DownloadTask]` and `widgets: dict[id, DownloadCardWidget]`; routes `download_event` socket payloads to `update_task`, which calls `_sync_widget_location` to move cards between the Active and Completed/Failed scroll areas
- `DropZone(QLabel)` — drag-and-drop target; emits `dropped(str)` for URLs and local file paths
- `DownloadCardWidget(QFrame)` — per-task card with progress bar, cancel/retry buttons; cancel/retry are Signals back to `ProgressWindow`

**Backend (`backend/server.py`)** — runs inside Docker:
- Flask app with Flask-SocketIO (`async_mode="threading"`)
- `active_tasks: dict[task_id, DownloadTask]` protected by `active_tasks_lock`
- `POST /download` — spawns a daemon thread running `download_worker`; returns 202 immediately
- `POST /cancel/<task_id>` — sets `task.cancelled` (a `threading.Event`); the progress hook raises `DownloadError("cancelled")` on next hook call
- `download_worker` uses `yt-dlp` with `make_progress_hook` which checks `task.is_cancelled()` and broadcasts `download_event` via Socket.IO to all clients
- Downloads land in `${DOWNLOAD_HOST_DIR}/ytdlp` on the host (default `%USERPROFILE%\OneDrive\Downloads\ytdlp`): `docker-compose.yml` bind-mounts that folder → `/output`, and the backend writes to `DOWNLOAD_DIR=/output/ytdlp` (created on startup via `mkdir(parents=True, exist_ok=True)`)
- Optional `FINAL_DIR` (enabled by `docker-compose.final.yml` via `COMPOSE_FILE` in `.env`, host folder `FINAL_HOST_DIR` → `/final`): after `ydl.download` returns, `move_to_final` moves the finished file there — rename if possible, else copy to `<name>.moving` + `os.replace` so media servers never see a partial file; clashes get a ` (n)` suffix. `DOWNLOAD_DIR` then only holds in-progress work

**Key data flow:** frontend drops URL → `POST /download` → backend emits `download_event` via Socket.IO → `BackendClient.on_download_event` fires `task_event` signal → `ProgressWindow.handle_task_event` updates model and widget

## Dependencies

Frontend (install in a venv):
```powershell
pip install -r requirements.txt  # PySide6, python-socketio, requests
```

Backend (inside Docker — no manual install needed):
- Flask, Flask-SocketIO, python-socketio, yt-dlp, ffmpeg (apt)

## Rebuild After Backend Changes

```powershell
docker compose up --build
```

The Dockerfile base image is `python:3.14-slim` with ffmpeg installed via apt.
