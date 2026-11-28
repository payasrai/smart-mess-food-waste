# Smart Mess — Campus Food-Waste Measurement & Reduction

A low-cost, browser-based prototype to record, monitor and analyse food waste in campus dining. The project is aligned with **UN SDG 12: Responsible Consumption and Production**.

## What is in this repository

- **Runnable demo:** open `prototype/index.html` in a modern browser.
- **Project overview:** problem framing, objectives, scope and stakeholder context in `docs/PROJECT_OVERVIEW.md`.
- **System design:** proposed measurement flow and software/hardware boundary in `docs/ARCHITECTURE.md`.
- **Testing guide:** manual checks for the browser demo in `docs/TEST_PLAN.md`.
- **Results and limitations:** clear distinction between a software prototype and a real campus deployment in `docs/RESULTS_AND_LIMITATIONS.md`.
- **Future work:** staged path to calibration, sensor integration and a campus pilot in `docs/FUTURE_WORK.md`.
- **Illustrative data:** `data/illustrative_demo_dataset.csv`.

## Run the prototype

1. Clone or download this repository.
2. Open `prototype/index.html` in Chrome, Edge, Firefox or Safari.
3. Add, filter and delete local waste records, inspect the dashboard, and export the current records as CSV.

No build tools, package installation, server or API key are required. The demo stores entries in the current browser using localStorage.

## Important status and data note

This is a **software prototype**. Its preloaded data are explicitly illustrative and are not measurements from Bennett University. Simulated entries are not live sensor readings. The current repository does not claim physical load-cell/HX711/ESP32 integration, live telemetry, a remote backend, stakeholder interviews, a completed campus pilot, or measured waste reduction/carbon savings.

## Team

- Payas Rai — S26CSEU3269 — Batch 111
- Mohit Thakral — S26CSEU2920 — Batch 106

## Academic integrity

Record only genuine implementation, testing, field observations and feedback as completed. Use the testing guide to record checks actually performed by the team.
