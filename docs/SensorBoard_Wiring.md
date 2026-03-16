# Connecting to the Automato Sensor Board

## Overview

The Relay Board has no microcontroller. It is controlled by the **Automato Sensor Board** via the 74HC595 shift register interface, which is already built into the Sensor Board firmware. Connection is made using a **USB-C breakout board** on each end of a wiring harness.

---

## What You Need

- Automato Sensor Board (running v15 firmware or later)
- Automato Relay Board
- 2× USB-C breakout boards — Amazon [B0CB2VFJ54](https://www.amazon.com/dp/B0CB2VFJ54) or equivalent
  - These break out the USB-C connector pins to 0.1" (2.54mm) pitch headers
  - Exposes: VBUS, GND, CC1, CC2, D+, D-
- 6× short wires or DuPont jumpers

---

## Signal Mapping

The Relay Board's USB-C control interface maps signals as follows:

| USB-C Pin | Signal | Sensor Board J4 Pin | GPIO |
|---|---|---|---|
| VBUS | 3V3 — logic power | Pin 15 or 16 | 3.3V rail |
| GND | Ground | Pin 5, 17, or 20 | GND |
| D+ | SDI — serial data in | Pin 12 | GPIO27 |
| D- | CLK — shift register clock | Pin 10 | GPIO33 |
| CC1 | LATCH — storage clock | Pin 11 | GPIO32 |
| CC2 | SDO — serial data out (daisy-chain) | — | — |

> SDO (CC2) is only needed if daisy-chaining a second Relay Board for 8-channel operation.

---

## Wiring Diagram

```
Sensor Board J4 Screw Terminal
  Pin 15 (3V3)  ──────────────────────► USB-C Breakout B  VBUS
  Pin 5  (GND)  ──────────────────────► USB-C Breakout B  GND
  Pin 12 (GPIO27 / SDI)  ─────────────► USB-C Breakout B  D+
  Pin 10 (GPIO33 / CLK)  ─────────────► USB-C Breakout B  D-
  Pin 11 (GPIO32 / LATCH) ────────────► USB-C Breakout B  CC1
                                                │
                                         USB-C cable or direct wire
                                                │
                                        Relay Board J4 (USB-C input)
```

### Step by Step

1. Solder header pins to both USB-C breakout boards if not pre-installed
2. Insert one breakout board into the Sensor Board's J4 screw terminal wires (or wire directly to the terminal block)
3. Insert the other breakout board into the Relay Board's J4 USB-C connector (plug the breakout's USB-C plug into J4)
4. Connect the 5 signal wires between the two breakout boards per the table above
5. Do **not** connect the USB-C cable's VBUS to anything on the Relay Board other than the breakout board — the Relay Board is powered from mains, not USB

---

## Power Notes

- The Relay Board is powered by mains via the HLK-PM03 converter — it does not draw power from the Sensor Board
- The 3V3 line from the Sensor Board provides logic power to the 74HC595 shift register input stage only
- Current draw on the 3V3 line from the Sensor Board is minimal (shift register logic only, ~5mA)
- Do not connect the Relay Board's VBUS to the Sensor Board's VBUS (J4 pin 14) — that is a 5V USB rail and will damage the Relay Board's 3.3V logic

---

## Daisy-Chaining a Second Relay Board

To control 8 relays, connect a second Relay Board in series:

```
Sensor Board ──► Relay Board 1 (J4) ... (J7) ──► Relay Board 2 (J4)
```

Wire J7 of the first Relay Board to J4 of the second using the same USB-C breakout approach. The 74HC595's QH' (SDO) output on the first board becomes the SDI input of the second board. The CLK and LATCH signals are shared across both boards.

Update the Sensor Board firmware to shift out 16 bits instead of 8 when daisy-chaining.

---

## Firmware Reference

The Sensor Board firmware uses the following pin constants for shift register control:

```cpp
const int dataPin  = 27;   // SDI  — J4 pin 12
const int latchPin = 32;   // LATCH — J4 pin 11
const int clockPin = 33;   // CLK  — J4 pin 10
```

These are defined in `SensorBoard_v16.ino`. The `mask` variable controls which relay bits are set HIGH. Current bit assignments:

```cpp
const uint8_t HEAT  = 0b10000000;   // K1
const uint8_t HUMID = 0b00100000;   // K3
const uint8_t LIGHT = 0b00001000;   // (expansion / K4 or second board)
```

K2 (bit 6) and K4 (bit 4) are available for future use.
