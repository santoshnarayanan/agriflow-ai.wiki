# Claude usage rules

These are the rules from [`CLAUDE.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/CLAUDE.md), the guide for Claude Code when it works on this project. Keep the two in step.

1. **Default model:** `claude-haiku-5-5`. A stronger model is used only where a task needs it. Opus is not used at runtime.
2. **One client:** every model call goes through `agriflow.claude.client`, so usage and cost are logged.
3. **Model names in configuration:** read from `agriflow.config`, never hard-coded in feature code.
4. **Tests use mock mode** (`AGRIFLOW_MOCK_CLAUDE=true`) and never spend credits.
5. **Set `max_tokens`** on every request. Output is capped by `AGRIFLOW_MAX_OUTPUT_TOKENS`.
6. **No sampling parameters.** Do not send `temperature`, `top_p`, `top_k`, `budget_tokens` or assistant prefill.
7. **Keys stay out of logs and code.** Load them only from the environment.
8. **Cache what repeats**, and measure any change with the evaluation set.

Embeddings (Voyage AI) go only through `agriflow.embeddings.voyage`.

For how these rules work in practice, and what they cost, see [Claude usage and cost](Claude-usage-and-cost).
