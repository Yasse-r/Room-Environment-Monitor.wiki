> **Category:** Technical modules

****# # Module 1: Sensor and data acquisition****

## ## Information box
| | |
|---|---|
| **Owner** | Abdelkader |
| **Status** | Done |
| **Components** | ESP32 DevKit, DHT11 sensor, 10 kΩ resistor, jumper wires, breadboard |
| **Last updated** | 04/12/2026 |

## Contents
- [Description](#description)
- [How it works](#how-it-works)
- [Hardware and software](#hardware-and-software)
- [Wiring](#wiring)
- [Code](#code)
- [Tests](#tests)
- [Related pages](#related-pages)

## Description
This module measures the temperature and humidity of the room using a DHT11 sensor connected to an ESP32. It is the first step of the system: it produces the data that the other modules send and display.

## How it works
1. The DHT11 sends a digital signal on its DATA pin.
2. The ESP32 reads this signal with the DHT library.
3. Temperature (°C) and humidity (%) are extracted.
4. A reading is taken every 2 seconds, because the DHT11 is slow.
5. The values are printed on the serial monitor and passed to Module 2.

## Hardware and software
- ESP32 DevKit
- DHT11 sensor (range: 0–50 °C, 20–90 % humidity)
- 10 kΩ pull-up resistor between DATA and 3.3 V
- Arduino IDE
- Adafruit DHT sensor library

## Wiring
| DHT11 pin | ESP32 pin |
|---|---|
| VCC | 3.3 V |
| DATA | GPIO 4 |
| GND | GND |

## Code
```cpp
#include "DHT.h"

#define DHTPIN 4
#define DHTTYPE DHT11

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(1000);
  float h = dht.readHumidity();
  float t = dht.readTemperature();
   
  delay(1000);
  if (isnan(h) || isnan(t)) {
    Serial.println("Failed to read from DHT sensor!");
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.print(" C  Humidity: ");
  Serial.print(h);
  Serial.println(" %");
}
```
Full source file: https://github.com/Yasse-r/Room-Environment-Monitor/

## Tests
See [[Scenarios-de-test]].

## Related pages
- [[Home]]
- [[Module-2-Communication-IoT]]