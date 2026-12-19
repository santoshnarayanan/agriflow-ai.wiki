# Claude usage and cost

_Last updated 18 December 2026, describing `main` at commit `52d5b99`. The rules are in [Claude usage rules](Claude-usage-rules). The work that built this is in [Phases 6 to 9](Phases-6-to-9)._

This page explains how the app uses Claude, what each call costs, how the app keeps that cost down, and what it does not do. It answers three questions: where the bill comes from, what controls the cost, and how we check it.

## Where the bill comes from

There are two sources, and they can differ:

| Source | What it is | Authoritative? |
|---|---|---|
| **Anthropic Console** | The invoice and the usage export for the `agriflow` API key | **Yes.** This is what you pay. |
| **The app's estimate** | Our own calculation from token counts and a price table | No. It is for comparing changes. |

Use the Console to check the real spend. Use the app's estimate to see whether a change made a request cheaper or dearer. The Phase 9 batch charge was confirmed against the Console export (29 November 2026: $0.00016).

## Every call goes through one place

All Claude calls pass through `agriflow.claude.client`. Nothing else creates an Anthropic client. Each call records:

- input tokens, output tokens
- cache reads and cache writes (see [prompt caching](#prompt-caching))
- an estimated cost in US dollars

The estimate uses this price table, in dollars per million tokens:

| Model | Input | Output |
|---|---|---|
| `claude-haiku-5-5` (default) | 0.10 | 0.50 |
| `claude-sonnet-5-5` | 2.00 | 10.00 |
| `claude-opus-5-5` | 4.00 | 20.00 |

The table lives in `src/agriflow/claude/client.py`. If Anthropic changes its prices, the table must be updated by hand.

## What the app does not keep

- **No durable log of every call.** Each call writes an INFO line to the `agriflow.claude` logger. The code sets no logging configuration, so Python does not show INFO lines by default. The line is not saved to a file or a database.
- **No spending cap.** Nothing in the code stops calls after a budget is reached. The Console's own spend limit is the protection. Set one there.
- **No cost per feature in the app.** Per-feature cost is planned for Phase 15 (observability and cost).

The places where cost *is* kept are:
- **Evaluation results** in `evals/results/`, with the cost of each case and the run total.
- **Batch answers** in the `batch_answers` table, saved by the nightly batch, with the tokens and cost of each request.

## What keeps the cost down

### 1. Smaller default model

The default is `claude-haiku-5-5`, the cheapest model in the table. A stronger model is used only where a task needs it. Opus is not used at runtime.

### 2. A cap on output length

Every request sets `max_tokens`, so a reply cannot run on forever:

| Feature | Setting | Default |
|---|---|---|
| Chat replies | `AGRIFLOW_MAX_OUTPUT_TOKENS` | 512 |
| Structured answers (recommendations, photo checks) | `AGRIFLOW_MAX_STRUCTURED_TOKENS` | 1,500 |
| Assistant | `AGRIFLOW_MAX_AGENT_TOKENS` | 1,500 |
| Document questions (soil report) | `AGRIFLOW_MAX_DOCUMENT_TOKENS` | 1,500 |

The assistant also stops after `AGRIFLOW_MAX_TOOL_ROUNDS` (default 5) tool rounds, so a loop can't run forever.

### 3. Thinking off, low effort

Chat, structured answers, document questions, passage answers and tool calls all turn hidden reasoning off and set effort to low. Hidden reasoning uses the output budget. In a live test, a long report left no visible answer at all, which is why the setting was changed.

### 4. Prompt caching

A cache lets Claude reuse a long fixed part of a request. The app applies it in two places:

- the shared instructions sent through `create_message`, which covers the assistant's tool loop and the structured answers
- the PDF in a soil report question, which is sent with each question

Reading a cached part costs 10% of the normal input price. Writing one costs 125%, so caching pays only when the same content is reused. The cache lasts five minutes. In the Phase 9 test, caching cut the cost of the evaluation set from $0.0046 to $0.0031, with no change in results.

Not cached: knowledge base passages and chat history, because they change with every question.

### 5. Batches at half price

The nightly batch (`python -m agriflow.batch submit`, then `collect`) sends one recommendation request per field. Batches are billed at half the normal price, and the app applies that discount in its estimate. The batch result must match the same recommendation format as a live call.

### 6. Smaller photos

A photo whose longest side is over 1,024 pixels is shrunk before sending. In the Phase 9 test, a 3,000 by 2,000 photo fell from 4,733 input tokens to 954, an 80% reduction.

### 7. No search with no documents

If the knowledge base is empty, `search_knowledge` is left out of the tool list. A question then takes one round, not two.

### 8. Mock mode for tests

Tests run with `AGRIFLOW_MOCK_CLAUDE=true`. Mock replies spend nothing, so the test suite can run as often as needed.

## Other services that cost money

**Voyage AI** (embeddings for the knowledge base) is a separate service with its own key and billing:

- Without a payment method, Voyage allows 3 requests a minute. The app waits 21 seconds between requests (`AGRIFLOW_VOYAGE_MIN_INTERVAL_SECONDS`) to stay under that limit.
- The Phase 9 record notes the free allowance for `voyage-4` as 200 million tokens. Check Voyage's current terms before relying on it.
- The owner of the key has not decided whether to add a payment method. That decision is open.

## How we measure a change

The evaluation set (`python -m evals --live`) runs fixed cases through the real services. The current baseline holds 21 cases. It prints the cost of the run. The gate (`python -m evals --live --gate`) fails a change that makes a passing case fail.

| Run | Estimated cost | Result |
|---|---|---|
| Baseline, before caching (29 November 2026) | $0.0046 | 14 of 14 passed |
| After caching | $0.0031 | 14 of 14 passed |
| After the effort settings (30 November 2026) | $0.0030 | Gate passed |
| After the crop-lookup fix (30 November 2026) | about $0.0037 | 16 of 16 passed |

The rule is to measure the cost on the same set before and after each change. Each run costs a fraction of a cent, so measuring is cheap. A full run of 21 cases once cost $0.0070 to $0.0075.

## Points to keep in mind

- **Answer length varies.** The same question can cost a little more or less on different runs. The total over the set is more reliable than one case.
- **Cache savings depend on timing.** Questions asked within five minutes of each other share a cache. Questions spread over a day do not.
- **Estimates are not invoices.** The app's figure comes from its own price table. Check the Console for the real amount.
- **Code execution adds cost.** A question that makes the assistant run code costs more than one that doesn't. In the Phase 10 record, each statistics question added about $0.0005 to $0.0013.

## Not built yet

- A durable record of every call, with its feature and cost (Phase 15).
- A spending cap enforced in the app.
- Cost per feature on a dashboard (Phase 15).
- Automatic cost checks on every push (needs CI with the keys stored as secrets).
