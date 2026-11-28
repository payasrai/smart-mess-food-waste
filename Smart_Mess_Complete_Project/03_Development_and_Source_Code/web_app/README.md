# Smart Mess — Milestone 2 Web Application

**Measure. Understand. Reduce.**

A presentation-ready, front-end software demonstration of a proposed campus food-waste measurement and reduction system.

## Open the application

1. Open `index.html` in a modern browser such as Chrome, Edge or Safari.
2. Start on the Overview dashboard. Use the left navigation to explore each module.

No build step, package installation or server is required. Google Fonts are used when an internet connection is available; system sans-serif fonts are used as fallback.

## Included modules

- **Product overview:** product introduction, core capabilities, SDG 12 connection and proposed workflow.
- **Overview dashboard:** calculated KPIs, date/meal/source filters, daily trend, meal-wise totals and recent records.
- **Waste records:** create, edit and delete entries; manual entry and generated simulated readings; search and sort.
- **Meal analytics:** meal-period totals, distribution and daily comparisons.
- **Insights & actions:** calculated observations from the current dataset, clearly separated from general recommendations.
- **System architecture:** selectable descriptions of the proposed Load Cell → HX711 → ESP32 → Wi-Fi → Data Storage → Dashboard pipeline.
- **Reports:** summaries, print layout and CSV export.
- **Settings:** local persistence toggle and reset to the illustrative starter dataset.

## Data and implementation status — important

- The preloaded measurements are **illustrative sample data only**. They are not Bennett University measurements.
- A generated value is labelled **Simulated Sensor** and does not come from a physical device.
- **Manual Entry** records are values typed into the form by the operator.
- The current app is a working front-end demonstration. Browser `localStorage` is used for local persistence when enabled.
- No load cell, HX711, ESP32, Wi-Fi telemetry endpoint or remote database is connected.
- No measured reduction, live sensor integration or verified campus impact is claimed.

## Storage behaviour

Records are saved in the current browser's local storage on the current device. They are not synchronized between devices and are not backed by a central database. Use **Reports → Download CSV** or **Settings → Export CSV** to keep a portable copy. Use **Settings → Reset dataset** to restore the starting illustrative records.

## Suggested live demo flow

1. Open Overview and explain the KPI cards and meal-wise summary.
2. Open Waste Records and generate a simulated value.
3. Save the reading and show the updated record list.
4. Return to Overview and show the updated dashboard metrics.
5. Open Meal Analytics and Insights & Actions.
6. Open System Architecture and explain which parts are proposed versus demonstrated.

## Project context

**Project:** Smart Mess — A Low-Cost Food-Waste Measurement and Reduction System for Campus Dining  
**Primary SDG:** SDG 12 — Responsible Consumption and Production  
**Team:** Payas Rai (S26CSEU3269) and Mohit Thakral (S26CSEU2920)
