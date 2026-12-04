> **Category:** Documentation

# Requirements specification

## Information box
| | |
|---|---|
| **Project** | Room temperature and humidity monitor |
| **Owner** | Abdelkader |
| **Status** | In progress |
| **Last updated** | 04/12/2026 |

## Contents
- [Context](#context)
- [Functional requirements](#functional-requirements)
- [Technical requirements](#technical-requirements)
- [Constraints](#constraints)

## Context
Monitoring the temperature and humidity of a room helps keep a comfortable and safe environment. The project builds a low-cost IoT system that measures these values and shows them in real time on a web page.

## Functional requirements
| ID | Requirement |
|---|---|
| F1 | The system measures temperature and humidity every 2 seconds |
| F2 | The system sends the measurements over Wi-Fi |
| F3 | A web page displays the latest values in real time |
| F4 | A visual alert appears if the temperature exceeds a threshold |

## Technical requirements
| ID | Requirement |
|---|---|
| T1 | Microcontroller: ESP32 |
| T2 | Sensor: DHT11 |
| T3 | Protocol: MQTT over Wi-Fi |
| T4 | Interface: HTML/JavaScript page |

## Constraints
- Low cost (a few euros of hardware)
- Powered by USB (5 V)
- DHT11 accuracy: ±2 °C and ±5 % humidity

## Related pages
- [[Home]]
- [[Module-1-Capteur-et-acquisition]]
- [[Scenarios-de-test]]