# Architecture

The full design, with Mermaid diagrams, is in [`docs/architecture.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/architecture.md). This page gives the layers at a glance.

## Layers

| Layer | Folder | Responsibility |
|---|---|---|
| Domain | `src/agriflow/domain/` | Plain data models: farms, fields, crops, readings. No input or output. |
| Repositories | `src/agriflow/repositories/` | Database access only. |
| Services | `src/agriflow/services/` | Business logic. Calls repositories and Claude. |
| API | `src/agriflow/api/` | FastAPI routes. Thin: they validate input and call a service. |
| Claude | `src/agriflow/claude/` | The only code that talks to Anthropic. Logs usage and cost. |
| Agents | `src/agriflow/agents/` | Tool definitions, prompts and the tool loop (Phases 5 to 10). |
| Forecasting | `src/agriflow/forecasting/` | Forecast and backtest code. No Claude involved. |
| Frontend | `frontend/` | React and Vite. Calls the API through a development proxy. |

## Rules that hold across the layers

- Every Claude call goes through `agriflow.claude.client`, so usage and cost are logged.
- Calculations are done in code, not by Claude. Claude explains the results.
- Database tests run against a separate test database, and the test suite never calls the API.
- Time-series readings are TimescaleDB hypertables. Each row carries a `source`, and simulated rows are labelled.

## Data stores

- **PostgreSQL 18** with **TimescaleDB** (readings, with compression and a two-year retention policy) and **pgvector** (document search).
- **Continuous aggregate** `soil_moisture_daily`, refreshed hourly.
