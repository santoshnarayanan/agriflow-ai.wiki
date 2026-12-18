# Evaluation gate

The evaluation set checks the Claude-facing features against a fixed list of cases in `evals/cases.json`. The baseline of cases that must keep passing is in `evals/baseline.json`.

## Commands

    python -m evals --live --gate      run every case; fail if a baseline case no longer passes
    python -m evals --live             run every case and report the results
    python -m evals --live --case ID   run one case

Without `--live`, the evaluation does nothing. Each live run calls Claude and spends credits. A full run of 21 cases has cost under a cent.

## When to run it

Run the gate before merging any change to prompts, tools, models or caching. Update the baseline only with `--update-baseline`, and commit the baseline file with the change.

## Results

Each run writes a file to `evals/results/`. Keep those files with the pull request that produced them.
