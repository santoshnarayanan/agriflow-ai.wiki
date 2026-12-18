# Photo check

_Last updated 18 December 2026, describing `main` at commit `52d5b99`._

The Photo check screen looks at a photo of a crop and gives a written assessment. It is a visual opinion from a language model, not a measurement. Read this page before relying on it.

## What you need

- **A photo**, as a JPEG, PNG or WebP, up to 5 MB.
- **Optionally, a field.** Choosing one adds its name, area and recorded crops to the request.
- **No document.** You don't upload a PDF or any other file. The photo is the only input.

## What happens, step by step

1. **The browser checks the size** before uploading, so an oversized file gets a quick message.
2. **The server checks the contents.** It reads the first bytes of the file to confirm it is a JPEG, PNG or WebP. The file name and the declared type are ignored. Empty files and files over 5 MB are rejected.
3. **Large photos are shrunk.** If the longest side is over 1,024 pixels, the photo is reduced and saved as a JPEG. This keeps the input small and the cost down.
4. **The request is built.** The photo goes to Claude with the farming rules, a task that asks for a visible-only assessment, and the field context if you chose one.
5. **Claude answers in a fixed format.** The reply must contain a summary, likely issues, a confidence level, recommended steps, what the photo cannot show, and whether to seek an expert. The app checks the reply against that format and rejects a reply that doesn't match.
6. **You see the assessment,** labelled as a starting point for an expert.

## Which model does the work

Claude's vision, through the same client as every other feature. The default model is `claude-haiku-5-5`, set in `src/agriflow/config.py`. No separate computer vision model is involved. A dedicated disease-detection model is planned for Phase 17.

## How it reaches its conclusion

It doesn't measure anything. Claude describes what it can see in the photo and reasons from that, using its general knowledge of crops. The instructions tell it to:

- describe only what is visible
- give confidence as low when the cause could be several things
- set "seek an expert" when a person should look at the crop
- never claim a certain diagnosis

## What the photo cannot tell you

- **Numbers.** A photo cannot give a pH, a moisture level or a nutrient value. Those come from a soil test (see the [Soil report](Features#soil-report)) or from the [Readings](Readings-screen) data.
- **Causes that look alike.** Many problems look the same in a photo. The assessment says so when that is the case.
- **Accuracy in the field.** The repository has no labelled set of crop photos, so the photo check has never been measured against known answers. Its quality is unknown.

## Not built yet

- A labelled photo set and an evaluation of the photo check. Phase 7 listed this as an open item, and it has not been done.
- A dedicated disease-detection model, compared with Claude's vision. Planned for Phase 17.
- Saving the photo and its assessment. Nothing is stored today.

## Related

- [Features and screens](Features): how the photo check compares with the other screens
- [Knowledge base (RAG)](Knowledge-base-RAG): the separate feature that answers from uploaded documents
