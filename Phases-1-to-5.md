# Phases 1 to 5: foundation, database, API and first chat

_Last updated 18 December 2026, describing `main` at commit `c2304dc`. The full record is in [`docs/phases.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/phases.md)._

These five phases built the base the later work depends on: a project layout, the database, the layers between them, the HTTP API, and the first screen. Nothing in them uses Claude for data, except the chat in Phase 5.

## How the pieces connect

    React screen  ->  HTTP route  ->  service  ->  repository  ->  PostgreSQL
                                        |
                                        +--> Claude (chat only)

- **Routes** (`src/agriflow/api/routes/`) validate the request and call a service. They hold no business rules.
- **Services** (`src/agriflow/services/`) hold the rules and raise `NotFoundError` or `BusinessRuleError`. The API maps these to 404 and 422.
- **Repositories** (`src/agriflow/repositories/`) are the only code that runs SQL. They return domain models, never database rows.
- **Domain models** (`src/agriflow/domain/`) are plain Pydantic classes with no input or output.
- **Claude** is reached only through `agriflow.claude.client`, which logs usage and cost.

---

## Phase 1: Scaffold and first call

**Goal:** a clean base for every later phase, and proof that the Claude connection works.

**Built**
- The `src/agriflow/` package layout.
- `config.py`: every setting and model ID in one place.
- `claude/client.py`: the single Anthropic client, with usage and cost logging.
- `claude/mock.py`: offline replies for tests.
- `scripts/hello_claude.py`: one Haiku 5.5 call that prints the answer and its cost.

**Checked:** tests run with no network. The first call returned an answer from `claude-haiku-5-5` with `stop_reason: end_turn`.

---

## Phase 2: Database and domain

**Goal:** store farms, fields and crops in PostgreSQL 18, with rules that protect the data.

**Connections:** domain models → SQLAlchemy tables (`src/agriflow/db/`) → Alembic migration `create farms fields crops`.

**Built**
- Farm, Field and Crop models. A field's area must be above zero. A crop's harvest cannot come before its sowing.
- The database runs in Podman on port **5433**, so it doesn't clash with a native install on 5432.
- A separate test database, `agriflow_test`, so tests never touch development data.

**Checked:** 13 tests passed (6 domain, 4 database, 3 Claude client). Deleting a farm removes its fields and crops. Lint was clean.

**Decisions**
- Connect with `127.0.0.1`, not `localhost`. On Windows, `localhost` added about ten seconds per connection.
- `.env.example` and `config.py` both hold the database address, so they must be kept in step.

---

## Phase 3: Repository and service layer

**Goal:** separate data access from business rules, so the API and Claude share the same logic.

**Connections:** services (`FarmService`, `FieldService`, `CropService`) → repositories (`FarmRepository`, `FieldRepository`, `CropRepository`) → database.

**Rules held in the services**
- A field must belong to an existing farm.
- A crop must be planted in an existing field.
- Harvest cannot come before sowing.
- A field's area must stay above zero on update.

**Checked:** 27 tests passed in total. Ten service tests use in-memory fake repositories, so they need no database. Four repository tests use the test database.

**Decision:** services raise domain errors, not HTTP errors. The business layer stays free of web code.

---

## Phase 4: API

**Goal:** expose the farm data over HTTP.

**Connections:** routes in `src/agriflow/api/routes/` → services, through the dependencies in `api/deps.py`, which open one database session per request.

**Endpoints**

| Method | Path | Result |
|---|---|---|
| POST | `/farms` | Create a farm (201) |
| GET | `/farms` | List farms |
| GET, PUT, DELETE | `/farms/{id}` | Read, rename, delete (204) |
| POST, GET | `/farms/{id}/fields` | Create (201), list fields |
| GET, PUT, DELETE | `/fields/{id}` | Read, update, delete (204) |
| POST, GET | `/fields/{id}/crops` | Plant (201), list crops |
| GET, DELETE | `/crops/{id}` | Read, remove (204) |
| GET | `/health` | Status and version |

Errors: a missing item returns 404, a broken rule returns 422, and unknown fields in a request body are rejected.

**Checked:** 35 tests passed in total, including 8 API tests with FastAPI's test client against the test database. Lint was clean.

**Open item:** check the interactive documentation by starting the server, then opening http://127.0.0.1:8000/docs. Authentication is not built yet.

---

## Phase 5: Chat with streaming and minimal UI

**Goal:** an agronomist assistant that streams its reply as it is written, with a first screen to try it in.

**Connections:**

    Chat screen (React)
      -> POST /chat/stream (conversation so far)
        -> ChatService: agronomist rules + farm's fields and crops + last 10 turns
          -> claude.stream_reply()  -> streamed text back to the screen

**Built**
- `POST /chat/stream` validates the conversation and streams plain text. The server keeps no chat history: the browser sends the conversation each time.
- The Chat screen has a farm picker, a streaming reply window, and Stop and Clear buttons. Replies are shown as plain text, so they cannot run as code.
- A Vite proxy sends the browser's requests to the local backend, so the browser never needs the backend's address.

**Rules applied**
- The default model is Haiku 5.5, and each reply is capped by `AGRIFLOW_MAX_OUTPUT_TOKENS`.
- Only the backend reads the API key. The browser never sees it.
- Tests run in mock mode, so they cost nothing.
- If Claude can't be reached, the user sees a safe message and the detail goes to the log.

**Checked:** 45 tests passed in total. Ten are chat tests in mock mode, covering the streamed reply, farm context, unknown farm (404), a conversation not ending with a user message (422), empty or oversized messages, trimming of the history, and the safe message when Claude is unreachable. The UI passed the TypeScript check and the production build.

**Open items**
- A live chat needs `AGRIFLOW_MOCK_CLAUDE=false`, which costs a small amount per message.
- Login and CSRF protection are not built. The project plan puts the full UI and login in Phase 18. Some older notes in `docs/phases.md` say Phase 11 for this, which is out of date; see the note on the Phases page.
