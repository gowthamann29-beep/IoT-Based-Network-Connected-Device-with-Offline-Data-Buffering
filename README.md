# IoT-Based-Network-Connected-Device-with-Offline-Data-Buffering

1. Introduction

This project demonstrates an IoT-based network-connected device that collects sensor readings and transmits them using WiFi and MQTT.

2. Objective

To send sensor data over a network and handle unreliable internet connections using automatic reconnection and offline data buffering.

3. Technologies Used

- ESP32
- WiFi
- MQTT Protocol
- DHT11 Sensor
- Arduino IDE

4. Working Principle

1. The ESP32 collects temperature and humidity readings.
2. It connects to a WiFi network.
3. Sensor data is published to an MQTT broker.
4. If the network disconnects, readings are stored in a temporary buffer.
5. The device automatically attempts to reconnect.
6. Once connected, buffered readings are transmitted.

5. Features

- WiFi connectivity
- MQTT data publishing
- Automatic reconnection
- Offline data buffering
- Reliable data transmission

6. Expected Output

Sensor readings are successfully published to the MQTT broker. During network failure, readings are buffered and transmitted after reconnection.

7. Conclusion

This project demonstrates reliable IoT communication even when network connectivity is unstable.