> **Category:** Technical modules

# Module 2: IoT communication

## Information box
| | |
|---|---|
| **Owner** | Abdelkader |
| **Status** | In progress |
| **Components** | ESP32 (Wi-Fi), MQTT protocol, public broker (e.g. test.mosquitto.org) |
| **Last updated** | 04/12/2026 |

## Contents
- [Description](#description)
- [How it works](#how-it-works)
- [Hardware and software](#hardware-and-software)
- [Code](#code)
- [Tests](#tests)
- [Related pages](#related-pages)

## Description
This module sends the temperature and humidity measured by the ESP32 to the web interface over Wi-Fi.

## How it works
1. The ESP32 connects to the Wi-Fi network.
2. It connects to the MQTT broker.
3. It publishes the readings on the topics `room/temperature` and `room/humidity`.
4. The web interface subscribes to these topics and receives the values.

## Hardware and software
- ESP32 with built-in Wi-Fi
- PubSubClient library (Arduino IDE)
- Public or local MQTT broker

## Code
Add the link to the file in your GitHub repository here.

## Tests
See [[Scenarios-de-test]].

## Related pages
- [[Home]]
- [[Module-1-Capteur-et-acquisition]]
- [[Module-3-Interface-utilisateur]]