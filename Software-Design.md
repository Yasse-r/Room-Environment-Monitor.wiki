
# Software Design

## 1. ESP32 Firmware

The firmware is responsible for:
- Initializing the DHT11 sensor.
- Connecting to the Wi-Fi network.
- Reading temperature and humidity.
- Sending measurements to the server.

## 2. Communication

The ESP32 will communicate with the server using HTTP or MQTT.

## 3. Web Dashboard

The dashboard will display:
- Current temperature.
- Current relative humidity.
- Measurement history.
- Graphs showing changes over time.

## 4. Possible Technologies

| Component | Technology |
|---|---|
| Microcontroller | ESP32 |
| Sensor | DHT11 |
| Firmware | Arduino IDE / C++ |
| Communication | HTTP or MQTT |
| Frontend | HTML, CSS, JavaScript |
| Charts | Chart.js |
