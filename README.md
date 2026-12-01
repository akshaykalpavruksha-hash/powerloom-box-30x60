[README.md](https://github.com/user-attachments/files/35658676/README.md)
# Powerloom Automation Controller (`BOX 30 x 60`)

Microcontroller-based length measurement, patti/sensor counting, and solenoid/contactor switching controller for a **30 x 60 towel** workflow, accompanied by an interactive browser simulator.

## Hardware & Logic Summary
- **Length & Wheel Math:** Wheel radius `R = 4.5` in, `N = 322` ticks per revolution, inch conversion via `2.54` cm/inch, and meter tracking via `meter = distance / 102`.
- **I2C Peripherals:** `16x2` I2C LCD (`0x27`) displaying live `inch`, `meter`, `pcs`, and `patti`, plus an I2C keypad (`0x20`).
- **Piece & Output Control:**
  - Increments `pcs`, resets `counter` and `patti` to `0`, and pulses `CONTACTOR_PIN` (`LOW` for `500 ms` -> `HIGH`) when `inch >= 60`.
  - Runs `solenoidfn()` when `(inch >= 7 && inch <= 55)` or `(patti >= 10 && patti <= 13)`, toggling `SOLENOID_PIN` at `patti == 10` or `12` and resetting `patti` to `0` at `15`.
  - Supports keypad overrides (`4, 5, 7, 8, 9, 11, 12, 13, 14, 15`) and sensor/limit switch input on `UP_BUTTON_PIN` (`INPUT_PULLUP`).

## Pin Reference
- **Encoder A / B:** Pins `3` and `2` (interrupt-driven)
- **Up Button / Sensor:** Pin `5` (`INPUT_PULLUP`)
- **Solenoid Output:** Pin `9`
- **Contactor Output:** Pin `8`
- **I2C Bus:** LCD `0x27`, Keypad `0x20` (`Wire.begin()`)

## Browser Simulator
Open `index.html` locally or enable **GitHub Pages** (`Settings -> Pages -> Branch: main -> / (root)`) to test encoder steps, auto-rotation, sensor edges, keypad actions, LCD output, and telemetry logs interactively.
