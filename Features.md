# Features

_Last updated 18 December 2026, describing `main` at commit `52d5b99`._

The app has six screens. Each one uses Claude in a different way, so each one behaves differently. This page explains what happens when you use each screen, and how the Chat and the Assistant differ.

## Chat or Assistant: which to use

These two screens look alike, but they work differently.

| | Chat | Assistant |
|---|---|---|
| **What it is for** | A conversation about farming in general, or about the farm you picked | A question that needs facts from the app's own data |
| **Remembers earlier messages** | Yes. The browser sends the whole conversation with each message. The server keeps nothing. | No. Each question stands alone. |
| **Looks things up** | No. It answers from general knowledge and the farm's fields and crops, which the app adds to the prompt. | Yes. It calls tools for farms, fields, crops, readings, irrigation, weather, the knowledge base and code. |
| **Shows its work** | No | Yes. The answer lists the tools it used. |
| **Reply appears** | As it is written (streaming) | All at once, when finished |
| **Soil, weather and irrigation data** | Not visible. It tells you to ask the Assistant. | Visible through the readings tools. |

**Rule of thumb:** use Chat to talk something through. Use the Assistant when the answer should come from your data, or when you want to see where it came from.

## Chat

**Route:** `POST /chat/stream`

1. You write a message, optionally with a farm chosen.
2. The browser sends the whole conversation so far, not only the new message.
3. The server adds the farming rules, the farm's fields and crops, and the last 10 messages to the prompt.
4. Claude's reply streams back word by word. You can press Stop.

The server keeps no chat history. Clear wipes the conversation from the screen only.

## Assistant

**Route:** `POST /agent/ask`

1. You ask one question, optionally with a farm chosen. Questions are limited to 1,000 characters.
2. Claude decides which tools to call. Each tool call is checked by the app before it runs. The tools are:
   - `list_farms`, `get_farm`, `list_fields`, `list_crops`: your farm data
   - `get_soil_moisture`, `get_soil_temperature`, `get_soil_moisture_forecast`, `get_weather`, `get_irrigation`: readings
   - `search_knowledge`: passages from the knowledge base, with page numbers
   - code execution: short calculations on the readings
3. The loop stops when Claude answers, or after 5 rounds.
4. The answer appears with the tools it used. If the data is simulated, the answer says so.

If nothing in the knowledge base matches, the assistant says so and gives general guidance, labelled as general knowledge.

## Fields

**Route:** `POST /fields/{id}/recommendation`

1. Choose a farm, then add a field or pick an existing one.
2. Press **Get recommendation** on a field.
3. Claude returns a structured recommendation: summary, urgency, actions, confidence and data gaps. The app checks the structure before showing it.

This is one answer for one field. It is not a conversation. A nightly batch can produce the same recommendations for every field (see [Phases 6 to 9](Phases-6-to-9)).

## Photo check

Full detail is on the [Photo check](Photo-check) page.

**Route:** `POST /diagnoses`

1. Upload a photo of a crop: JPEG, PNG or WebP, up to 5 MB. You can tie it to a field.
2. The app checks the file's contents, not its name, and shrinks large photos before sending.
3. Claude returns an assessment: summary, likely issues, confidence, safe next steps, what the photo cannot show, and whether to seek an expert.

The result is a starting point for an expert, never a certain diagnosis. Text inside a photo is treated as data, not as instructions.

## Soil report

**Route:** `POST /soil-reports/ask`

1. Upload a PDF of a soil report, up to 10 MB, and type a question.
2. Claude reads the report and answers.
3. The answer quotes the passages it used, with page numbers.

A scanned PDF with no text layer gives no citations. It needs OCR first.

## Readings

**Routes:** the readings routes under `/fields/{id}` and `/farms/{id}`

1. Choose a farm and a field.
2. The screen shows soil moisture, the forecast, the scorecard, irrigation and rain.
3. Every chart carries its source. Simulated data is labelled as simulated.

Claude does not draw these charts. The numbers come from the database and the forecasting code. See [Phase 10](Phase-10) and [What a reading is](Readings-screen#what-a-reading-is).

## Knowledge base

Full detail is on the [Knowledge base (RAG)](Knowledge-base-RAG) page.

**Routes:** `POST /knowledge/documents`, `GET /knowledge/documents`, `POST /knowledge/ask`

There is no screen for the knowledge base yet. You can upload PDFs, list them and ask questions through the API documentation at http://127.0.0.1:8000/docs when the server is running. The Assistant uses the knowledge base through `search_knowledge`, so its answers can cite your documents.

## Not built yet

- Login and roles (Phase 18). Anyone who can reach the server can use every screen.
- A screen for the knowledge base.
- Real sensor data. Everything on the Readings screen is simulated.
