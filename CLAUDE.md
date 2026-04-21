# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A YouTube video downloader with a static HTML frontend and a Python/Flask backend. The UI is in Brazilian Portuguese.

## Current State

The working tree currently contains only:
- `index.html` — Static HTML form that submits a YouTube URL to a `/download` endpoint
- `script.py` — Standalone Hello World placeholder (not integrated)

The Flask backend (`app.py`, `requirements.txt`, `Procfile`) was previously removed. The form in `index.html` currently points to an external Replit service that no longer exists. To make the project functional, the backend needs to be recreated.

## Intended Architecture

**Backend** (`app.py`): Flask server with a single `GET /download` route that:
1. Accepts a `url` query parameter
2. Uses `pytube` to fetch the highest-resolution stream
3. Downloads it locally as `video.mp4`
4. Returns it via `send_file(..., as_attachment=True)`

**Frontend** (`index.html`): A plain HTML form that submits `?url=<youtube_url>` to the `/download` endpoint.

## Setup & Running

```bash
pip install flask pytube
python app.py          # runs on http://localhost:5000
```

The `index.html` form action must point to `http://localhost:5000/download` (or wherever Flask is running).

## Deployment

The project previously used a `Procfile` for Heroku:
```
web: python app.py
```
