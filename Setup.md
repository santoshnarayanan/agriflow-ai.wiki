# Setup

The full commands are in the [README](https://github.com/santoshnarayanan/agriflow-ai/blob/main/README.md). This page gives the order of steps and what each one is for.

## 1. Python environment

Python 3.11 or newer. Create a virtual environment and install the project with its development extras:

    python -m venv .venv
    .venv\Scripts\activate        (Windows; on macOS or Linux use: source .venv/bin/activate)
    pip install -e ".[dev]"

## 2. Keys

Copy `.env.example` to `.env` and add your keys: `ANTHROPIC_API_KEY` for Claude and `VOYAGE_API_KEY` for embeddings. Never commit `.env`.

## 3. Database

Run PostgreSQL 18 with TimescaleDB and pgvector in Podman, on port 5433. Create the test database and enable the extensions as the README describes. The test suite uses a separate database, `agriflow_test`.

Use `127.0.0.1`, not `localhost`. On Windows, `localhost` adds about ten seconds per connection.

## 4. Migrations

    python -m alembic upgrade head

## 5. Run the API

    uvicorn agriflow.api.main:app --reload

The interactive API documentation is at http://127.0.0.1:8000/docs.

## 6. Run the frontend

    cd frontend
    npm install
    npm run dev

Open http://localhost:5173.

## 7. Check the install

    pytest
    ruff check .

`pytest` makes no API calls, so it spends no credits. Database tests are skipped if the database is not running. A skipped test looks like a pass in the summary, so check the count.

## Optional: sample readings

    python scripts/seed_readings.py --days 60

This loads simulated soil, weather and irrigation data for the farms and fields in your database.
