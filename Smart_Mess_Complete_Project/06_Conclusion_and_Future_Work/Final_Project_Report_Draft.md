# Smart Mess — Final Project Report Draft

**A Low-Cost Food-Waste Measurement and Reduction System for Campus Dining**  
**Course:** 2026CSAE102 — Technology and Sustainability  
**Institution:** Bennett University  
**Team listed in Milestone 1:** Payas Rai (S26CSEU3269, Batch 111); Mohit Thakral (S26CSEU2920, Batch 106)

> This is a structured draft. Complete pending sections using genuine project evidence. Do not submit the placeholders as completed work.

## Abstract

Smart Mess is a proposed low-cost system to support measurement and reduction of food waste in campus dining. The design combines a weigh-and-log process with a web dashboard that summarises waste by meal period and date. The intended hardware pathway uses a load cell, HX711 amplifier, ESP32 and Wi-Fi to send readings to a data store and dashboard. A browser-based software prototype has been developed to demonstrate record entry, record management, analytics, insights and reporting using illustrative sample data. Physical sensor integration and local field validation remain future work.

## Chapter 1 — Introduction

Food waste in institutional dining can arise when food prepared and served exceeds actual demand and when diners leave edible food uneaten. A consistent measurement method can help separate overproduction from plate waste and allow operations teams to evaluate targeted changes. Smart Mess follows a measure-first principle: record a specific waste stream with meal-period context, review patterns, and test small changes only after a baseline is established.

**Objectives:** (1) define a safe, repeatable food-waste measurement workflow; (2) provide structured meal-level records; (3) visualise trends and comparisons; (4) support staff review of preparation and portion decisions; and (5) evaluate future changes using comparable baseline and follow-up data.

## Chapter 2 — Literature / Existing Work

The Milestone 1 proposal cites UNEP's Food Waste Index Report 2024 and a 2024 campus-canteen quasi-experimental study. Existing approaches include manual audits, awareness campaigns, menu/portion adjustments and digital monitoring. Smart Mess does not claim that no solutions exist; it explores whether a lightweight and locally usable weigh-and-log process can improve consistency of measurement and feedback.

## Chapter 3 — Problem and Requirement Analysis

The target setting proposed is one Bennett University campus mess/cafeteria, subject to permission. Stakeholders include the mess/kitchen manager, kitchen and service staff, students/diners, housekeeping/waste handlers and university administration. The initial scope distinguishes edible plate leftovers from serving-vessel leftovers, untouched surplus and kitchen-preparation waste.

**Functional requirements:** create and maintain dated meal-wise records; label record source; calculate totals and averages; compare meal periods; display descriptive observations; export records. **Non-functional requirements:** simple use, readable charts, local prototype portability, data integrity, transparent source labels and non-identifying aggregate data.

## Chapter 4 — Proposed Solution and Design

The proposed physical data path is load cell → HX711 → ESP32 → Wi-Fi → data storage → dashboard. The detailed design PDF in `02_Design_and_Architecture/` includes system architecture, workflow, data-flow, modules and UI wireframe. The software prototype uses a record object with id, date, time, meal, weight, source and notes.

## Chapter 5 — Implementation

The current build is a standalone HTML/CSS/JavaScript website. It includes a dashboard, waste-record module, meal analytics, insights and actions, a system architecture explainer, reports and settings. Browser LocalStorage provides same-device persistence. A manual entry and a generated simulated reading are supported. The app is not connected to a real scale or ESP32.

## Chapter 6 — Testing and Demonstration

Static checks recorded at package creation: the inline JavaScript passed Node.js syntax validation; the HTML parsed successfully; no duplicate element IDs were found; all navigation page targets matched an element ID. Full browser interaction tests have not been independently completed in this environment. Complete the manual checklist in `04_Testing_and_Demonstration/` and insert genuine screenshots/recording before final submission. Hardware tests will only be possible after assembly.

## Chapter 7 — Results and Discussion

The available result is a software demonstration of record entry and dashboard calculations using illustrative records. The example dataset demonstrates meal-wise grouping and charting only. It is not a campus baseline. No measured reduction, sensor accuracy, financial saving, carbon saving or local stakeholder outcome is available to report yet.

## Chapter 8 — Sustainability / Business / Research Contribution

The primary SDG connection is SDG 12 (Responsible Consumption and Production), with supporting relevance to SDG 13 (Climate Action) and SDG 2 (Zero Hunger). The sustainability contribution is currently a measurement-and-decision-support design. Any quantified impact requires a verified baseline, comparable follow-up measurements and defensible conversion factors. The proposed value to dining operations is improved visibility of meal-wise waste patterns and a structured way to review preparation/portion practices.

## Chapter 9 — Conclusion and Future Scope

The software prototype demonstrates the digital workflow. The next stage is to secure access and permissions, standardise the weighing protocol, assemble and calibrate hardware, implement telemetry and storage, conduct a baseline pilot and evaluate one approved intervention. The conclusion should be updated after these activities with real results and limitations.

## References

See `10_References_and_Course_Material/REFERENCES.md`. Add any further sources consulted and ensure every in-text citation has a matching reference.

## Appendices to add after actual work

- Approved permission record (if applicable).
- Completed measurement protocol and raw field data.
- Genuine observation notes and consent-safe photographs (if permission allows).
- Genuine stakeholder discussion notes and feedback.
- Completed software/hardware test logs.
- Actual demo screenshots/video.
- Individual contribution evidence and version history.
