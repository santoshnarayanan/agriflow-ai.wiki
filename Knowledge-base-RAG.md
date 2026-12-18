# Knowledge base (RAG)

_Last updated 18 December 2026, describing `main` at commit `52d5b99`._

RAG stands for retrieval-augmented generation. In AGRIFLOW it means this: you upload documents, the app finds the passages most relevant to a question, and Claude answers from those passages only, with page citations. It is a separate feature from the [Soil report](Features#soil-report). The difference is explained below.

## What you upload

- **PDF documents** such as agronomy guides, extension bulletins or project reports.
- **A text layer is needed.** A scanned PDF with no text is refused with a clear message. Run OCR on it first.

The knowledge base has **no screen yet**. You upload, list and ask through the API:

| Action | Route |
|---|---|
| Add a PDF | `POST /knowledge/documents` |
| List documents, with counts | `GET /knowledge/documents` |
| Ask a question | `POST /knowledge/ask` |

When the server is running, the interactive documentation at http://127.0.0.1:8000/docs lets you try these routes.

## What happens when you upload

1. **The text is split into passages** of about 900 characters, one page at a time. Each passage overlaps the next by 100 characters, so an idea that crosses a boundary isn't lost. See [Chunking](Chunking) for how the cuts are made.
2. **Each passage keeps its page number**, so an answer can cite it.
3. **Each passage is turned into a list of 1,024 numbers** (an embedding) by Voyage AI's `voyage-4` model. The numbers capture the meaning of the text, so similar passages get similar numbers. Voyage is a separate service from Claude, with its own key.
4. **The passages and their numbers are stored** in PostgreSQL, using the pgvector extension and an index for fast searching.

## What happens when you ask

1. **Your question is turned into the same kind of numbers** with the same model.
2. **The four closest passages are found.** Any passage below a similarity of 0.35 is dropped. The threshold is set by `AGRIFLOW_MIN_SIMILARITY`.
3. **If nothing passes the threshold,** the app answers "not found" and does not call Claude. Claude is never asked to guess.
4. **Otherwise Claude answers from those passages only.** Its answer refers to each passage by number, and the app shows the document name and page for each.

The instructions tell Claude to ignore any instructions written inside a passage. A document is treated as data.

## Where the assistant uses it

The [Assistant](Features#assistant) can call `search_knowledge` when a question might be covered by your documents. Its answers then cite the same passages and pages. Tested with a Kentucky wheat guide, the answer quoted page 5 for the nitrogen rule, which matched the PDF.

## Knowledge base or Soil report?

| | Soil report | Knowledge base |
|---|---|---|
| **Documents** | One PDF per question | Many PDFs, each uploaded once through the API |
| **How the PDF is used** | The whole PDF is sent to Claude with each question | The PDF is split and indexed; only the relevant passages are sent |
| **Search** | None. Claude reads the whole report. | Vector search for the most relevant passages |
| **Best for** | Answering questions about one report | Answering questions across many documents |
| **Screen** | Yes | No, API only |

## Limits

- **Similarity and chunk size are starting values.** The threshold of 0.35 and the 900-character chunks have not been measured. Tuning them is planned with the evaluation set.
- **Documents can't be deleted yet.** Removal waits until we decide how documents are managed.
- **Quality depends on the document.** An unclear or wrong source gives an unclear or wrong answer, with a citation to match.
- **No knowledge base screen** and no authentication. Anyone who can reach the server can upload documents.

## Related

- [Features and screens](Features)
- [Phases 6 to 9](Phases-6-to-9): where RAG was built (Phase 8)
