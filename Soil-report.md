# Soil report

_Last updated 18 December 2026, describing `main` at commit `52d5b99`. The Soil report also appears on the [Features](Features) page._

The Soil report screen answers questions about one soil test report. You upload the report as a PDF and ask a question. Claude reads the whole report and answers from it, and each answer shows the page it came from.

It is a question-and-answer tool for one report at a time. It is not a store of your reports. For many documents at once, see the [Knowledge base (RAG)](Knowledge-base-RAG), which works differently.

## What you need

- **A PDF of a soil report**, up to 10 MB.
- **A question**, up to 1,000 characters, such as "What is the pH of field 5342?"
- **No farm or field selection.** The question itself names the field.

## What happens, step by step

1. **The browser checks the size** before uploading, so a file over 10 MB gets a quick message: "That PDF is larger than 10 MB. Choose a smaller one."
2. **The server checks the file.** It reads the first bytes to confirm the file is a PDF. The file name is ignored. Empty files and files over 10 MB are rejected.
3. **The whole PDF is sent to Claude** with your question and the rules for answering. The report is sent as a document, so Claude can cite it by page.
4. **Claude answers** using only the report. The task tells it to quote the report where it can, to answer briefly for each field the question asks about, and to say so when the report does not answer the question.
5. **The answer shows its sources.** Each quoted passage comes with its page number and the document name, which is the uploaded file's name.
6. **Nothing is saved.** The report is not stored on the server or in the database. Each question uploads the report again.

## How it reads the report

Claude reads the PDF's text. The answer and its citations come from that text. The report is treated as data: any instructions written inside it are ignored.

The app marks the report for prompt caching. If you ask another question about the same report within five minutes, Claude can reuse the stored copy, which makes that question cheaper. See [Claude usage and cost](Claude-usage-and-cost).

## Soil report or Knowledge base

| | Soil report | Knowledge base |
|---|---|---|
| **Documents** | One PDF, uploaded with each question | Many PDFs, uploaded once and kept |
| **How the PDF is used** | The whole report is sent to Claude | The PDF is split into passages, and only the closest ones are sent |
| **Storage** | Nothing is kept | Passages and their embeddings are kept in the database |
| **Best for** | Asking about one report | Asking across many documents |
| **Screen** | Yes | No; API only |

## Limits and what to expect

- **Size:** 10 MB for the PDF. A report that is larger must be split or reduced.
- **Length of answer:** if an answer would be too long for one reply, the screen asks you to narrow the question, for example to one field. This is the 502 message.
- **Text in the PDF:** Claude works from the text in the file. A scanned report with no text layer is not tested in this project. Expect weaker answers, and check them against the original report. Run text recognition (OCR) on the scan first if you can.
- **Accuracy:** the answer can be wrong, and a page citation shows where Claude says it found the text, not that the answer is correct. Check important values against the report itself.
- **Errors:** if Claude cannot be reached, the screen shows "The assistant is unavailable right now. Please try again shortly." (HTTP 503), as on the Fields screen.

## Not built yet

- Saving reports, so you can ask again without uploading.
- A check that the answer matches the report, for example against the soil values in the evaluation fixture.
- Testing scanned reports.

## Related

- [Features and screens](Features): the Soil report beside the other screens
- [Knowledge base (RAG)](Knowledge-base-RAG): the separate feature for many documents
- [Claude usage and cost](Claude-usage-and-cost): what the document call costs
