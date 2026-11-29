# ESP ↔ XAMPP Test Connection

A minimal ESP sketch to **test connectivity to a local XAMPP server** — it makes an HTTP request to a PHP endpoint running on a XAMPP (Apache/MySQL) host to confirm the device can reach the local backend before building a full data pipeline.

---

## What it does

- Connects to Wi-Fi and hits a PHP URL on a XAMPP server, reporting the response over serial.

## Tech stack

| | |
|---|---|
| MCU | ESP8266 / ESP32 |
| Server | XAMPP (Apache + PHP/MySQL) |

## Project structure

```
Esp_Xampp_Test_Connection.ino   Wi-Fi + HTTP request to local XAMPP endpoint
```

## Getting started

1. Run XAMPP and place a test PHP file in `htdocs`.
2. Set Wi-Fi credentials and the XAMPP host's **LAN IP** (not `localhost`) in the sketch.
3. Upload and check the serial monitor for the response.

## Notes

- Use the server's LAN IP — the ESP can't reach `localhost`/`127.0.0.1`.

---

© MwarandusLab. All rights reserved.
