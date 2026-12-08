# Phobos

![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Static site](https://img.shields.io/badge/type-static%20site-blue.svg)
![Boards](https://img.shields.io/badge/boards-ESP32%20%7C%20Arduino%20Uno%20%7C%20STM32%20Blue%20Pill-orange.svg)
![Dependencies](https://img.shields.io/badge/dependencies-three.js%20r128-lightgrey.svg)

Browser-based static analysis tool for Arduino, ESP32 and STM32 projects. It compares the pins declared in a sketch with the pins the user reports as wired, checks them against board-specific electrical and boot constraints, and lists the libraries and board packages the sketch requires. Results are shown in a report and on an interactive 3D board model.

The application is a single static `index.html` file. There is no build step, backend or account.

## Table of contents

- [Features](#features)
- [Supported boards](#supported-boards)
- [Usage](#usage)
- [Diagnostic rules](#diagnostic-rules)
- [Supported libraries](#supported-libraries)
- [How it works](#how-it-works)
- [Run locally](#run-locally)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Pin extraction.** Parses the sketch and collects every pin in use from `#define`, `const int` (and `uint8_t`, `byte`, `gpio_num_t`, `short`) declarations and from `pinMode`, `digitalWrite`, `digitalRead`, `analogRead`, `analogWrite`, `ledcAttachPin`, `digitalPinToInterrupt`, `.attach()`, `DHT` / `OneWire` constructors, `NewPing` constructors and `Wire.begin(sda, scl)`.
- **Wiring mismatch detection.** The user enters the pin each signal is physically connected to. Phobos reports every difference between the code pin and the wired pin and gives two fixes: move the wire, or change the code (only offered when the wired pin can perform the required function).
- **Board rule engine.** Per-board checks for input-only pins, flash pins, strapping pins, UART and USB pins, SWD/JTAG pins, PWM capability, ADC capability and the ESP32 ADC2 / Wi-Fi conflict.
- **Library and board package guidance.** Maps `#include` lines to the libraries to install, with Arduino IDE and PlatformIO steps, and gives board package setup for ESP32 and STM32.
- **Code sanity checks.** Missing `setup()` / `loop()`, `Serial.print` without `Serial.begin`, baud rate reminder, DHT sensor without `DHT.h`, `Servo.h` on ESP32, ESP32-only headers on other boards.
- **Health score.** A 0-100 score derived from the number of errors and warnings.
- **Live 3D board.** Rotatable, zoomable board model (three.js). Pins are colour-coded by state and wires are drawn from each pin to a labelled component node. Clicking a pin shows its capabilities.
- **Symptom guide.** Checklists for upload failures, sensor reading 0 or NaN, reboot loops, serial garbage, Wi-Fi connection failures and I2C devices not found.

## Supported boards

| Board | Pin map | Board-specific rules |
| --- | --- | --- |
| ESP32 DevKit (30-pin) | EN, GPIO 0-5, 12-19, 21-23, 25-27, 32-36, 39, GND | Input-only GPIO 34, 35, 36, 39. Flash GPIO 6-11 treated as unusable. Strapping pins GPIO 0, 2, 5, 12, 15. UART0 on GPIO 1 and 3. ADC1 on GPIO 32-39; ADC2 on GPIO 0, 2, 4, 12-15, 25-27 (unavailable while Wi-Fi is active). |
| Arduino Uno | D0-D13, A0-A5, GND, 5V, 3V3 | PWM on 3, 5, 6, 9, 10, 11. Analog input on A0-A5. Hardware serial on 0 and 1. Pin 13 shares the on-board LED. |
| STM32 Blue Pill (F103) | PA0-PA12, PA15, PB0-PB15, PC13-PC15 | ADC on PA0-PA7, PB0, PB1. PWM on PA0-PA3, PA6-PA10, PB0, PB1, PB6-PB9. PC13 on-board LED (active low). PA11 / PA12 USB. PA13 / PA14 SWD. PA15, PB3, PB4 JTAG. PC14 / PC15 crystal. |

## Usage

1. Select the board.
2. Paste the sketch into the editor, or use **Load example**.
3. Select **Scan and diagnose**. Every detected signal appears in the wiring table with the code pin pre-filled.
4. For each signal that is wired to a different pin, edit the **You wired** field. The report, score and 3D board update immediately.
5. Read the **Diagnosis and fixes** panel. Errors are listed first, then warnings, then informational items.
6. Use **Something not working?** for symptom-based checklists.

A web page cannot observe physical jumper wires, so the wired pins are entered manually.

### 3D board legend

| Colour | Meaning |
| --- | --- |
| Green | Wired correctly |
| Red | Wrong or unsafe pin |
| Yellow | Pin where the code expects the signal |
| Orange | Works, but risky (for example a strapping pin) |

Controls: drag to rotate, scroll to zoom, click a pin to see its capabilities.

## Diagnostic rules

**Pin and wiring**

- Wired pin differs from the code pin.
- Wired pin does not exist on the selected board.
- Power or reset pin used as a signal pin (GND, 5V, 3V3, EN).
- Output or PWM signal on an input-only pin.
- PWM signal on a pin without PWM.
- Analog read on a pin without ADC.
- ESP32 ADC2 pin used for analog read while Wi-Fi is active.
- Two different signals assigned to one pin (I2C signals excepted).
- Boot, flash, serial, USB, SWD, JTAG and crystal pin warnings per board.

**Code and toolchain**

- `setup()` or `loop()` missing.
- `Serial.print` used without `Serial.begin`.
- Serial Monitor baud rate reminder.
- DHT sensor in use without `#include <DHT.h>`.
- `Servo.h` on ESP32 (requires ESP32Servo).
- `WiFi.h` / `BluetoothSerial.h` on a board without Wi-Fi or Bluetooth.
- Board package setup (ESP32 Boards Manager URL, STM32 upload method).
- Power warning for servos, relays and motors on ESP32 (brown-out resets).
- I2C checklist (pull-ups, address scan).

**Health score**

```
score = max(0, 100 - 22 * errors - 8 * warnings)
```

The score ring is green above 75, yellow above 45 and red otherwise.

## Supported libraries

Headers mapped to the library names shown in the Arduino IDE Library Manager:

| Header | Library |
| --- | --- |
| `DHT.h` | DHT sensor library, Adafruit Unified Sensor |
| `Servo.h` | Built in on AVR and STM32; ESP32Servo on ESP32 |
| `Adafruit_SSD1306.h` | Adafruit SSD1306, Adafruit GFX Library |
| `Adafruit_GFX.h` | Adafruit GFX Library |
| `LiquidCrystal_I2C.h` | LiquidCrystal I2C (Frank de Brabander) |
| `OneWire.h` | OneWire |
| `DallasTemperature.h` | DallasTemperature |
| `PubSubClient.h` | PubSubClient |
| `Adafruit_BMP280.h` | Adafruit BMP280 Library |
| `Adafruit_MPU6050.h` | Adafruit MPU6050 |
| `MPU6050.h` | MPU6050 (Electronic Cats) |
| `NewPing.h` | NewPing |
| `ArduinoJson.h` | ArduinoJson |
| `IRremote.h` | IRremote |
| `MFRC522.h` | MFRC522 |
| `TinyGPS++.h` | TinyGPSPlus |
| `Keypad.h` | Keypad |
| `Adafruit_NeoPixel.h` | Adafruit NeoPixel |
| `BH1750.h` | BH1750 |

Headers treated as built in: `Wire.h`, `SPI.h`, `WiFi.h`, `HTTPClient.h`, `BluetoothSerial.h`, `EEPROM.h`, `Stepper.h`, `SoftwareSerial.h`.

## How it works

```
sketch text
   |
   v
parse()          strip comments, resolve #define / const names, extract pin usage and roles
   |
   v
signals[]        { name, code pin, role, inferred component }
   |
   +--> user-entered wired pins (wired{})
   |
   v
diagnose()       board capability rules + wiring comparison + code and toolchain checks
   |
   +--> report cards, health score, per-pin state
   |
   v
paint() / diagnoseWires()    three.js board model and wire rendering
```

Signal roles are `in`, `out`, `pwm`, `analog` and `i2c`. When a pin is used in several ways the most specific role wins (`i2c` > `analog` > `pwm` > `out` > `in`). The component type (LED, servo, DHT, HC-SR04 and others) is inferred from the signal name.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
npx serve .
```

Requirements: a browser with WebGL support and internet access for the three.js CDN and Google Fonts.

## Deployment

The project is a static site and needs no build settings.

**Vercel**

1. Push the repository to GitHub.
2. On vercel.com choose Add New, then Project, and import the repository.
3. Keep the default settings (no framework, no build command, no output directory).

`vercel.json` enables clean URLs and sets the `X-Content-Type-Options: nosniff` header.

**GitHub Pages**

1. Repository Settings, then Pages.
2. Source: Deploy from a branch. Branch: `main`, folder: `/ (root)`.

## Project structure

```
phobos/
├── index.html                 Application (markup, styles, parser, rule engine, 3D view)
├── vercel.json                Vercel configuration
├── docs/
│   └── ARCHITECTURE.md        Parser, rule engine and rendering details
├── .github/
│   └── ISSUE_TEMPLATE/        Bug report and feature request templates
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Limitations

- Analysis is regex-based. Pins defined through arrays, computed expressions, conditional compilation or macros other than simple `#define NAME <pin>` are not resolved.
- Physical wiring is user-reported; it cannot be detected from a web page.
- Three boards are supported. Pin maps cover the header pins of the 30-pin ESP32 DevKit, Arduino Uno and STM32 Blue Pill.
- Library mapping covers the headers listed above. Unknown headers are ignored.
- Rendering requires WebGL and loads three.js r128 from cdnjs.

## Roadmap

- Web Serial live log reader
- Photo-of-breadboard check
- Additional boards: ESP8266, Arduino Nano, STM32 Nucleo
- Component pinout database
- Fritzing-style wiring export
- Shareable report links

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE).

## Author

Adarsh S Vajrawad ([@dracsInfi19](https://github.com/dracsInfi19))
