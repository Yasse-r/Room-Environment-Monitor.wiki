
# US-07 - Sensor Data Acquisition

| Information | Details |
|---|---|
| ID | US-07 |
| Title | Sensor data acquisition |
| Owner | Yasser |
| Module | Module 1 |
| Story Points | 3 |
| Status | To do |

## User Story

As a system administrator, I want the ESP32 to acquire temperature and humidity measurements from the DHT11 sensor so that environmental conditions can be monitored.

## Acceptance Criteria

- The ESP32 initializes the DHT11 sensor successfully.
- The system reads temperature in °C.
- The system reads relative humidity in %.
- Invalid sensor readings are detected and handled.
- Measurements are made periodically.

## Priority

High

## Related Tests

- [T7 - Sensor data acquisition](Scenarios-de-test#t7)

## Related Pages

- [Hardware Components](Hardware-Components)
- [Module 1 - Sensor and Acquisition](Module-1-Sensor-and-Acquisition)
- [Sprint Backlog](Sprint-Backlog)
