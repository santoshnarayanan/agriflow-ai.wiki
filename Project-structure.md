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
| `batch_runs/` | Results of the nightly batch | No (ignored) |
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

## `batch_runs/`: results of the nightly batch

The nightly batch sends one recommendation request per field, at half the usual price. When the results are collected, they are saved here.

- Each `msgbatch_…` folder holds the results of one batch.
- `last_batch.json` records the most recent batch, so the next collect step knows which one to fetch.

Git ignores this folder, because the results contain field recommendations that should stay on your machine.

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
