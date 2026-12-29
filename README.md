# VANTIX — Auto-Parking Robot Car

An Arduino Uno robot car that **finds a parking gap and parks itself**. It also avoids obstacles on its own, records a route and replays it, and drives manually from a custom Flutter app over Bluetooth. The firmware is modular C++.

## Features

- **Manual driving** over Bluetooth — 9 speed levels and 8 directions.
- **Autonomous obstacle avoidance** — reads all four directions and picks the clearest path in real time.
- **Automatic parallel parking** — a state machine drives forward until the right-side sensor finds a gap, continues until it finds the next car, turns, reverses until the back sensor is close to the car behind, then straightens up and stops.
- **Teach-and-repeat** — records a sequence of manual commands, then replays the exact route on demand.
- **Stable distance readings** — while parking, the right-side sensor takes six readings and uses the median, so one bad echo does not confuse the car.
- **Battery monitoring** — voltage read through a divider on `A0` and broadcast to the app.

## Architecture

Firmware is split into focused modules, each with its own `.h` / `.cpp`:

| Module | Responsibility |
|---|---|
| `Motor` | PWM speed + direction for both motors |
| `Sensor` | Four HC-SR04 ultrasonic sensors (front / back / left / right) |
| `Bluetooth` | Command parsing and telemetry |
| `Battery` | Voltage divider reading + periodic broadcast |
| `Modes` | State machine: **Manual / Autonomous / Parking / Teach-and-Repeat** |
| `TeachAndRepeat` | Records and replays command sequences |

A single `Modes` module owns all transitions, so the main loop stays clean and each mode's logic is isolated. The app is not included in this repository. The controller is a cross-platform **Flutter** app (speed control, directional input, mode switching, live battery display over Bluetooth).

## Hardware

- Arduino Uno
- 4× HC-SR04 ultrasonic sensors
- Dual DC motors + motor driver
- HC-05 Bluetooth module
- Resistor divider on `A0` for battery sensing

## Build

Open `Final_Code.ino` in the Arduino IDE (or arduino-cli), select the Arduino Uno board, and upload. Pin and threshold values live in `config.h`.

## Team

Ahmed Nagy · Saif Raafat · Omar Wael · Ahmed Morsy · Youssef Moussa · Moataz Hassan
