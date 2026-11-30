# EggQI Communication Protocol

EggQI uses 115200-baud UART between the Arduino Uno and ESP32-CAM and Classic Bluetooth Serial between the ESP32-CAM and Android app.

## Bluetooth Commands Sent by the Android App

The Android app sends these text commands:

| Command | Action |
|---|---|
| `GET` | Capture and return current tray results |
| `MODE:QLT` | Select quality mode |
| `MODE:AGE` | Select age mode |
| `SAVE` | Save the current tray to the SD card |
| `LOGS` | Stream saved log files |
| `CONF:<values>` | Apply threshold and camera settings |
| `B` | Bluetooth connection check |

The ESP32-CAM also accepts `CONF:GET`, `RAW`, and `DEL`, but the current Android app has no menu or send action for those commands.

## ESP32-CAM Responses

| Prefix | Meaning |
|---|---|
| `CMD:QLTMODE` | ESP32-CAM reports quality mode |
| `CMD:AGEMODE` | ESP32-CAM reports age mode |
| `QLT:<30 digits>` | Quality results for 30 tray positions |
| `AGE:<30 digits>` | Age results for 30 tray positions |
| `CONF:<13 values>` | Threshold and camera configuration |
| `RAW:<30 values>` | Comma-separated raw intensity values |
| `LOG:<file>:<contents>` | A log file streamed to the Android app |

Tray values are ordered from the first six positions in row A through row E.

Configuration order is: bad threshold, poor threshold, camera quality, exposure, brightness, contrast, gain, 1-3 days, 4-6 days, 7-9 days, 10-12 days, 13-15 days, and 16-18 days.

The ESP32-CAM firmware currently contains an implementation defect: when applying `CONF:<13 values>`, it assigns `day7to9` from `values[0]` instead of `values[9]`. `handleSetSettings()` updates runtime variables but does not write the new values to `/config.txt`.

## Quality Values

| Result digit | Meaning |
|---|---|
| `0` | Bad |
| `1` | Poor |
| `2` | Good |

## Age Values

| Result digit | Meaning |
|---|---|
| `1` | 1-3 days |
| `2` | 4-6 days |
| `3` | 7-9 days |
| `4` | 10-12 days |
| `5` | 13-15 days |
| `6` | 16-18 days |

## Arduino Uno UART Commands

The ESP32-CAM sends short UART commands to the Arduino Uno:

| Command | Meaning |
|---|---|
| `G` | Read egg tray values |
| `A` | Change to age mode |
| `Q` | Change to quality mode |
| `S` | Save a log |
| `L` | Send logs |

After `G`, the Arduino waits for and parses a 30-character tray result from the ESP32-CAM, preceded by no special prefix and terminated by newline. `A` and `Q` change the Uno's local mode. `S` sends an RTC timestamp to the ESP32-CAM and expects `1` or `0` as a save acknowledgment. `L` waits for a `1` or `0` log-transfer completion acknowledgment.
