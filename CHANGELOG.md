# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-12-08

### Added
- Sketch parser extracting pins, roles and inferred components.
- Wiring comparison between code pins and user-reported pins.
- Board rule engine for ESP32 DevKit (30-pin), Arduino Uno and STM32 Blue Pill (F103).
- Library and board package guidance for Arduino IDE and PlatformIO.
- Code sanity checks (setup/loop, Serial.begin, DHT header, Servo.h on ESP32, ESP32-only headers).
- Health score and report panel.
- Interactive 3D board with colour-coded pins and wire rendering (three.js r128).
- Symptom guide for upload failures, sensor read errors, reboot loops, serial garbage, Wi-Fi and I2C.
- Vercel configuration for static deployment.
