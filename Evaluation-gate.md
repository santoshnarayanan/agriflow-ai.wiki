# Evaluation gate

The evaluation set checks the Claude-facing features against a fixed list of cases in `evals/cases.json`. The baseline of cases that must keep passing is in `evals/baseline.json`.

## Commands

    python -m evals --live --gate      run every case; fail if a baseline case no longer passes
    python -m evals --live             run every case and report the results
    python -m evals --live --case ID   run one case

Without `--live`, the evaluation does nothing. Each live run calls Claude and spends credits. A full run of 21 cases has cost under a cent.

## When to run it

Run the gate before you merge any change that could change what Claude says. Those changes fall into four groups.

| Change | Examples | Why it can change answers |
|---|---|---|
| **Prompts** | `AGRONOMIST_RULES`, the task text for recommendations, the Assistant's instructions, the soil report rules | A few words can make an answer more or less cautious, or stop it citing a page |
| **Tools** | The Assistant's tools in `agents/tools.py`: their names, descriptions and input rules | Claude decides when to call a tool from its description. Rewording it can stop a call, or make one at the wrong time |
| **Models** | The default model in `agriflow.config`, or a switch from Haiku to Sonnet | Length, style, accuracy and cost all change |
| **Caching** | Where `cache_control` markers sit, or what is put before them | A wrong position can change answers, or lose the saving the cache was meant to give |

Run it for a change in any of these four groups, even if it looks small. Also run it when a change touches the code those four depend on, such as a new field in a schema that a prompt describes.

You don't need the gate for:

- **Screen-only changes** such as colours, layout and text labels in the React app, which don't change what Claude is asked or returns.
- **Documentation** and wiki changes.
- **Test-only changes**, which run in mock mode and never call Claude.
- **Changes to the evaluation set itself**, which are checked by the tests in `tests/test_evals.py` and `tests/test_gate.py`. Those changes do need a gate run once the new cases are added to the baseline.

### How to run it

1. Make sure `ANTHROPIC_API_KEY` is set in `.env`, and that the database is running.
2. Run `python -m evals --live --gate` from the project root. It costs a fraction of a cent.
3. Read the output. Each failing case is listed with the rule it broke.

### If it fails

- **A case that was passing now fails.** Find out why before anything else. If the change caused it, fix the change and run the gate again.
- **The change was intended, and the new answer is acceptable.** Update the baseline with `python -m evals --live --update-baseline`, then commit `evals/baseline.json` with the change, and say in the commit message why the answer changed.
- **A case fails for a reason unrelated to your change**, such as a rate limit or an expired key. Fix that cause and run the gate again. Don't update the baseline to get past it.

Never update the baseline to make the gate pass. The baseline is the record of what the app already gets right, and rewriting it hides regressions.

### What the gate can't tell you

The gate checks only the cases in `cases.json`. A passing run means nothing in that set has broken. It doesn't prove that answers are good in general, or that a new feature is covered. Add a case to the set when you add a feature, so the gate can protect it later.

## Results

Each run writes a file to `evals/results/`. Git ignores that folder, so the files stay on your machine. Put the run's pass and fail counts and its cost in the pull request description instead.
