# Phases 6 to 9: tools, vision and documents, retrieval, and cost and evals

_Last updated 18 December 2026, describing `main` at commit `c2304dc`. The full record is in [`docs/phases.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/phases.md)._

These four phases added Claude features to the working base: structured answers, tools the assistant can call, image and PDF input, retrieval with citations, and then the work to make it all measurable and cheaper.

## How the pieces connect

    Fields screen      -> POST /fields/{id}/recommendation -> RecommendationService -> Claude (structured output)
    Assistant screen   -> POST /agent/ask  -> tool loop -> ToolExecutor -> services (and search_knowledge)
    Photo check screen -> POST /diagnoses  -> DiagnosisService -> Claude (image input)
    Soil report screen -> POST /soil-reports/ask -> PDF input with citations -> Claude
    Knowledge base     -> POST /knowledge/documents, GET /knowledge/documents, POST /knowledge/ask
                          (API only; no screen yet)
    Evaluation set     -> python -m evals --live -> runs the services directly, then scores answers
    Nightly batch      -> python -m agriflow.batch submit / collect (CLI only)

---

## Phase 6: Structured output and tools

**Goal:** Claude returns validated data, and the assistant looks up facts with our functions instead of guessing.

**Claude features:** structured output, tool use, and a bounded tool loop.

**Built**
- **Structured recommendation.** `POST /fields/{id}/recommendation` returns a `FieldRecommendation`: summary, urgency, actions, confidence and data gaps. Claude's reply is checked against that model before it reaches the caller.
- **Four read-only tools:** `list_farms`, `get_farm`, `list_fields`, `list_crops`. Each has a strict schema, and each call is validated before it runs.
- **Bounded loop.** `POST /agent/ask` runs the tool loop by hand. It stops when Claude answers, on a refusal or length limit, or after `AGRIFLOW_MAX_TOOL_ROUNDS` (default 5).
- A tool failure goes back to Claude as an error result, so bad input never crashes the loop.

**Checked:** 58 tests passed in total. 13 are new and use scripted replies in mock mode, so no credits were spent. They cover unknown or malformed tool inputs, missing items returned as readable errors, a tool call followed by an answer, the round limit, refusals, and the recommendation's structure.

**Decision:** soil, weather and alert tools need tables that didn't exist yet, so they were added in Phase 10.

---

## Phase 7: Vision and PDFs

**Goal:** diagnose crop problems from photos, and read soil reports with citations.

**Claude features:** image input, PDF document input, citations on document blocks, and structured output for the diagnosis.

**Connections**
- **Photo check screen** → `POST /diagnoses` (optional field id) → structured assessment: summary, likely issues, confidence, next steps, what the photo cannot show, and whether to seek an expert.
- **Soil report screen** → `POST /soil-reports/ask` (PDF plus question) → answer with page citations.
- **Fields screen** → the recommendation from Phase 6.
- **Assistant screen** → the assistant from Phase 6, which shows the answer and the tools it used.

**Built**
- Uploads are checked by their contents (magic bytes), not by file name or declared type. Photos may be JPEG, PNG or WebP up to 5 MB. PDFs up to 10 MB. Size is checked before the file is read into memory.
- The browser also checks size before upload, to give quick feedback.
- Diagnosis is framed as a starting point for an expert, never a certain answer.
- The system prompts tell Claude to ignore instructions written inside a photo or report.

**Checked:** 72 tests passed in total. 14 are new, in mock mode with a fake SDK client. They cover real and fake image types, empty and oversized files, the PDF header, the diagnosis structure, the image block's media type, and citations mapped to pages. Lint was clean.

**Live checks found two things**
- On a long report, Haiku's hidden reasoning used the whole output budget, so answers came back blank. Document questions now turn thinking off, use low effort, and have a larger limit (`AGRIFLOW_MAX_DOCUMENT_TOKENS`, default 1500).
- A scanned PDF gave no citations. Typed PDFs cite pages; scanned ones need OCR first.

**Not built:** the Files API, which would upload a report once and reuse it. It becomes worth adding when the same report is asked about many times.

---

## Phase 8: RAG with citations

**Goal:** answer questions from a knowledge base of documents, using only relevant passages, and name the document and page for each answer.

**Claude features:** answers from supplied passages, with thinking off and low effort. The passages are treated as data.

**Connections**

    POST /knowledge/documents  -> split into ~900-character passages with page numbers
                               -> embed with Voyage (voyage-4)  -> store in pgvector
    POST /knowledge/ask        -> embed the question -> top 4 passages above the minimum similarity
                               -> Claude answers from those passages, with [passage] numbers
                               -> no relevant passages: "not found", and Claude is not called

**Built**
- `knowledge/chunking.py`: passages of about 900 characters with a small overlap. Each keeps its page number. A scanned PDF with no text layer is refused with a clear message.
- `embeddings/voyage.py`: Voyage AI embeddings, 1024 numbers each. Documents and questions use different input types, as the model expects. Voyage is a separate service from Claude, with its own key.
- pgvector storage with an HNSW index for fast similarity search.
- Search returns the four closest passages and drops any below `AGRIFLOW_MIN_SIMILARITY` (default 0.35).
- The database image is now `pgvector/pgvector:pg18`, on the same data volume. Existing data was kept.

**Found and fixed on the way:** `.env` values with the `AGRIFLOW_` prefix were ignored. Every setting now accepts both its prefixed and plain name, and a test checks it.

**Added after the first live test**
- The assistant can call `search_knowledge`, so it cites the knowledge base. Tested with a Kentucky wheat guide: the answer quoted page 5 for the nitrogen rule, which matches the PDF.

**Checked:** 90 tests passed in total, 15 of them new. Lint was clean. A live test on the test database embedded a two-page document, found and cited the right page, and refused an unrelated question. The test rows were then cleared.

**Open items**
- The similarity threshold (0.35) and the chunk size are starting values, not measured ones. Phase 9's evaluation set is the place to tune them.
- Uploaded documents cannot be deleted yet.
- **No knowledge base screen.** Upload, list and ask are API routes only. The interactive documentation at `/docs` is the way to use them today.

---

## Phase 9: Cost, caching and evals

**Goal:** make the system cheaper and measurable before it grows further.

**Claude features:** prompt caching, Message Batches, token counting, effort settings per task, and the Models API for capability checks.

**Connections**
- **Evaluation set** (`evals/cases.json`, 14 cases at first, 16 by the end): each case asks a question through the real services and checks the answer against fixed rules. Results go to `evals/results/`.
- **Evaluation gate** (`python -m evals --live --gate`): compares a run with `evals/baseline.json` and fails if any previously passing case now fails.
- **Nightly batch** (`python -m agriflow.batch submit`, then `collect`): one batch request per field, at half price. Each result is checked against the recommendation format and saved in the `batch_answers` table (Phase 9.5; earlier it was saved as files).
- **Cost logging:** every Claude call records input, output, cached and estimated cost, and the runner adds them up per case.

**What changed**
- **Prompt caching** on the long soil report, the assistant's instructions and the tool list. Cost for the set fell from $0.0046 to $0.0031 with no change in results.
- **No search when the knowledge base is empty.** `search_knowledge` is left out of the tool list, so a question takes one round, not two.
- **Labelled general answers.** When no passage matches, the assistant says so, gives general guidance, and labels it as general knowledge.
- **Effort set per feature.** Chat and structured answers use thinking off and low effort.
- **Photo preparation.** Photos with a side longer than 1,024 pixels are shrunk before sending. One 3,000 by 2,000 test photo fell from 4,733 input tokens to 954.
- **Crop lookup fixed.** The assistant checks a field's crops with `list_crops` before saying what is planted.

**Results**
- **Baseline (29 November 2026):** 14 of 14 cases passed. The first run had 5 errors, all from Voyage's rate limit of 3 requests a minute without a payment method. The embedding client now waits 21 seconds between requests. The re-run passed all five.
- **Gate (30 November 2026):** 16 of 16 passed, at about $0.0037 for the set.
- **Batch (29 November 2026):** a one-field batch ended and saved a valid recommendation. The Console export shows the batch charge at $0.00016.

**Found and fixed during live testing**
- The batch API needs the output schema to be closed (`additionalProperties: false`). A test now checks it.
- The page-citation rule was too strict about spacing (`p.5` and `p. 5`).
- Voyage's rate limit applies across separate runs, so runs that use embeddings need a pause between them.

**Limits**
- The evaluation is rule-based. It doesn't judge wording or reasoning. AI judging with spot checks is the next step.
- The gate runs by hand. Running it on every push needs a CI service with the API keys stored as secrets, which is a later step.
- Still open: running the gate automatically on every push. The rule is to measure cost on the set before and after each change; that is a habit, not yet an automated check.
