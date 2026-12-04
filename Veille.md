# Technology watch (Veille)

## Contents
- [Topics watched](#topics-watched)
- [Sources](#sources)
- [Conclusion](#conclusion)

## Topics watched
| Topic | What we found | Decision for our project |
|---|---|---|
| MQTT vs HTTP | MQTT is a lightweight publish/subscribe protocol designed for constrained devices and networks. HTTP carries many headers and rules, so it is heavier | We use MQTT |
| DHT11 vs DHT22 | The DHT11 has an accuracy of ±2 °C and ±5 % RH and is cheaper. The DHT22 is more accurate (±0.5 °C) and has a wider range, but costs more | We keep the DHT11 (low cost) |
| MQTT library for the ESP32 | PubSubClient is a simple MQTT client for Arduino-type boards, including the ESP32. It publishes at QoS 0 and uses MQTT 3.1.1 by default | We use PubSubClient |
| Public vs local MQTT broker | A public test broker such as test.mosquitto.org is free and easy to use, but its default connection on port 1883 is unencrypted and unauthenticated | Public broker for tests only, local broker for real use |

## Sources
1. [MQTT Essentials Part 1 – Introducing MQTT (HiveMQ)](https://www.hivemq.com/blog/mqtt-essentials-part-1-introducing-mqtt/) – explains the publish/subscribe model, clients and broker.
2. [MQTT for IoT (IBM Developer)](https://developer.ibm.com/articles/iot-mqtt-why-good-for-iot/) – compares MQTT with HTTP and presents the public test broker test.mosquitto.org.
3. [Comparison Guide: Temperature and Humidity Sensors (Random Nerd Tutorials)](https://randomnerdtutorials.com/comparison-guide-temperature-humidity-sensors/) – accuracy and range of the DHT11 and the DHT22.
4. [PubSubClient – Arduino Client for MQTT (GitHub)](https://github.com/knolleary/pubsubclient/) – features and limits of the MQTT library.

## Conclusion
After this watch, we confirm MQTT as our protocol because it is lightweight and designed for small devices such as the ESP32. We keep the DHT11 because the project must stay low cost, and we accept its accuracy limit of ±2 °C and ±5 % RH. We use a public broker only for tests because it is not encrypted or authenticated, and we would use a local broker for a real installation.

## Related pages
- [Home](Home)
- [Software Design](Software-Design)