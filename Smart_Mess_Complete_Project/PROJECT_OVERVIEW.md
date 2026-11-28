# SMART MESS

## Project title
**Smart Mess: A Low-Cost Food-Waste Measurement and Reduction System for Campus Dining**

**Measure. Understand. Reduce.**

Smart Mess is a proposed campus dining measurement and decision-support workflow. It aims to make food-waste quantities visible through a consistent weigh-and-log process and a dashboard that compares records by meal period and date.

### Problem
Food waste is difficult to address when amount, timing and type of waste are not recorded consistently. The first study is intended to define and weigh a specific waste stream rather than combine unrelated waste categories.

### Solution
A proposed load-cell and IoT pipeline can collect waste weights and send timestamped meal records to a data store and dashboard. The existing software prototype demonstrates manual/simulated record capture, dashboard metrics, analytics, insights and reporting.

### Current implementation
- Browser-based HTML/CSS/JavaScript application.
- Manual and simulated data-entry paths.
- Record CRUD, local persistence, filters, analytics and CSV export.
- Illustrative data only; no real campus measurements.
- No physical sensor or live ESP32 connection.

### Proposed architecture
`Load Cell → HX711 → ESP32 → Wi-Fi → Data Storage → Dashboard`

### Sustainability alignment
Primary: SDG 12 — Responsible Consumption and Production. Supporting: SDG 13 — Climate Action and SDG 2 — Zero Hunger.

### Team listed in original proposal
Payas Rai (S26CSEU3269, Batch 111) and Mohit Thakral (S26CSEU2920, Batch 106).

See `00_START_HERE/README.md` for the folder map and submission cautions.
