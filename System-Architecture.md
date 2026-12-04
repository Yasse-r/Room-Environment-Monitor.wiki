
# System Architecture

## 1. Overview

The system follows an IoT architecture composed of a sensing layer, processing layer, communication layer and application layer.

## 2. Architecture Components

| Layer | Component | Responsibility |
|---|---|---|
| Sensing | DHT11 | Measures temperature and humidity |
| Processing | ESP32 | Reads and processes sensor data |
| Communication | Wi-Fi | Transmits measurements |
| Application | Web Dashboard | Displays measurements |

## 3. Data Flow

1. The DHT11 measures temperature and humidity.
2. The ESP32 reads the sensor values.
3. The ESP32 connects to the Wi-Fi network.
4. Measurements are transmitted to the web server.
5. The dashboard displays the received values.

## 4. Communication Protocol

The system can use HTTP requests or MQTT to transfer measurements between the ESP32 and the server.

The final protocol will be selected during implementation.

## 5. Architecture Diagram

To DO : Add a diagram illustrating the communication between the sensor, ESP32, Wi-Fi network, server and dashboard.
