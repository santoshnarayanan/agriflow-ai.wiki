# Nightly batch

_Last updated 19 December 2026, describing `main` at commit `40d85af`._

The nightly batch makes recommendations for every field in one job, at half the usual price. It does not run when you press **Get recommendation** on the Fields screen. That button makes one live call for one field. The batch is a separate job, started from the command line, and its results are saved as files. Nothing in the app shows them yet.

## Two ways to get a recommendation

| | Get recommendation (Fields screen) | Nightly batch |
|---|---|---|
| **Starts when** | You press the button | You run `submit` from a terminal |
| **Covers** | One field, the one you chose | Every field in the database |
| **Answer comes back** | In a few seconds, on the screen | Up to about 24 hours later, after `collect` |
| **Price** | Normal | About half |
| **Where the answer goes** | Shown on the field's card | Saved as a file in `batch_runs/` |
| **Route or command** | `POST /fields/{id}/recommendation` | `python -m agriflow.batch submit`, then `collect` |
| **Shown in the app** | Yes | No. No screen or API route reads the batch files. |

## The flow, step by step

```
 You, in a terminal                    Anthropic                     Your computer
 ------------------                    ---------                     -------------
 1. submit
    - reads every field and its crops
    - builds one request per field
    - sends them as one batch  -------> batch queued
    - writes last_batch.json  ------------------------------------->  batch_runs/last_batch.json
      (batch id, time, field ids)

    ... up to about 24 hours ...        batch runs, one request
                                        at a time, at half price

 2. collect (run later)
    - asks for the batch status  -----> "in progress" or "ended"
      if not ended: prints the status and stops
    - if ended: fetches each answer -->  results
    - checks each answer against the
      recommendation format
    - saves a valid one as
      batch_runs/<batch id>/<field id>.json  -------------------->  batch_runs/<batch id>/
    - saves the cost for every answer
      as usage.json   ------------------------------------------>  batch_runs/<batch id>/usage.json
```

### What `submit` does

1. **Finds the fields.** It reads every farm, then every field on each farm, from the database.
2. **Builds one request per field.** Each request has the same instructions the live button uses, plus the field's description: its name, area, soil type and crops with their dates.
3. **Sets the answer format.** Each request asks Claude for JSON with the same fields as the live answer (summary, urgency, actions, confidence, data gaps), and the format is closed so Claude can't add extra fields.
4. **Labels each request with its field ID**, so each answer can be matched to its field later.
5. **Sends all the requests as one batch.** Anthropic gives back a batch ID.
6. **Writes `last_batch.json`**, which records the batch ID, the time it was sent and the field IDs. `collect` reads this file to find the batch.

If there are no fields in the database, `submit` prints "No fields to process." and sends nothing.

### What `collect` does

1. **Reads `last_batch.json`.** If `submit` has never run, `collect` stops with an error asking you to submit first.
2. **Asks for the batch status.** If the batch hasn't ended, `collect` prints the status and stops. Nothing is saved, so you can run it again later.
3. **Fetches every answer** once the batch has ended.
4. **Checks each answer.** An answer that doesn't match the format is recorded as an error, and not saved.
5. **Saves each good answer** as `<field id>.json` in a folder named after the batch.
6. **Records the cost.** `usage.json` lists the tokens and estimated cost for every request that Anthropic billed, including answers that failed the format check, so it can be compared with the Console bill.
7. **Prints a summary:** how many were saved, how many failed, and the total cost.

A request that fails at Anthropic's end (for example, a rate limit or an error on their side) is recorded in the summary with its field ID and reason. The other fields are not affected.

## Where the files are

```
batch_runs/
  last_batch.json                    which batch `collect` reads
  msgbatch_01.../                    one folder per batch
    <field id>.json                  one recommendation per field
    usage.json                       token counts and cost, per request and in total
```

The `batch_runs/` folder is git-ignored, so the results stay on your machine. See [Project structure](Project-structure).

## Why run it at night

The batch trades time for price. It costs about half as much, but the answers can take up to a day to arrive. That makes it suitable for work that nobody needs at once, such as:

- preparing a recommendation for every field before a farm's morning review
- comparing many fields at a lower cost than live calls would

It's not suitable when a farmer is waiting for an answer, which is why the Fields screen calls the API live.

## Limits to know

- **Only the last batch can be collected.** `submit` overwrites `last_batch.json`, so if you submit again before collecting, the earlier batch can no longer be collected by this script.
- **Nothing shows the results.** The app has no screen or API route for batch results. They are read from files, by hand.
- **Fields are read when you submit.** A field added after `submit` is not in that batch.
- **The answers are not stored in the database.** They live only in `batch_runs/`.
- **Each batch needs a live run to check it.** The tests cover the request shape and the saving, not the real batch.

## Whether the app needs a screen for it

The batch works, and it's the cheap path for many fields. Showing its results in the app would need a screen (for example, a "Morning review" list per farm) and a way to store the answers. That is a decision for later, and the notes above should help decide it.

## Related

- [Features and screens](Features): the Fields screen and its live button
- [Phases 6 to 9](Phases-6-to-9): where the batch was built, in Phase 9
- [Claude usage and cost](Claude-usage-and-cost): the half price and the cost records
- [Project structure](Project-structure): the `batch_runs/` folder
