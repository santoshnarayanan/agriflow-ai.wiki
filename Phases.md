# Phases

The project has 22 phases. Each one adds a feature, and teaches a set of Claude features and engineering topics. The full plan, with the goal, what was built and how it was checked, is in [`docs/phases.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/phases.md).

| # | Phase | Status |
|---|---|---|
| 1 | Scaffold, config, first Claude call | Done |
| 2 | Database and domain | Done |
| 3 | Repository and service layer | Done |
| 4 | API | Done |
| 5 | Chat with streaming and a minimal UI | Done |
| 6 | Structured output and tools | Done |
| 7 | Vision and PDFs | Done |
| 8 | RAG with citations | Done |
| 9 | Cost, caching, Batches and evals | Done |
| 10 | Time-series data and forecasting | Done, with simulated data |
| 11 | MCP server | Planned |
| 12 | Multi-agent orchestrator | Planned |
| 13 | Feedback and adaptive ranking | Planned |
| 14 | Guardrails and approvals | Planned |
| 15 | Observability and cost | Planned |
| 16 | Open-source models | Planned |
| 17 | Computer vision model | Planned |
| 18 | Full React UI with login and security | Planned |
| 19 | Containers and Kubernetes on Podman | Planned |
| 20 | Events with Redpanda | Planned |
| 21 | Durable workflows (Temporal) | Planned |
| 22 | Platform gateway | Planned |

## Phase 10 in brief

Phase 10 stores soil moisture, soil temperature, weather and irrigation readings in TimescaleDB, and forecasts soil moisture. The forecast beats "same as now" at 24 hours on fresh simulated seeds, but not at 168 hours. Weather and irrigation do not feed the forecast yet. See the [Readings screen](Readings-screen) page for what you can see in the app.

## Detailed pages

- [Phases 1 to 5](Phases-1-to-5): foundation, database, API and first chat. Connections, endpoints and checks.
- [Phases 6 to 9](Phases-6-to-9): tools, vision and documents, retrieval with citations, and cost and evals.
- [Phase 10](Phase-10): time-series readings, the forecast and the Readings screen.
