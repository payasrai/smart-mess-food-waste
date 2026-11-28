# Test Plan

## Scope

This plan covers the current software prototype and the future sensor pathway. The application is a front-end demonstration; hardware integration is not implemented.

## Software test cases

| ID | Test | Expected result | Status at package creation |
|---|---|---|---|
| SW-01 | Load `index.html` in a modern browser | Dashboard loads and displays demo-data notice | Requires team manual verification |
| SW-02 | Navigate to each module | Correct page becomes active; no missing page | Navigation targets pass static ID check; manual browser test pending |
| SW-03 | Save a valid manual record | Record appears in table and summaries recalculate | Requires team manual verification |
| SW-04 | Generate a simulated value | Value appears and source is `Simulated Sensor` | Requires team manual verification |
| SW-05 | Submit invalid/empty weight | Validation prevents invalid record | Requires team manual verification |
| SW-06 | Edit a record | Updated fields replace old values; summaries refresh | Requires team manual verification |
| SW-07 | Delete a record and confirm | Record is removed; summaries refresh | Requires team manual verification |
| SW-08 | Apply meal/source/date filters | Visible records and dashboard values match filter | Requires team manual verification |
| SW-09 | Refresh browser with persistence enabled | Locally saved records remain | Requires team manual verification |
| SW-10 | Export CSV | CSV contains current record values and headings | Requires team manual verification |
| SW-11 | Reset dataset | Starter illustrative dataset is restored after confirmation | Requires team manual verification |
| SW-12 | Resize to mobile viewport | Navigation and content remain usable without horizontal overflow | Requires team manual verification |

## Static source checks performed in the build environment

- JavaScript parser check using Node.js `--check`: passed.
- HTML parsed with BeautifulSoup: passed.
- Duplicate HTML IDs: none found.
- Navigation `data-page` targets without a matching element ID: none found.

A browser-interaction run was attempted in the build environment but Chromium navigation was blocked by the environment policy. Therefore create/edit/delete, CSV download, persistence and responsive behaviour are **not** claimed as independently automated in this report. The team should complete the manual checklist locally and update the statuses with actual results.

## Hardware test plan — after assembly

| ID | Test | Method | Status |
|---|---|---|---|
| HW-01 | Load-cell calibration | Apply known reference weights across the intended range and record error | Not started — hardware not integrated |
| HW-02 | Repeatability | Repeat the same known load and compare readings | Not started |
| HW-03 | Tare behaviour | Verify empty container baseline and tare reset | Not started |
| HW-04 | ESP32 reading | Confirm stable data acquisition from HX711 | Not started |
| HW-05 | Wi-Fi transmission | Check successful delivery, retries and loss handling | Not started |
| HW-06 | Metadata correctness | Confirm each reading has correct date, time and meal label | Not started |
| HW-07 | End-to-end workflow | Compare sensor measurement against the dashboard record | Not started |

## Safety and data integrity

Use a stable, cleanable weighing platform and do not handle unsafe waste. Record aggregate data only. Keep actual raw readings, tare notes, calibration details and missing-data flags. Do not fill missing values by guessing.
