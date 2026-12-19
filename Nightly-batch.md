# Nightly batch

_Last updated 19 December 2026, describing `main` after Phase 9.5 (batch answers in the database)._

The nightly batch makes recommendations for every field in one job, at about half the usual price. It does not run when you press **Get recommendation** on the Fields screen. That button makes one live call for one field. The batch is a separate job, started from the command line. Its answers are saved in the database, and the Fields screen shows the newest one for each field.

## Two ways to get a recommendation

| | Get recommendation (Fields screen) | Nightly batch |
|---|---|---|
| **Starts when** | You press the button | You run `submit` from a terminal |
| **Covers** | One field, the one you chose | Every field in the database |
| **Answer comes back** | In a few seconds, on the screen | Up to about 24 hours later, after `collect` |
| **Price** | Normal | About half |
| **Where the answer goes** | Shown on the field's card, not stored | Stored in the `batch_answers` table |
| **Route or command** | `POST /fields/{id}/recommendation` | `python -m agriflow.batch submit`, then `collect` |
| **Shown in the app** | Yes, when you press the button | Yes, as the saved batch answer with its date |

## The flow, step by step

```
 You, in a terminal                    Anthropic                     Database
 ------------------                    ---------                     --------
 1. submit
    - reads every field and its crops
    - builds one request per field
    - sends them as one batch  -------> batch queued
    - records the batch id in the table
    - one pending row per field  ----------------------------------->  batch_answers (pending)
      with the exact text sent

    ... up to about 24 hours ...        batch runs, one request
                                        at a time, at half price

 2. collect (run later)
    - asks for the batch status  -----> "in progress" or "ended"
      if not ended: prints the status and stops
    - if ended: fetches each answer -->  results
    - checks each answer against the
      recommendation format
    - each row becomes saved (answer,  ----------------------------->  batch_answers (saved or failed)
      tokens and cost) or failed
      (with the reason)
```

### What `submit` does

1. **Finds the fields.** It reads every farm, then every field on each farm, from the database.
2. **Builds the text for each field.** This is the name, area, soil type and crops with their dates. The same text is kept for the record.
3. **Builds one request per field.** Each request has the same instructions the live button uses, and asks for the same answer format.
4. **Labels each request with its field ID**, so each answer can be matched to its field later.
5. **Sends all the requests as one batch.** Anthropic gives back a batch ID.
6. **Writes one pending row per field**, holding the batch ID, the time, the model and the exact text sent. `collect` finds the batch from these rows.

If there are no fields in the database, `submit` prints "No fields to process." and sends nothing.

### What `collect` does

1. **Finds the newest batch in the table.** If `submit` has never run, `collect` stops with a message asking you to submit first.
2. **Asks for the batch status.** If the batch hasn't ended, `collect` prints the status and stops. Nothing changes, so you can run it again later.
3. **Fetches every answer** once the batch has ended.
4. **Checks each answer.** A good answer finishes its row as `saved`, with the summary, urgency, confidence, actions, missing data, tokens and cost. An answer that doesn't match the format, or a request that failed at Anthropic's end, finishes its row as `failed`, with the reason.
5. **Prints a summary:** how many were saved, how many failed, and the total cost.

Running `collect` again after the batch is collected saves nothing.

### How you know the batch has ended

Claude does not notify you. Nothing is sent to you when the batch ends. You find out in one of two ways:

- **Run `collect` again.** While the batch is running, it prints `status: in_progress` and saves nothing. When it has ended, it prints `status: ended` and saves the answers at that point.
- **Check the Console.** The Batches page in the Claude Console shows the batch's status without using the terminal.

To wait without checking by hand, run this in a terminal. It checks every 30 minutes and stops when the batch has ended:

```bash
until python -m agriflow.batch collect | tee /dev/stderr | grep -q "status: ended"; do sleep 1800; done
```

Leave the terminal open. If you close it, run `collect` once. It saves everything at that point. It reports that the batch was already collected.

## What the app shows

The Fields screen shows the newest **saved** batch answer for each field, above the live answer. It loads when the screen opens, after you choose a farm. You don't need to press anything, and pressing **Get recommendation** doesn't change it. It shows the date, and it is flagged when the field changed after the batch was sent, with a note to press **Get recommendation** for a fresh answer.

Pending and failed rows are never shown. The live button still makes its own call, and its answer is shown separately, labelled as a live answer.

## Where the answers are stored

The database is the only copy. There are no per-field files.

| Column | Meaning |
|---|---|
| `field_id`, `batch_id` | The field and the batch. One row per pair. |
| `status` | `pending`, `saved` or `failed` |
| `submitted_at`, `saved_at` | When the batch was sent, and when the result was stored |
| `model` | The model the batch used |
| `field_context` | The exact text sent for this field, so you can see what the answer was based on |
| `summary`, `urgency`, `confidence`, `actions`, `data_gaps` | The answer, when saved |
| `error` | The reason, when failed |
| `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens`, `cost_usd` | Usage and cost at batch price, for checking against the Console bill |

There are no files. The batch id is in the table too, so nothing is written to `batch_runs/`.

## The stale flag

The field has no timestamp of its own. So the app compares the field's current text (name, area, soil, crops and dates) with the `field_context` stored in the batch row. If they differ, the answer is flagged as out of date. This means a change to the field, such as a new area or a new crop, shows up on the screen without anything being re-run.

## Why run it at night

The batch trades time for price. It costs about half as much, but the answers can take up to a day to arrive. That makes it suitable for work nobody needs at once, such as:

- preparing a recommendation for every field before a farm's morning review
- comparing many fields at a lower cost than live calls would

It's not suitable when a farmer is waiting for an answer, which is why the Fields screen also has the live button.

## Limits to know

- **Collect reads the newest batch.** If you submit again before collecting the earlier batch, `collect` reads the newer one, and the earlier batch's answers stay pending in the table.
- **Fields are read when you submit.** A field added after `submit` is not in that batch.
- **The stored answer may be out of date.** It is flagged when the field changed, but it is not refreshed. Only a new batch or the live button makes a new answer.
- **Not yet run live since Phase 9.5.** The tests cover the request shape, the saving and the screen data. A real batch should be run once on a few fields to confirm the charge on the Console.

## Related

- [Field recommendations](Field-recommendations): what a recommendation looks like, live or from the batch
- [Features and screens](Features): the Fields screen and its live button
- [Phases 6 to 9](Phases-6-to-9): where the batch was built, in Phase 9
- [Claude usage and cost](Claude-usage-and-cost): the half price and the cost records
- [Project structure](Project-structure): the `batch_runs/` folder and the database tables
