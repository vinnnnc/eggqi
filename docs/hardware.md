# EggQI Hardware

This document summarizes the hardware configuration found in the EggQI firmware. Validate dimensions, connectors, and wiring against the exact modules in use before assembly.

## Components

| Component | Firmware use |
|---|---|
| Arduino Uno | Joystick controls, I2C LCD, LED matrix, RGB LED, RTC, and UART bridge |
| AI Thinker ESP32-CAM / OV2640 | Grayscale image capture and egg analysis |
| Micro SD card | Inspection log storage |
| 8 x 8 LED matrix / `LedControl` | 30-position egg tray visualization; confirm the physical controller module |
| 16 x 2 I2C LCD | Status and menu display |
| Analog joystick | Tray navigation and menu selection |
| DS1302 RTC | Date and time string generation for save entries |
| RGB LED | System status indication |

## Arduino Uno Pins

| Interface | Uno pins |
|---|---|
| LED matrix DIN / CS / CLK | D12 / D7 / D6 |
| RGB LED R / G / B | D11 / D10 / D13 |
| Joystick switch | D3 |
| Joystick X / Y | A0 / A1 |
| ESP32-CAM SoftwareSerial RX / TX | D8 / D9 |
| DS1302 CE / IO / SCLK | D2 / D4 / D5 |
| I2C LCD SDA / SCL | A4 / A5 |

The LCD is configured for I2C address `0x27`.

## ESP32-CAM Pins

The camera module uses the AI Thinker OV2640 pin map in `firmware/esp32-cam/camera.h`.

The firmware UART uses:

| Signal | ESP32-CAM pin |
|---|---|
| RXD1 | GPIO 12 |
| TXD1 | GPIO 13 |

The Arduino Uno and ESP32-CAM communication lines must share ground. Connect Uno D8 (SoftwareSerial RX) to ESP32-CAM TX GPIO 13 and Uno D9 (SoftwareSerial TX) to ESP32-CAM RX GPIO 12. The configured baud rate is `115200` on UART1 and the SoftwareSerial link.

## Power Notes

- Use a stable power supply for the ESP32-CAM. USB/UART adapters may need to provide enough current for camera capture and Bluetooth use.
- Verify the ESP32-CAM module's 5 V and 3.3 V input limits and regulator ratings.
- Do not connect Arduino 5 V or ESP32 3.3 V logic lines directly where voltage levels are incompatible.
- Add an appropriate common ground and decoupling for the camera and display hardware.

## RTC Initialization Status

The Arduino firmware includes `initTime()` and `getTime()` in `firmware/arduino-uno/time.h`, and `Save()` calls `getTime()`. However, `initTime()` is not called from `setup()` or another startup function. Treat RTC initialization and timestamp reliability as hardware/setup items that require verification.

## Default Camera and Threshold Settings

These values are in `firmware/esp32-cam/camera.h`:

| Setting | Default |
|---|---|
| Bad / poor quality threshold | 40 / 80 |
| Camera exposure | 1200 |
| Camera gain | 10 |
| Camera quality | 10 |
| Camera brightness | -2 |
| Camera contrast | 2 |
| Flash LED | GPIO 4 |
| Status LED | GPIO 33 |

Age thresholds are 15, 30, 45, 60, 75, and 90. Use a controlled setup and measured samples before relying on the default classification values.
