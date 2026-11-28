# System Design and Architecture

## Proposed measurement-to-insight flow

1. **Weighing point:** a waste container or weighing platform is placed on a suitably rated load cell.
2. **Signal conditioning:** an HX711 module reads the low-level load-cell signal and provides a digital measurement.
3. **Edge controller:** an ESP32 reads the sensor, applies calibration, timestamps the measurement and associates it with a meal period.
4. **Transport:** Wi-Fi can transmit structured records to a future backend. Retry and offline buffering behaviour must be designed and tested.
5. **Storage:** a database stores timestamp, meal, weight, device/source and optional notes.
6. **Dashboard:** totals, daily trends and meal comparisons help users decide what to investigate.

## Current implementation boundary

The current browser prototype implements only the user-facing software demonstration and local persistence. It can accept manually entered records and sample/simulated records. It does not connect to a load cell, HX711, ESP32, Wi-Fi telemetry service or remote database.

## Suggested record schema

| Field | Meaning |
|---|---|
| id | Unique record identifier |
| date / time | Local date and time of the observation |
| meal | Breakfast, lunch, snacks or dinner |
| weightKg | Recorded waste weight in kilograms |
| source | Illustrative sample, simulated entry or manual entry |
| notes | Optional context such as menu or collection notes |

## Design considerations for future hardware
- Select a load cell and mechanical mounting arrangement rated for the expected container and waste load.
- Tare the empty container before measurement.
- Calibrate using known reference masses across the operating range.
- Document drift, vibration, moisture, cleaning and overload conditions.
- Prevent duplicate submissions and retain local readings if network connectivity fails.
- Protect staff and student privacy; avoid collecting personal identifiers when aggregate data is sufficient.
