# AGRIFLOW-AI wiki

AGRIFLOW-AI is an agricultural intelligence platform: farms, fields, crops, soil, weather, irrigation, yield, disease and AI recommendations. It is also a hands-on project for the Claude Certified Architect (CCA) exams, so each phase practises one set of Claude features and engineering topics.

## Pages

- [Setup](Setup): run the database, API and frontend on your own machine
- [Phases](Phases): status of each phase, with links to the detail
- [Architecture](Architecture): how the system is built
- [Readings screen](Readings-screen): how to read the Phase 10 soil, weather and irrigation views
- [Evaluation gate](Evaluation-gate): how changes to Claude-facing features are checked
- [Claude usage rules](Claude-usage-rules): cost and model rules for the project

## Source of truth

The wiki summarises the repository. The authoritative documents are in the repository:

- [`docs/architecture.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/architecture.md)
- [`docs/phases.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/phases.md)
- [`CLAUDE.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/CLAUDE.md)

If a wiki page and a repository document disagree, the repository document is right. Tell the maintainer so the wiki can be corrected.

## Important

All sensor, weather and irrigation readings in this repository are **simulated**. No real field data has been imported, so no forecast or recommendation has been validated in the field.
