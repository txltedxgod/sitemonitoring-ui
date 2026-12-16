# Pulse — Моніторинг сайтів

[English](README.md) · [Українська](README.uk.md)

Сервіс моніторингу доступності сайтів з асинхронним бекендом на **FastAPI** (APScheduler, SQLAlchemy 2.0, SQLite, httpx) та однофайловим вебдашбордом **Pulse** (`app/static/pulse.html`).

## Можливості

- **Дашборд**: Загальна кількість сайтів, статуси онлайн/недоступний, аптайм за 24 години та графіки часу відповіді.
- **Деталі сайту**: Аптайм за 24 год / 7 дн. / весь час, діаграма затримки та історія перевірок.
- **Фоновий планувальник**: Періодичні перевірки через APScheduler і сповіщення в Telegram при зміні статусу.
- **Локалізація та теми**: Вбудований перемикач мови (EN/UK) і світла тема за замовчуванням із перемикачем темної теми (`localStorage`) у Pulse (`/ui`, `docs/index.html`) та класичному дашборді (`/`).
- **Автономний деморежим**: Відкриття `app/static/pulse.html` або `docs/index.html` напряму працює з локальними демоданими без бекенду.

## Швидкий запуск

Потрібен Python 3.11+.

```bash
cp .env.example .env
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Відкрийте `http://localhost:8000/ui` для дашборду Pulse, `http://localhost:8000/` для класичного дашборду або `http://localhost:8000/docs` для Swagger/OpenAPI.

Або через Docker Compose:

```bash
cp .env.example .env
docker compose up --build
```

## Тестування

```bash
pip install -r requirements-dev.txt
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
