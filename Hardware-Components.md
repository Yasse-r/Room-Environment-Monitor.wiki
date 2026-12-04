
# Hardware Components

## 1. ESP32

The ESP32 is the main microcontroller. It reads sensor data and provides Wi-Fi connectivity.

## 2. DHT11 Sensor
The DHT11 is a low-cost digital sensor that measures both ambient temperature and relative humidity, commonly used with microcontrollers like Arduino or in our case the ESP32.
The DHT11 Outputs are:
- Temperature (°C)
- Relative humidity (%)
Other infos : 
- resolution (1 °C / 1 %). 
- supply voltage (3.3-5.5 V).
- it uses a proprietary single-wire protocol (not I2C).
## 3. Connections

| DHT11 Pin | ESP32 Connection |
|---|---|
| VCC | 3.3V |
| DATA | GPIO 4 |
| GND | GND |

Note: Check the pinout of your particular DHT11 module before wiring.

## 4. Required Components

- ESP32 development board | Arduino in the test phase only.
- DHT11 temperature and humidity sensor
- Breadboard
- Jumper wires
- USB cable
- Wi-Fi access point
