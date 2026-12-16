# Pulse — Site Monitoring

[English](README.md) · [Українська](README.uk.md)

A full-stack site uptime monitoring service built with an async **FastAPI** backend (APScheduler, SQLAlchemy 2.0, SQLite, httpx) and a single-file **Pulse** web dashboard (`app/static/pulse.html`).

## Features

- **Dashboard**: Total sites, online/down counters, 24h uptime, and inline response-time sparklines.
- **Site details**: 24h / 7d / all-time uptime, latency bar chart, and check history table.
- **Background scheduler**: Periodic checks via APScheduler with Telegram alerts on status changes.
- **Standalone demo mode**: Opening `app/static/pulse.html` directly runs with local demo data when no backend is configured.

## Quick start

```bash
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open `http://localhost:8000/ui` for the Pulse dashboard or `http://localhost:8000/docs` for Swagger/OpenAPI.

Or with Docker Compose:

```bash
docker compose up --build
```

## License

[MIT](LICENSE)
