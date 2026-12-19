# Project structure

_Last updated 18 December 2026, describing `main` at commit `52d5b99`._

This page explains what each folder and key file in the repository is for. Some folders hold code, some hold documentation, and some hold generated output that Git ignores. The lists below come from the files themselves.

## The top level

| Folder or file | What it is for | In Git? |
|---|---|---|
| `src/agriflow/` | The application code (the Python package) | Yes |
| `frontend/` | The React screens, built with Vite | Yes (except the generated folders below) |
| `tests/` | Automated tests. They run in mock mode and spend no credits. | Yes |
| `evals/` | The evaluation set. See [Evaluation gate](Evaluation-gate). | Yes |
| `docs/` | The architecture, phase log and concerns register | Yes |
| `scripts/` | One-off helper scripts, such as the first Claude call and the readings loaders | Yes |
| `.claude/` | Instructions for Claude Code. See below. | Yes |
| `batch_runs/` | The batch id for the next collect step (`last_batch.json`) | No (ignored) |
| `.venv/` | The Python environment | No (ignored) |
| `.pytest_cache/`, `.ruff_cache/` | Caches written by the test and lint tools | No (ignored) |
| `frontend/node_modules/`, `frontend/dist/` | Installed packages and the built frontend | No (ignored) |
| `.vscode/` | Editor settings | Yes |
| `CLAUDE.md` | The project rules Claude Code reads every time it starts work here | Yes |
| `README.md` | The entry point for people: setup and the status table | Yes |

## `evals/`: the evaluation set

An **evaluation** (eval) is a fixed set of questions with rules for a correct answer. AI answers vary between runs, so a change is judged by running the same questions before and after it. The set is run with `python -m evals --live`, which calls Claude and spends credits. Without `--live` it does nothing.

| File or folder | What it does |
|---|---|
| `cases.json` | The questions. Each has rules: facts the answer must or must not contain, a page it should cite, or tools it should call. |
| `scoring.py` | The rule checks. They are plain text checks, so the same answer always gets the same score. |
| `runner.py` | Runs the cases against the real services and writes the results to `evals/results/`. |
| `gate.py` | Compares a run with the baseline and fails if a case that passed now fails. |
| `baseline.json` | The cases that passed in the last accepted run. It is committed, so every change is compared with the same reference. |
| `__main__.py` | Lets you run the set with `python -m evals`. |
| `results/` | One file per run. Git ignores it. |

### The evaluation files in detail

**`cases.json`** is the list of questions. It holds 21 cases. Each case has:

- `id`: a name for the case, such as `kb_test_before_fertilizer`
- `screen`: which part of the app it tests (chat, assistant or knowledge base)
- `question`: what is asked
- `requires_document` (optional): a document that must be loaded first. If it is missing, the case is skipped, not failed.
- `must_contain`, `must_not_contain`, `must_contain_any`, `any_groups`: the words or facts the answer must or must not include
- `expect_page_any` (optional): page numbers the answer should cite
- `expect_tools` (optional): tools the assistant should have called

For example, the case `kb_test_before_fertilizer` asks what to do before applying fertilizer to wheat. The answer must contain "test", and it should cite page 5 or 6 of the wheat document.

**`baseline.json`** is the record of which cases passed in the last accepted run. It has two fields: a short description, and the list of case ids that passed. It is committed to Git, so everyone compares changes against the same record. It is updated only with `python -m evals --live --update-baseline`, and the updated file should be committed.

**`scoring.py`** checks one answer against one case's rules. It looks for the required words, checks that forbidden words are absent, confirms the cited pages, and confirms the tools were called. Each rule is a plain text check, so the same answer always gets the same result. It does not ask Claude to judge the answer.

**`runner.py`** runs the cases. For each case it asks the real service the question, passes the answer to `scoring.py`, and records the result as passed, failed, skipped or error. Then it prints the totals and the estimated cost, and saves the full record to `evals/results/`. It makes real Claude calls, so it refuses to run without `--live`.

**`gate.py`** is the check that decides whether a change is accepted. It takes the run's results and the baseline, and lists every baseline case that is no longer passed. If the list is empty, the gate passes. If not, the change should not be merged. Run it with `python -m evals --live --gate`.

In short: `cases.json` says what to ask, `scoring.py` says how to judge the answer, `runner.py` asks the questions and records the results, `baseline.json` remembers what passed before, and `gate.py` compares the two.

## `evals/fixtures/` and the fixture scripts

A **fixture** is prepared test data with known values. It lets a case check an exact answer instead of a guess.

| File | What it does |
|---|---|
| `fixtures/soil_report_fixture.pdf` | A small soil test report with known text. The cases check answers against the values in it. |
| `pdf_fixture.py` | Builds that PDF from known text. If the file is lost, it can be recreated. |
| `load_fixtures.py` | Loads fixed data into the database: the Green Valley farm, its fields and crop, and a "Wheat facts" document. Running it again changes nothing. |

All fixture data is synthetic. The wheat text is not agronomic advice.

## `batch_runs/`: the batch pointer

The nightly batch sends one recommendation request per field, at about half the usual price. The answers themselves are stored in the database, in the `batch_answers` table (Phase 9.5), not in files.

- `last_batch.json` records the batch id and the time it was sent, so the next `collect` step knows which batch to fetch.

Git ignores this folder, so the pointer stays on your machine. The answers are in the database, which the database backup covers.

## `scripts/`: one-off command-line tools

Scripts are run by hand from the project root. They are not part of the running app.

| Script | What it does |
|---|---|
| `hello_claude.py` | Makes one cheap call to Claude to confirm the API key, billing and model all work. Run it first, after setup. |
| `seed_readings.py` | Loads simulated soil moisture, soil temperature, weather and irrigation for every field and farm, for example `python scripts/seed_readings.py --days 60`. Every row is labelled `simulated`. Running it again skips hours already stored. |
| `import_readings.py` | Imports real readings from a CSV file, for example `python scripts/import_readings.py --kind soil_moisture --file readings.csv`. The whole file is checked first. If any row is wrong, nothing is stored and each bad line is printed. |

The readings scripts run after the database migrations. See [Readings screen](Readings-screen) for what the data means.

## `tests/`: the automated tests

The tests check that the code does what it should. Run them with `pytest` from the project root.

**Mock mode:** most tests set `AGRIFLOW_MOCK_CLAUDE=true`, so Claude returns fixed replies and no credits are spent. The evaluation set is the only part that calls Claude for real, and it is not run by `pytest`.

**Database tests:** some tests use the PostgreSQL test database, `agriflow_test`, on port 5433. The database must be running for them to pass. `conftest.py` holds the shared setup for those tests.

### What the tests cover

The last full run passed all 190 tests, in about five seconds.

| Area | Test files | Tests | What is checked |
|---|---|---|---|
| Agents (Phase 6) | `test_agents.py` | 27 | Structured output, tool validation and the bounded tool loop |
| Documents and photos (Phase 7) | `test_documents.py`, `test_photo_size.py` | 20 | Upload checks, photo diagnosis, photo shrinking, PDF questions with citations |
| Knowledge base (Phase 8) | `test_knowledge.py` | 13 | Splitting text, embeddings, vector search, answers that cite passages |
| Caching and cost (Phase 9) | `test_caching.py`, `test_claude_client.py` | 9 | Cache markers, usage and cost logging, client behaviour without network |
| Evaluation set (Phase 9) | `test_evals.py`, `test_gate.py` | 21 | The cases are valid, scoring is correct, the gate rejects regressions |
| Batches (Phase 9 and 9.5) | `test_batch.py` | 7 | Request shape, submit recording, saving answers to the table, recording errors, tokens and cost, collecting twice |
| Batch answers (Phase 9.5) | `test_batch_answers.py` | 5 | The stored answer, pending rows not served, the stale flag, the 404 and the saved answer route |
| Time-series and forecasting (Phase 10) | `test_timeseries_tools.py`, `test_forecasting.py`, `test_readings_api.py`, `test_readings_db.py`, `test_reading_import.py` | 53 | Soil and weather tools, the forecast, the reading endpoints, the database tables, CSV import |
| Chat | `test_chat.py` | 10 | Chat behaviour, with mock mode forced on |
| API | `test_api.py` | 8 | Routes through FastAPI's test client, against the test database |
| Domain, services, repositories | `test_domain.py`, `test_services.py`, `test_repositories.py`, `test_db.py` | 24 | Farm, field and crop rules; services with fake storage; database access |

The counts add up to 198. Per-file counts come from `pytest --collect-only`.

### What is not tested

- **Real answers from Claude.** Mock mode checks the code around the calls, not the quality of the answers. The evaluation set checks quality, and it costs money.
- **The React screens.** The frontend is checked by building it (`npm run build`), not by automated screen tests.
- **Real sensor data.** Every reading in the tests is simulated.

## `.claude/`: instructions for Claude Code

Claude Code reads these files when it works on this project. They do not run in the app.

| File | What it does |
|---|---|
| `CLAUDE.md` (in the project root) | The project rules, loaded every time. It covers the stack, the commands, the Claude usage rules and the architecture layers. |
| `.claude/skills/agronomy-domain/SKILL.md` | A **skill**: a short instruction file that Claude Code loads when a task matches its description. This one gives the farm hierarchy and the units to keep consistent. It loads for farm, soil, weather, irrigation, yield, disease and recommendation work. |
| `.claude/skills/claude-feature/SKILL.md` | A skill with the steps for adding any Claude feature: read the usage rules, use the SDK and model from config, log the cost, and test in mock mode. It loads for work on the Claude API. |

The difference between the two kinds of file:

- **`CLAUDE.md`** is read every time. It holds the rules for the whole project.
- **A skill** is read only when its description matches the task. It holds detailed steps for one kind of work.

### How a skill is matched to a task

Claude Code compares each request with the skill's description. If the request is about the same kind of work, the full skill is loaded. The match is on meaning, not exact words.

For `agronomy-domain`, the description lists "farm, field, crop, soil, weather, irrigation, yield, disease, or recommendation logic":

| Request | Loaded? | Why |
|---|---|---|
| "Add a variety field to the crop form, and store it with each crop." | Yes | "crop" and "field" are in the description, and the request changes farm data. |
| "Make the Save button on the Fields screen blue." | No | It is a styling change. Nothing in it is farm, soil, crop or recommendation logic. |
| "The paddock's moisture reading looks wrong." | Probably | "Paddock" and "moisture" relate to the domain, even though "soil" is not used. |

The last case shows that the match is a judgement. It can't be guaranteed in either direction.

## Related

- [Claude usage and cost](Claude-usage-and-cost): what the Claude calls cost and how batches fit in
- [Evaluation gate](Evaluation-gate): how the evaluation set blocks a change that breaks a passing case
- [Setup](Setup): how to install the project and start the database
