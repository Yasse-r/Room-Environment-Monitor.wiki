> **Category:** Technical modules

# Module 3: User interface

## Information box
| | |
|---|---|
| **Owner** | Yasser |
| **Status** | To do |
| **Components** | HTML/JavaScript page, MQTT.js library, web browser |
| **Last updated** | 04/12/2026 |

## Contents
- [Description](#description)
- [How it works](#how-it-works)
- [Hardware and software](#hardware-and-software)
- [Code](#code)
- [Tests](#tests)
- [Related pages](#related-pages)

## Description
This module displays the room temperature and humidity in real time on a simple web page.

## How it works
1. The web page connects to the MQTT broker (WebSocket).
2. It subscribes to the temperature and humidity topics.
3. Each time a new message arrives, the displayed values are updated.
4. A visual alert appears if the temperature goes above a threshold.

## Hardware and software
- HTML, CSS, JavaScript
- MQTT.js
- Web browser

## Code
Add the link to the file in your GitHub repository here.

## Tests
See [[Scenarios-de-test]].

## Related pages
- [[Home]]
- [[Module-2-Communication-IoT]]