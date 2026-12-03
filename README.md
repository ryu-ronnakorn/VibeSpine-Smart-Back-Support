# VibeSpine – Smart Back Support

> A wearable posture-support concept that detects slouching with motion sensors and nudges the user with gentle vibration, with posture history in a Bluetooth mobile app.

![Status](https://img.shields.io/badge/status-concept-lightgrey)
![Domain](https://img.shields.io/badge/domain-IoT%20%2F%20wearable-purple)

> **Project status: Concept.** This repository documents the problem, the design and the planned prototype. No hardware has been built yet. <!-- TODO: update when a prototype exists -->

## 📌 Overview

Students and office workers sit for hours, and many slowly slouch without noticing. Posture reminders on phones are easy to ignore because they aren't tied to the body's actual position.

VibeSpine is a small device worn on the upper back (clip-on or in a strap). It:

1. measures the angle of the upper spine with an IMU,
2. compares it against the user's own calibrated "good posture" angle,
3. vibrates gently if the user stays slouched longer than a set time,
4. sends posture data over Bluetooth Low Energy to a phone app for daily statistics.

## 🎯 Objectives

- Detect forward slouch from upper-back tilt with a personal calibration
- Give feedback that is noticeable but not annoying (delay + gentle vibration)
- Run all day on a small rechargeable battery
- Show posture trends in a simple mobile app

## 🎨 Design Concept

Concept renders from the team **I_KARE** pitch deck (Startup Thailand League 2026, regional pitching). These are design visuals, not photos of a built prototype.

![VibeSpine product concept](assets/product-render.jpg)
*Product concept: lumbar support with companion app*

| | |
|---|---|
| ![Layer design](assets/layer-design.jpg) | ![Neck band](assets/neck-band.jpg) |
| *Planned layer stack: spandex shell, hook-and-eye closure, tension liner, TPU airbag, bamboo-carbon lining, 3D spacer mesh* | *Neck band variant: detect posture and alert with vibration* |

![App screens](assets/app-screens.jpg)
*Companion app screens (concept)*

## ⚙️ System Architecture

```mermaid
flowchart LR
    IMU["IMU<br/>(accel + gyro)"] -->|I²C| MCU["BLE MCU<br/>(e.g. ESP32-C3)"]
    BTN["Calibrate button"] --> MCU
    MCU -->|PWM via transistor| VIB["Vibration motor"]
    BAT["Li-Po + charger"] --> MCU
    MCU <-->|BLE| APP["Mobile app<br/>stats · settings"]
```

## 🔩 Planned Hardware

<!-- TODO: these are candidate parts; update with what you choose -->

| Component | Function |
|---|---|
| ESP32-C3 / nRF52 module | Low-power MCU with built-in BLE |
| MPU6050 / ICM-42688 / BMI270 | IMU: measures tilt angle |
| Coin vibration motor + NPN/MOSFET + flyback diode | Haptic feedback |
| 3.7 V Li-Po + TP4056 (or MCP73831) | Battery and USB charging |
| Push button | Calibrate "good posture" |

## 💻 Software (planned)

- **Firmware:** C/C++ (Arduino or ESP-IDF)
- **Sensor fusion:** complementary filter (accel + gyro) → pitch angle
- **Communication:** BLE GATT service (posture angle, slouch events, battery)
- **App:** companion app concept (screen mockups in the Design Concept section above)

## 🔄 Working Principle

1. User sits upright and presses **Calibrate**; the device stores that pitch angle as the baseline.
2. The IMU is sampled (e.g. 50 Hz) and filtered to get a stable pitch angle.
3. If `angle − baseline > threshold` (e.g. 15°) for longer than `T` seconds (e.g. 30 s), the motor vibrates briefly.
4. Slouch events and time-in-good-posture are sent to the app over BLE.
5. The MCU sleeps between samples to save battery.

## 🧪 Planned Validation

| Test | Method | Success criteria |
|---|---|---|
| Angle accuracy | Compare with phone inclinometer at 0°, 15°, 30° | Error < 3° |
| Slouch detection | 10 deliberate slouches + normal movement | ≥ 9/10 detected, few false alerts |
| Battery life | Continuous use from full charge | ≥ 8 h (one work/school day) |
| Comfort | Wear for 1 h | No discomfort reported |

## ⚠️ Limitations / Open Questions

- One sensor on the upper back cannot tell *every* type of bad posture (e.g. lower-back rounding)
- Walking/bending gives false tilt; needs motion-state filtering
- Not a medical device; it's a habit reminder, not a treatment

## 🔮 Roadmap

- [ ] Breadboard prototype: IMU + MCU + vibration motor
- [ ] Angle filter and threshold logic tested on desk
- [ ] BLE data to a simple phone app
- [ ] Wearable enclosure / strap
- [ ] Small user test

## 👨‍💻 My Contribution

Team project with Team **I_KARE** (Startup Thailand League 2026).

- Made the final decisions on the product features, design and technical approach for the team
- Researched and proposed solutions when the team got stuck on design or technical problems
- Pitched VibeSpine with the team at the regional round

## 📄 Project Status

`Concept`

## 📜 License

© 2026 Team I_KARE. All rights reserved.
