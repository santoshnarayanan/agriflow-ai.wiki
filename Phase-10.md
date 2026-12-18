# Phase 10: time-series data and forecasting

_Last updated 18 December 2026, describing `main` at commit `c2304dc`. The full record is in [`docs/phases.md`](https://github.com/santoshnarayanan/agriflow-ai/blob/main/docs/phases.md)._

**Status: done, with caveats.** Every reading in this repository is **simulated**. The 168-hour forecast does not beat "same as now" reliably. Read [Real or simulated](Readings-screen#real-or-simulated) before drawing any conclusion.

## What a reading is

A reading is one measurement at one time. See [What a reading is](Readings-screen#what-a-reading-is) for the four kinds: soil moisture, soil temperature, weather, and irrigation.

Phase 10 is the first phase where the system holds data that changes over time. It stores readings, summarises them, forecasts soil moisture, and gives the assistant tools to answer questions about them.

## How the pieces connect

    Readings screen (React)
      -> GET /fields/{id}/soil-moisture            -> ReadingService.soil_moisture_summary
      -> GET /fields/{id}/soil-moisture/daily      -> continuous aggregate soil_moisture_daily
      -> GET /fields/{id}/soil-moisture/forecast   -> seasonal forecast (pure Python, no Claude)
      -> GET /fields/{id}/soil-moisture/scorecard  -> backtest against "same as now"
      -> GET /fields/{id}/irrigation               -> irrigation events
      -> GET /farms/{id}/weather                   -> weather summary
      -> GET /fields/{id}/soil-temperature         -> soil temperature summary

    Assistant (Claude)
      -> tool loop -> get_soil_moisture, get_soil_temperature, get_soil_moisture_forecast,
                      get_weather, get_irrigation
      -> code execution (server tool) for simple statistics on the readings

    Data in
      scripts/seed_readings.py          simulated readings, for demos
      scripts/import_readings.py        CSV from a real source (checked before anything is stored)

    Storage
      TimescaleDB hypertables (7-day chunks, compression after 7 days, two-year retention)
      continuous aggregate soil_moisture_daily (refreshed hourly over the last 30 days)

The numbers are calculated in code. Claude reads the results and explains them. This is the separation the phase was built to teach: a forecasting model makes predictions, and Claude only explains them.

## Built

**Storage**
- Migrations `3e8b1d6f0a24` (soil moisture and weather), `c4a7e2f19b30` (soil temperature), `5b9d0c2a7f41` (daily aggregate) and `7d2a9e4c1b58` (irrigation).
- Every reading row carries a `source`. Simulated rows are labelled, and the import script refuses rows marked `simulated`.
- `ReadingRepository` writes readings idempotently, so importing the same data twice stores nothing new.

**Forecast and scorecard** (`src/agriflow/forecasting/`)
- A seasonal model anchored on the latest reading, with a damped drift of 0.9 per hour. It is compared with "same as now" on a held-out window.
- The 24-hour test was revised on 5 December 2026. At a 24-hour horizon the model must beat "same as now" on at least 60% of fresh simulated seeds. It does: 124 of 200 (62%).
- The 168-hour result does not meet the bar: 146 of 200 fresh seeds.

**Assistant tools**
- `get_soil_moisture`, `get_soil_temperature`, `get_soil_moisture_forecast`, `get_weather`, `get_irrigation`. Each result carries its `source`, and the answer must say when data is simulated.
- Code execution is on by default (`AGRIFLOW_CODE_EXECUTION`). It lets the assistant calculate statistics on the readings instead of estimating them.

**API** (`src/agriflow/api/routes/readings.py`)
- Seven read-only routes, listed in the flow above. Each response has a `sources` list. The scorecard response says it is not the 24-hour seed test.

**Readings screen** (`frontend/src/components/ReadingsScreen.tsx`)
- A new tab. Pick a farm and a field, and see the soil moisture chart, the forecast, the scorecard, irrigation totals and a rain chart.
- The charts are plain SVG, so no new dependency was added.
- A notice appears when the latest reading is more than a day old, since the forecast starts from that reading.

**Data scripts**
- `scripts/seed_readings.py --days 60`: simulated readings for the farms and fields in the database.
- `scripts/import_readings.py --kind <kind> --file <csv>`: validates every row first, then stores the file or nothing. It refuses unknown field and farm IDs and rows marked `simulated`.

## How it was checked

- **Tests:** 190 in total, last run on this branch with the Podman database running. Forecast and tool tests run without a database. Endpoint tests (`tests/test_readings_api.py`) and daily aggregate tests (`tests/test_readings_db.py`) need it.
- **Browser check:** the Readings screen was checked for two farms, with no console errors. The empty-field state was not checked.
- **Import:** the parser is tested with valid and invalid files. The script has not been run on a real file, because none exists yet.

## Decisions

- **Calculations in code, not in Claude.** Forecasts and statistics are exact and repeatable. Claude is used only to explain them.
- **Simulated data is labelled everywhere.** Every response, every chart and every tool result carries its source.
- **A stored scorecard, not a claim.** The scorecard reports the error over one window. It does not claim the model works in general.

## Open items

- **168-hour forecast:** does not beat "same as now" reliably. Fixing it means a model change and a new evaluation on fresh seeds, which needs a decision.
- **Weather and irrigation do not feed the forecast.** They are shown and available to the assistant, but the model uses only soil moisture.
- **Daily aggregate:** read by the service and the Readings screen. The assistant's tools do not use it yet.
- **Real data:** nothing has been imported. Real readings would replace the simulated ones and need the forecast tested again.
- **Voyage payment method:** a decision for the owner of the key. Without it, embeddings are limited to 3 requests a minute.
- **Green Valley wheat document:** its original source is unknown, and the text in the repository is synthetic.
- **Pattern analysis** across rain, temperature and moisture is planned but not built.

## Claude features and concepts taught

- New read-only tools with strict schemas.
- Code execution as a server tool, for calculations on stored data.
- The split between a model's predictions and a language model's explanation.
- Honest evaluation: a backtest against a naive baseline, a revised criterion stated openly, and labels on simulated data.
