# Design Description and Decisions

## Overall design

Smart Mess combines a proposed low-cost sensor measurement system with a browser-based analytics interface. The intended workflow measures selected food-waste material after a meal, labels each reading with a timestamp and meal category, stores the record, and displays totals, comparisons and trends.

## Proposed hardware / data architecture

`Load Cell → HX711 Amplifier → ESP32 Microcontroller → Wi-Fi / Data Transmission → Data Storage → Smart Mess Dashboard`

- **Load Cell:** converts force from the waste container and contents into an electrical signal.
- **HX711:** amplifies and digitises the load-cell signal for microcontroller use.
- **ESP32:** planned controller to read the value and package measurement metadata.
- **Wi-Fi:** planned route for transmitting readings to a data service.
- **Data storage:** intended store for timestamped records.
- **Dashboard:** calculates summaries and displays charts, filters and observations.

## Current prototype boundary

The delivered prototype is a front-end web application. It demonstrates the record-to-dashboard software flow using preloaded illustrative sample data, manual entries and generated simulated readings. Physical sensor components, firmware, live telemetry, an API endpoint and a remote database are not integrated.

## Software modules

1. Product overview / landing page.
2. Dashboard with calculated KPIs and trend/meal comparisons.
3. Waste records with create, edit, delete, filter and sort operations.
4. Meal analytics.
5. Insights and operational recommendations.
6. Proposed system architecture explainer.
7. Reports with CSV export and print view.
8. Settings for local data persistence and resetting the illustrative dataset.

## Data model in the current software

`id, date, time, meal, weight, source, notes`

The source field distinguishes `Sample`, `Manual Entry` and `Simulated Sensor`. The original Milestone 1 plan also proposed food category/menu item, quantity prepared, quantity served and meals served. Those extra operational fields should be considered for a later field-pilot version.

## Key design choices

- Use a consistent meal category and date/time on each record.
- Calculate dashboard values from the records rather than storing independent KPI values.
- Label sample and simulated readings so they cannot be mistaken for actual measurements.
- Use browser LocalStorage for a self-contained demonstration without backend setup.
- Keep the first pilot transparent and measurable; defer predictive/AI features until a reliable dataset exists.
