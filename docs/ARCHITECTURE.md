# Architecture

Phobos is a single-page static application (`index.html`) written in HTML, CSS and vanilla JavaScript. The only runtime dependency is three.js r128, loaded from cdnjs. Fonts (Bricolage Grotesque, IBM Plex Mono) are loaded from Google Fonts.

## State

| Variable | Description |
| --- | --- |
| `board` | Selected board key: `esp32`, `uno` or `stm32` |
| `code` | Sketch text from the editor |
| `signals` | Parsed signals: `{ name, code, role, comp }` |
| `wired` | Map of signal name to the pin entered by the user |

## Parser: `parse(src)`

1. Remove `//` and `/* */` comments.
2. Build a name-to-pin table from `#define NAME pin` and typed constants (`int`, `uint8_t`, `byte`, `gpio_num_t`, `short`).
3. Match pin-consuming calls and assign a role:

| Pattern | Role |
| --- | --- |
| `pinMode(pin, OUTPUT*)` | `out` |
| `pinMode(pin, other)` | `in` |
| `digitalWrite(pin, ...)` | `out` |
| `digitalRead(pin)` | `in` |
| `digitalPinToInterrupt(pin)` | `in` |
| `analogRead(pin)` | `analog` |
| `analogWrite(pin, ...)`, `ledcAttachPin(pin, ...)`, `.attach(pin)` | `pwm` |
| `DHT name(pin, ...)`, `OneWire name(pin)` | `in` |
| `NewPing name(trig, echo, ...)` | `out` (trig), `in` (echo) |
| `Wire.begin(sda, scl)` | `i2c` |

4. Pins may be a literal (`5`, `GPIO5`, `D5`, `A0`, `PB5`) or a name resolved through the table.
5. A pin used in several ways keeps the highest-ranked role (`in` < `out` < `pwm` < `analog` < `i2c`).
6. Constants with component-like names that are never used in a call are still added as inputs.
7. A component label is inferred from the signal name (for example `trig`, `echo`, `dht`, `servo`, `led`, `btn`, `relay`, `buzz`, `ldr`, `pir`, `sda`, `motor`).

Pin names are normalised by `nm()`: upper-cased, `GPIO` prefix removed, and `D` prefix removed on the Uno.

## Board model

`BOARDS[board]` holds the display name and the pin lists for the left (`L`) and right (`R`) headers. `valid(board, pin)` checks that a pin is on the header.

`caps(board, pin)` returns a capability record:

| Field | Meaning |
| --- | --- |
| `out` / `inp` | Pin can be an output / input |
| `pwm` | Pin supports PWM |
| `adc` | ADC group (`ADC1`, `ADC2`, `ADC`) or false |
| `notes` | Warnings that apply when the pin is used |
| `bad` | Reason the pin must not be used as a signal pin |

## Rule engine: `diagnose()`

For each signal the engine compares the wired pin (`wired[name]`, default the code pin) with the code pin.

- If they differ, an error is raised with two fixes (move the wire, or change the code). The code change is offered only when the wired pin has no blocking capability error for the signal's role.
- The capability record of the wired pin is checked against the signal role (output, PWM, analog, ADC2 with Wi-Fi) and notes are emitted.
- If they match, the same checks run on the code pin; findings are shown as errors or as risk warnings.

Additional passes check duplicate pin assignment, `setup()` / `loop()`, `Serial.begin`, baud rate, includes (library installation, DHT header, `Servo.h` on ESP32, ESP32-only headers) and board package setup. Cards are sorted by severity (`err`, `warn`, `info`, `ok`).

### Pin state priority

Each pin receives one display state; the highest priority wins.

| State | Priority | Colour |
| --- | --- | --- |
| `err` | 3 | Red |
| `warn` / `risk` | 2 | Orange |
| `exp` (code expects signal here) | 1.5 | Yellow |
| `ok` | 1 | Green |
| `idle` | 0 | Bronze |

### Health score

```
score = max(0, 100 - 22 * errors - 8 * warnings)
```

## Rendering

`build()` creates the three.js scene once and rebuilds the board group when the board or scan changes: PCB, controller chip, USB connector, header pegs with labels and a grid. `paint(state)` recolours the pegs. `diagnoseWires()` draws a tube from each wired pin to a component node; a dashed yellow line connects the node to the pin the code expects when the two differ. Pointer events drive orbit (drag), zoom (wheel) and pin inspection (click, via raycasting).

## Extending

See [CONTRIBUTING.md](../CONTRIBUTING.md) for the location of each extension point.
