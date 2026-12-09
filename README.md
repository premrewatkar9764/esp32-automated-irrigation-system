# ESP32 IoT-Enabled Automated Irrigation System

Closed-loop automated plant irrigation and remote telemetry firmware built on the **ESP32**, combining soil-moisture threshold control, **HC-SR04** ultrasonic tank-level sensing, **DHT11** environmental monitoring, and **ThingSpeak** cloud logging.

## System Architecture
`Sensors (Soil + HC-SR04 + DHT11) → ESP32 → Threshold Decision → Active-Low Relay → DC Water Pump + ThingSpeak Wi-Fi Upload`

- **Automated Irrigation:** Converts raw analog soil readings (`4095` = `0%`, `1200` = `100%`) into moisture percentage and triggers an active-low relay (`LOW` = Pump ON) whenever moisture drops below `40%`.
- **Tank & Environment Telemetry:** Measures water surface distance against a `30.0 cm` tank height using `HC-SR04` and logs temperature/humidity from `DHT11` to ThingSpeak over 2.4 GHz Wi-Fi.

## Hardware Pinout
| Component | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| Soil-Moisture Sensor (`AO`) | `GPIO 34` | ADC1 analog input (3.3V powered) |
| HC-SR04 (`TRIG` / `ECHO`) | `GPIO 5` / `GPIO 18` | Ultrasonic tank-level sensing |
| DHT11 (`DATA`) | `GPIO 4` | Temperature & humidity (3.3V powered) |
| Relay Module (`IN`) | `GPIO 23` | Active-low DC water pump control |

## Planned Improvements
- Hysteresis band around the `40%` moisture threshold to prevent relay chattering
- Dry-run pump cutoff interlock when tank water level falls below minimum reserve
- Capacitive corrosion-resistant soil sensor support
