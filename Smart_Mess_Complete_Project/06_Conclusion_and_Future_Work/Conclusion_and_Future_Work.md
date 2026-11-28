# Conclusion and Future Work

## Conclusion

Smart Mess proposes a practical way to make food waste in campus dining more visible through consistent measurement and a simple analytics dashboard. The Milestone 1 proposal defines a baseline-first approach: choose a specific waste stream, measure it consistently, review patterns and only then test a small operational change. The current Milestone 2 software prototype demonstrates the data-entry, record-management, dashboard, analytics and reporting portions of that concept using clearly labelled illustrative data.

The project has not yet completed physical sensor integration, live telemetry or a campus field pilot. Therefore, the present outcome is a software demonstration and design package, not a verified food-waste reduction intervention.

## Future work — recommended sequence

1. Obtain the necessary university/mess permissions and confirm a safe weighing point.
2. Finalise the measurement protocol, including waste-stream definition, container tare, units, recording window and missing-data handling.
3. Assemble a stable weighing platform with a load cell and HX711; calibrate with known reference weights.
4. Integrate an ESP32 and test sensor readings, timestamps and meal labels.
5. Implement a secure data ingestion service and central data store if multiple users/devices need access.
6. Extend the data model with meals served, food/menu category, quantity prepared/served/remaining and intervention notes where staff can provide them.
7. Conduct a small approved baseline pilot, retain raw records and evaluate repeatability/completeness.
8. Discuss results with relevant mess staff and students using voluntary, non-identifying feedback.
9. Test one staff-approved change, then compare with a baseline using the same method.
10. Quantify environmental or financial impacts only if the team has defensible local inputs and a documented conversion method.

## Limitations to retain in final reporting

- Browser LocalStorage is local to one browser/device and is not a shared production database.
- Sample data are not local field measurements.
- Sensor calibration, repeatability and telemetry are not tested.
- Weight alone does not explain causes; attendance, menu, food prepared and serving practices provide important context.
- No reduction result can be claimed before a measured baseline and comparable follow-up period exist.
