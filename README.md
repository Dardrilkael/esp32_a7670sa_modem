# ESP32 A7670SA IoT Project

This project demonstrates how to use the **A7670SA GSM/IoT module** with an **ESP32** via UART and AT commands. It includes functionality for **MQTT**, **HTTP**, and **NTP** communication, as well as SD card file handling.

---

## Features

- Wrapper class (`ModemAT`) for sending AT commands and reading responses from the A7670SA module.
- MQTT client support for publishing and subscribing to topics.
- HTTP client support for GET and POST requests, including multipart POST from SD card.
- NTP time synchronization (`NTP` class) with configurable server.
- SD card integration for reading and uploading files.
- Modular design: `ModemAT`, `MQTT`, `HttpClient`, and `NTP` classes can be reused in other projects.
- Handles URC (unsolicited result codes) from the modem efficiently.

---

## Wiring (ESP32)

| ESP32 Pin | Function       |
|-----------|----------------|
| 16        | RX (Modem TX)  |
| 17        | TX (Modem RX)  |
| 32        | SD CS           |
| 23        | SD MOSI         |
| 27        | SD MISO         |
| 25        | SD SCK          |
| 3.3V      | VCC (Modem/SD)  |
| GND       | GND             |

> Adjust pins if needed based on your hardware setup.

---

## Dependencies

- [Arduino IDE](https://www.arduino.cc/en/software)
- SD card module
- ESP32 board support
- A7670SA GSM/IoT module

---

## Setup

1. Clone the repository to your local machine:

```bash
git clone https://github.com/Dardrilkael/esp32_a7670sa_modem.git
