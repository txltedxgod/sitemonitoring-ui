# Pulse — Моніторинг сайтів

[English](README.md) · [Українська](README.uk.md)

Сервіс моніторингу доступності сайтів з асинхронним бекендом на **FastAPI** (APScheduler, SQLAlchemy 2.0, SQLite, httpx) та однофайловим вебдашбордом **Pulse** (`app/static/pulse.html`).

## Можливості

- **Дашборд**: Загальна кількість сайтів, статуси онлайн/недоступний, аптайм за 24 години та графіки часу відповіді.
- **Деталі сайту**: Аптайм за 24 год / 7 дн. / весь час, діаграма затримки та історія перевірок.
- **Фоновий планувальник**: Періодичні перевірки через APScheduler і сповіщення в Telegram при зміні статусу.
- **Автономний деморежим**: Відкриття `app/static/pulse.html` напряму працює з локальними демоданими без бекенду.

## Швидкий запуск

```bash
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Відкрийте `http://localhost:8000/ui` для дашборду Pulse або `http://localhost:8000/docs` для Swagger/OpenAPI.

Або через Docker Compose:

```bash
docker compose up --build
```

## Ліцензія

[MIT](LICENSE)
