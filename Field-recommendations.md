# Field recommendations

_Last updated 19 December 2026, describing `main` at commit `40d85af`. The examples come from a live run on that day, using the Green Valley fixture farm. Answers vary a little from one run to the next._

A field recommendation is a short, structured piece of advice for one field. You get one by pressing **Get recommendation** on the [Fields screen](Features#fields). This page shows what kinds of advice the app can give, what the answer looks like, and why the examples are cautious.

## What goes into a recommendation

Claude sees only a short description of the field:

- the field's name and area
- its soil type, or "soil type not recorded"
- each crop recorded for it, with its sowing and harvest dates, or "No crops recorded for this field"

Claude is told to use only that data, to list what is missing, and to set confidence to low when key data is missing.

**Not in the description today:** soil test results, soil moisture or temperature readings, weather, irrigation records, and the soil report. The app has those, but the recommendation doesn't read them. So the advice cannot be based on them yet.

## What an answer contains

| Part | Values | Meaning |
|---|---|---|
| **Summary** | One or two sentences | The main point, written so a farmer can act on it |
| **Urgency** | `low`, `medium` or `high` | How soon to act |
| **Confidence** | `low`, `medium` or `high` | `low` when important data is missing |
| **Actions** | Up to five, in order | Concrete steps |
| **Data gaps** | A list | The data that is missing, and that would change the advice |

## Kinds of advice the app can give

With today's inputs, the advice falls into these groups:

1. **Gather the missing data.** The most common answer. It names the soil tests, records and observations needed before a real plan can be made.
2. **Monitor the crop and the soil.** Check emergence, plant density, moisture, and pests or disease, and record what is found.
3. **General practice for the soil type.** For example, the drainage and compaction risks of clay.
4. **Planning steps.** Record the intended crop, confirm the planting window, and check local guidance.
5. **Refer to an expert.** Confirm the plan with a local extension officer or agronomist once the data is in.

What the app does not give today: specific fertiliser rates, irrigation schedules or pest treatments. Those need the soil test results, readings and crop stage, which the recommendation cannot read yet. Claude is also told not to make claims beyond the data it was given.

## Example 1: a field with a crop but little data

**Plot A**, 7.5 ha, loam soil, wheat sown on 10 November 2026.

> **Summary:** Field Plot A (7.5 ha loam, wheat sown 10 Nov 2026) has too little data for a specific management recommendation. Monitor crop emergence and soil moisture, and gather the missing inputs before making fertiliser, irrigation or pest decisions.
>
> **Urgency:** low  **Confidence:** low
>
> **Actions**
> 1. Walk the field and record wheat emergence and plant density across several representative spots.
> 2. Check topsoil moisture by hand (feel test or probe) and log it so irrigation timing can be judged.
> 3. Enter soil test results (pH, nitrogen, phosphorus, potassium, organic matter) into AGRIFLOW-AI.
> 4. Scout for weeds, pests and disease at least weekly and record what is found.
> 5. Confirm the fertiliser and irrigation plan with your local extension officer or agronomist once the missing data is in.
>
> **Data gaps:** soil test results; wheat variety and seed rate; emergence date and current crop stage; rainfall and irrigation records since sowing; recent temperature data; fertiliser and pesticide history; pest, weed and disease observations; previous crop.

**Why it reads this way:** the field has a crop and an area, but no soil test, no readings and no emergence date. The advice is to gather data first, and the confidence is low.

## Example 2: a field with no crop recorded

**Plot B**, 5.0 ha, clay soil, no crop recorded.

> **Summary:** Field Plot B is 5.0 ha of clay soil with no crop recorded, so no crop-specific action can be recommended yet. Record the intended crop and basic soil test results before planning inputs.
>
> **Urgency:** low  **Confidence:** low
>
> **Actions**
> 1. Record the intended crop or planting plan for Field Plot B in AGRIFLOW-AI.
> 2. Take a soil test (pH, nutrients, organic matter) and log the results for this field.
> 3. Check drainage and compaction on clay soil before planting, since clay can waterlog and crack.
> 4. Confirm the planting window and local recommendations with a local extension officer or agronomist.
>
> **Data gaps:** no crop recorded; no soil test results; no rainfall, irrigation or drainage data; no planting dates or previous crop history; no pest, disease or weed history.

**Why it reads this way:** with no crop, there is nothing crop-specific to advise on. The one useful piece of general advice is about the soil type.

## What would change the advice

The advice gets more specific as the inputs get richer. Today's examples have few inputs, so they stay general. Inputs that would change them, but that the recommendation doesn't read yet:

- soil test results, from the [Soil report](Soil-report) or a lab
- the crop's growth stage, from the crop record
- soil moisture and rainfall, from the [Readings](Readings-screen) data
- the field's irrigation history

Adding these to the description is a code change, and it would need the [Evaluation gate](Evaluation-gate) run before it is merged. It would also change the examples on this page.

## Live or batch

Both paths produce the same structure. The button gives one answer for one field, immediately. The [Nightly batch](Nightly-batch) gives one answer for every field, later and at about half the price, stored in the database and shown on the Fields screen as the saved batch answer, with its date. On the field card, the saved batch answer sits above the live answer.

## Related

- [Features and screens](Features): the Fields screen
- [Nightly batch](Nightly-batch): the same advice for every field, overnight
- [Claude usage and cost](Claude-usage-and-cost): what a recommendation costs
