# Chunking

_Last updated 19 December 2026, describing `main` at commit `40d85af`._

Chunking cuts a long document into smaller passages. It is the first step of the [Knowledge base](Knowledge-base-RAG). Search returns passages, not whole documents, so the document must be cut into pieces small enough to embed, search and cite.

Chunking happens once, when a PDF is uploaded. Each passage is then embedded with [Voyage AI](Voyage-AI) and stored.

## Why cut the document at all

- **Search works on passages.** A question is matched to the passages most like it. A whole report would match too much, and Claude would receive too much text to answer well.
- **Citations need a page.** Every passage keeps the page it came from, so the answer can say "page 5".
- **Size limits.** The embedding model and the answer step both work best with a short piece of text.

## How a document is cut

1. **Each page is handled on its own.** A passage never crosses a page break, so every citation points to one page.
2. **Whitespace is joined.** Line breaks and repeated spaces are collapsed into single spaces, so the cut doesn't depend on how the PDF was laid out.
3. **The text is cut at about 900 characters.** The cut is moved back to the last space before the limit, so no word is split in half. If there is no space nearby, the cut is made at the limit.
4. **Neighbouring passages overlap by 100 characters.** The next passage starts 100 characters before the end of the previous one. A fact that straddles a boundary therefore appears whole in one of the two passages.
5. **Each passage is numbered.** It keeps its page number and its position on that page.

A short page becomes one passage. An empty page produces no passages.

## The trade-off: small or large passages

| Smaller passages | Larger passages |
|---|---|
| Match a question more precisely | Match more loosely |
| Give Claude less surrounding context | Give Claude more context |
| Cost less per answer | Cost more per answer |
| More passages to store and search | Fewer, but longer, passages |

The 900-character size and 100-character overlap are starting values. They have not been measured against real questions. The evaluation set is the place to test other sizes, as noted on the [Knowledge base](Knowledge-base-RAG) page.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `AGRIFLOW_CHUNK_CHARS` | 900 | The largest passage size, in characters |
| Overlap | 100 | The characters repeated between neighbouring passages. Fixed in the code, not a setting. |

## What goes wrong

- **A scanned PDF.** A scan is a picture of text, with no text layer for the app to read. The upload is refused with the message "No text was found in this PDF. Scanned documents need OCR before they can be searched." Run text recognition (OCR) on the scan first.
- **A damaged PDF.** If the file can't be read, the upload is refused with "The PDF could not be read. Check that the file is not damaged."
- **A fact split badly.** A table or a list can break across passages in an odd place. The overlap helps with a fact that straddles a boundary, but not with a table whose parts sit far apart on a page.
- **A changed size.** Passages already stored keep the old size. To use a new size, upload the document again.

## Not built yet

- Chunking by section or heading. Cuts are made by character count only.
- Tables handled as tables. They are split like any other text.
- Measured sizes. The defaults have not been tested against real questions.

## Related

- [Knowledge base (RAG)](Knowledge-base-RAG): the feature that uses chunking
- [Voyage AI](Voyage-AI): the embeddings made from each passage
- [Soil report](Soil-report): a different approach, which sends the whole PDF to Claude
