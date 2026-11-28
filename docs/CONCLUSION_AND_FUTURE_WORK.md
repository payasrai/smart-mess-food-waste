# Conclusion and Future Work

## Conclusion
Smart Mess demonstrates a practical software workflow for recording and reviewing food-waste weights across campus dining periods. It provides a starting point for consistent data capture and descriptive analysis, while keeping illustrative data clearly separate from actual measurements.

The current work is a browser-based prototype only. Its value is to demonstrate the workflow and clarify the requirements for a responsible field implementation, not to claim that campus waste has already been reduced.

## Prioritised future work

### 1. Validate the software workflow
Complete the manual test plan, fix issues found, test on a mobile viewport and collect genuine usability feedback with permission.

### 2. Establish a measurement protocol
Agree on collection points, container tare, meal windows, weighing frequency, record ownership and handling of missing or unusual readings.

### 3. Prototype the sensor stack
Select a load cell, design a safe mounting arrangement, interface it with an HX711 and ESP32, and document calibration against known masses.

### 4. Add reliable data transmission
Implement local buffering, network retry, timestamps, device identifiers and duplicate protection before connecting a backend.

### 5. Conduct a small, approved campus pilot
Obtain required university and mess permissions. Start with a limited number of weighing points and validate measurement repeatability and staff workflow.

### 6. Evaluate an intervention
Collect a defensible baseline, introduce one clearly described intervention, and compare like-for-like measurements while accounting for diners served, menu and food prepared.

## Risks to manage
Measurement drift, water or cleaning damage, unsafe mounting, connectivity loss, staff burden, inconsistent collection practices, privacy concerns and over-interpretation of incomplete data.
