# sitemonitoring-ui

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sitemonitoring-ui/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sitemonitoring-ui/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Сервіс моніторингу доступності сайтів з асинхронним бекендом на **FastAPI** (APScheduler, SQLAlchemy 2.0, SQLite, httpx) та однофайловим вебдашбордом **Pulse** (`app/static/pulse.html`).

## Ключові особливості

- **Чітка структура на HTML** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `8` маршрутів, зокрема `GET /sites`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /sites`
- `GET /sites/{site_id}`
- `POST /sites`
- `POST /sites/{site_id}/check-now`
- `DELETE /sites/{site_id}`
- `GET /health`
- `GET /ui`
- `GET /`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
