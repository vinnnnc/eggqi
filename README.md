# EggQI

EggQI is an Arduino and Android-based egg quality inspection system. It captures an image with an ESP32-CAM, analyzes a 5 x 6 egg tray, and presents either quality or estimated age results on a local display and in the Android application.

## Features

- Supports 30 positions in a 5 x 6 egg tray
- Quality mode: bad, poor, and good
- Age mode: 1-3, 4-6, 7-9, 10-12, 13-15, and 16-18 day categories
- ESP32-CAM image capture with adjustable camera and threshold settings
- Classic Bluetooth Serial communication with an Android app
- Arduino Uno user interface with joystick, I2C LCD, RGB LED, and LED matrix
- DS1302 real-time clock timestamp support
- Inspection logs stored on the ESP32-CAM micro SD card

## System Architecture

```text
Android app
    |
    | Bluetooth Classic (SPP)
    v
ESP32-CAM + OV2640 + micro SD card
    |
    | UART at 115200 baud
    v
Arduino Uno + LCD + joystick + LED matrix + DS1302
```

The Android app sends commands and receives inspection results, raw calibration values, configuration, and log data over Bluetooth. The ESP32-CAM performs the image analysis and forwards tray results to the Arduino Uno over UART.

## Repository Layout

```text
eggqi/
|-- android/                  Android Studio / Gradle project
|-- firmware/
|   |-- arduino-uno/          Arduino Uno sketch and includes
|   `-- esp32-cam/            ESP32-CAM sketch and camera configuration
|-- docs/
|   |-- hardware.md           Hardware and pin summary
|   `-- protocol.md           Bluetooth and UART command protocol
|-- README.md
`-- .gitignore
```

## Hardware

The implementation uses:

- Arduino Uno
- ESP32-CAM with OV2640 camera
- Micro SD card
- 16 x 2 I2C LCD (`0x27`)
- 8 x 8 LED matrix driven through `LedControl` (verify whether the installed controller module is MAX7219)
- Analog joystick with push-button switch
- RGB LED
- DS1302 real-time clock (timestamp support is present, but the Arduino firmware does not call `initTime()` during setup)

Before assembling or connecting power, use [docs/hardware.md](docs/hardware.md) and verify every connection against the board and modules you have.

## Getting Started

### 1. Prepare the ESP32-CAM

1. Open `firmware/esp32-cam/ESP32-CAM-BT.ino` in Arduino IDE.
2. Install ESP32 board support for the ESP32 Arduino Core.
3. Select the **AI Thinker ESP32-CAM** board when available.
4. Enable PSRAM in board tools where supported.
5. Insert a formatted micro SD card.
6. Compile and upload the sketch.

The sketch uses built-in ESP32 camera, Bluetooth Serial, and SD-MMC support.

### 2. Prepare the Arduino Uno

1. Open `firmware/arduino-uno/ARDUINO-UNO.ino` in Arduino IDE.
2. Install these libraries:
   - `LiquidCrystal_I2C`
   - `LedControl`
   - `Ds1302`
3. Confirm the UNO, LCD, matrix, joystick, RTC, RGB LED, and serial pins in [docs/hardware.md](docs/hardware.md).
4. Compile and upload the sketch.

### 3. Build the Android app

Requirements:

- Android Studio with Android SDK 33
- JDK 17 for Gradle 8.0 and Android Gradle Plugin 8.1.0
- Android device running Android 8.0 (API 26) or newer

Open the `android/` directory in Android Studio and let Gradle synchronize. Then build and install the app:

```powershell
cd android
.\gradlew.bat assembleDebug
```

The debug APK is generated in `android/app/build/outputs/apk/debug/`.

For a first-time build, the ESP32-CAM must be discoverable as a Classic Bluetooth device named `EggQI`.

### 4. Pair and run

1. Pair the Android device with the ESP32-CAM from Android Bluetooth settings.
2. Grant the Bluetooth permissions requested by the app.
3. Start the EggQI app and allow it to connect.
4. Select quality or age mode.
5. Start an inspection and save or synchronize logs when needed.

The Android source currently contains a hardcoded ESP32-CAM Bluetooth address. Update `ESP32_CAM_ADDRESS` in `android/app/src/main/java/com/example/eggqi/MainActivity.java` if your ESP32-CAM address differs.

## Communication

- Firmware UART speed: `115200` baud
- Bluetooth device name: `EggQI`
- Bluetooth transport: Classic Bluetooth Serial using SPP UUID `00001101-0000-1000-8000-00805F9B34FB`

Supported commands and responses are documented in [docs/protocol.md](docs/protocol.md).

## Calibration and Logs

The ESP32-CAM firmware contains default thresholds for quality and age classification as well as camera exposure, gain, brightness, contrast, and quality settings. The Android settings interface can send 13 values to update the ESP32-CAM at runtime. The firmware configuration parser currently has an incorrect mapping for the 7-9 day threshold: `day7to9` is assigned from `values[0]` instead of `values[9]` in `handleSetSettings()`. That function does not write the updated values back to `/config.txt`, so only an implementation change or manual SD-card edit would make the settings persistent.

Inspect before calibrating:

- Lighting conditions
- Egg tray position
- Camera orientation
- Threshold values
- SD card capacity

## Safety and Project Notes

- Do not power multiple boards from conflicting 5 V or 3.3 V rails.
- The ESP32-CAM and OV2640 require stable power; voltage drops can cause reset or capture failures.
- The Android app includes local authentication behavior and should not be treated as a production security implementation.
- The ESP32-CAM's SD logging and log synchronization paths require an SD card and have not been validated as a data-complete or production backup mechanism.
- The repository does not include a circuit schematic, calibration dataset, or measured hardware test results.
- This repository does not include calibrated physical-test data or a formally validated egg classification model.

## Usage and Copyright

Copyright (c) 2026. All rights reserved.

EggQI was developed as a commissioned project. This repository is published for portfolio and demonstration purposes only. Source code, images, documentation, and other materials may not be copied, reused, modified, distributed, or deployed commercially without written permission from the copyright owner.

## Contact

For permission or project inquiries, contact the repository owner.
