# Voyage AI

_Last updated 19 December 2026, describing `main` at commit `40d85af`._

Voyage AI turns text into numbers, so the app can find passages with similar meaning. Claude writes the answers; Voyage finds the passages those answers are based on. The Knowledge base needs Voyage, and so does the Assistant's `search_knowledge` tool, because that tool uses the same knowledge base. The other features do not use Voyage.

## Why a second service

Claude writes text. It doesn't produce the number lists that search needs, so the project uses a separate embedding model from Voyage AI. The Anthropic SDK is used only for Claude. The embedding client lives in `agriflow.embeddings.voyage`, and nothing else in the app calls Voyage directly.

## What an embedding is

An embedding is a list of 1,024 numbers that represents a passage's meaning. Texts with similar meanings get similar lists, so a question can be matched to the passages most like it, even when the words differ.

For example, "What should I do before fertilizer?" and "Test the soil before applying nutrients" share no words, but their embeddings are close. That is what lets the [Knowledge base](Knowledge-base-RAG) find the right page.

## How the app uses it

1. **Passages are embedded when a document is uploaded.** Each passage of about 900 characters becomes 1,024 numbers, and these are stored in PostgreSQL with pgvector.
2. **Questions are embedded when they are asked.** The question is turned into the same kind of numbers, then compared with the stored passages.
3. **The closest passages are used.** Passages below a similarity of 0.35 are dropped.

Documents and questions use different input types, as the model expects, but the same model (`voyage-4`). The model must match for both, or the similarity scores mean nothing. If the model is changed, every stored document has to be embedded again.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `VOYAGE_API_KEY` | none | Your Voyage key, in `.env`. Never committed. |
| `AGRIFLOW_EMBEDDING_MODEL` | `voyage-4` | The embedding model |
| Dimensions | 1,024 | The length of each list. It must match the model. |
| `AGRIFLOW_VOYAGE_MIN_INTERVAL_SECONDS` | 21 | Minimum wait between requests |

## Rate limits and cost

Voyage is a separate service with its own billing, separate from Claude.

- **Without a payment method**, Voyage allows 3 requests a minute. The app waits 21 seconds between requests to stay under that limit. If Voyage still refuses a request, the app retries once after the pause, then gives up.
- **The first evaluation run hit this limit.** On 29 November 2026, five cases failed with rate-limit errors before the pause was added. See [Phases 6 to 9](Phases-6-to-9).
- **A payment method removes the strict limit**, but it's a decision for the owner of the key. It is still open. See [Phase 10](Phase-10).

## Mock mode

With `AGRIFLOW_MOCK_CLAUDE=true`, the app uses a fake embedding instead of calling Voyage. It makes the same-length list from the text, so tests run without a key and without cost. A fake embedding can't judge meaning, so mock-mode search results are not a test of retrieval quality. The evaluation set is the check for that, and it calls the real service.

## What goes wrong

- **No key or a wrong key:** uploads and questions that need embeddings fail. Check `VOYAGE_API_KEY` in `.env`.
- **Rate limit:** uploads with many passages can take several minutes, because each batch waits its turn.
- **Changed model:** stored documents no longer match new questions. Re-upload the documents after a model change.

## Not built yet

- A payment decision for the Voyage account.
- Re-embedding stored documents when the model changes. It has to be done by re-uploading.

## Related

- [Knowledge base (RAG)](Knowledge-base-RAG): the feature that uses Voyage
- [Claude usage and cost](Claude-usage-and-cost): the Voyage limits in the cost picture
- [Setup](Setup): where the key goes
