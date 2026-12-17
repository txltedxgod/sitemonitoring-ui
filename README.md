# sitemonitoring-ui

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sitemonitoring-ui/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sitemonitoring-ui/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

A full-stack site uptime monitoring service built with an async **FastAPI** backend (APScheduler, SQLAlchemy 2.0, SQLite, httpx) and a single-file **Pulse** web dashboard (`app/static/pulse.html`).

## Highlights

- **Focused HTML codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `8` documented route(s) including `GET /sites`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
PULSE_UI.md
app/ (__init__.py, api.py, config.py, database.py...)
data/
docker-compose.yml
docs/ (index.html)
pyproject.toml
requirements-dev.txt
requirements.txt
tests/ (test_pulse_api_and_views.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /sites`
- `GET /sites/{site_id}`
- `POST /sites`
- `POST /sites/{site_id}/check-now`
- `DELETE /sites/{site_id}`
- `GET /health`
- `GET /ui`
- `GET /`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
