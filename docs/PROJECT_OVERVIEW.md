# Project Overview

## Project title
**Smart Mess: A Low-Cost Food-Waste Measurement and Reduction System for Campus Dining**

## Problem context
Campus dining operations generate food waste at multiple points, including preparation, serving and plate return. Without consistent measurement, dining teams may find it difficult to identify when and where waste is accumulating. A simple measurement and review workflow can help establish a baseline and support evidence-led operational decisions.

## Aim
Develop a low-cost prototype concept that helps a campus dining team record food-waste weights, compare patterns across meal periods and review data before selecting interventions.

## Objectives
1. Provide a simple way to record date, time, meal, weight, source and notes.
2. Summarise recorded waste by day and meal period.
3. Make sample data and simulated readings visibly distinguishable from real measurements.
4. Export records for further analysis.
5. Define a plausible future path toward sensor-assisted weighing.

## Intended users and stakeholders
- Dining and mess operations staff who oversee food preparation and service.
- Students who generate plate waste and may participate in awareness or portion-choice initiatives.
- Facilities and sustainability teams who coordinate waste handling and sustainability reporting.
- Project team members responsible for prototype development, testing and documentation.

## Scope of the current software demonstration
The browser demo supports local record creation, filtering, deletion, dashboard summaries and CSV export. It uses browser localStorage and sample records. It is designed to demonstrate a workflow, not to establish actual campus waste levels.

## Out of scope / not yet implemented
Physical weighing hardware, load-cell calibration, HX711 signal acquisition, ESP32 firmware, network telemetry, cloud database, authenticated user roles, live campus deployment and measured impact evaluation.

## Success criteria for a future pilot
A future pilot should demonstrate repeatable calibrated measurements, traceable records, reliable operation across meal periods, staff usability, and a documented comparison against a suitable baseline. Any claimed reduction should be supported by comparable pre/post measurements and clear methodology.
