
# Test Plan – IoT Device (Manual)

## Objectives
- Verify telemetry schema, units, and value ranges.
- Validate connect/reconnect behavior.
- Confirm alarms/notifications for threshold breaches.

## Test Types
- Functional, Connectivity, Negative, Long‑run soak (manual observations), Interoperability.

## Data Capture (manual)
- Use MQTT client / cloud console to view messages.
- Capture timestamps and payloads in `reports/observations.csv`.

## KPIs (manual)
- Telemetry schema compliance ≥ 99.5%
- Reconnect in < 10 s after AP reboot
- Alarm latency < 5 s (lab baseline)
