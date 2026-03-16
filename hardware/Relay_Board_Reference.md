# Automato Relay Board — Hardware Reference

## Overview

The Automato Relay Board is a 4-channel SPDT relay expansion board powered directly from mains AC. It contains no microcontroller. A host board (e.g. Automato Sensor Board) controls the relays via a 74HC595 shift register over a USB-C control interface.

---

## Key Components

| Ref | Part | Details |
|---|---|---|
| K1–K4 | Omron G5LE-14 DC3 | SPDT relay, 3V coil, 10A/250VAC contacts |
| U1 | Toshiba 74HC595D | 8-bit shift register, SPI-like, daisy-chainable |
| PS1 | HiLink HLK-PM03 | AC-DC converter, mains in → 3.3V/3W out |
| Q1–Q4 | Diodes Inc. DMG3418L | P-channel MOSFET, relay coil driver |
| V1 | Littelfuse TMOV14RP140E | Mains varistor, transient suppression |
| D1,D3,D5,D7 | 1N4007 | Flyback diodes, relay coil protection |
| D2,D4,D6,D8 | Green LED | Relay status indicators |
| R2,R4,R5,R7 | 100kΩ | Gate pull-down resistors (MOSFET) |

---

## Connectors

### J2 — IEC C14 Mains Input (with fuse)

| Pin | Signal |
|---|---|
| L | AC Line |
| N | AC Neutral |
| E | Earth / Ground |

---

### J4 — USB-C Control Input (from host board)

| USB-C Pin | Signal | Direction |
|---|---|---|
| VBUS | 3V3 | In — logic power from host |
| GND | GND | Common ground |
| D+ | SDI | In — shift register serial data |
| D- | CLK | In — shift register clock |
| CC1 | LATCH | In — shift register latch (storage clock) |
| CC2 | SDO | Out — daisy-chain serial data out |

---

### J7 — USB-C Daisy-Chain Output (to next relay board)

Same pinout as J4. Connects to J4 of a second Relay Board to extend to 8 channels.

---

### J1, J3, J5, J8 — Relay Load Connectors (TE 3-213598-4, 3-pin)

One per relay. All four connectors have identical pinout:

| Pin | Signal |
|---|---|
| 1 | COM — Common |
| 2 | NO — Normally Open (closed when relay energized) |
| 3 | NC — Normally Closed (open when relay energized) |

> ⚠️ Contacts rated 10A at 250VAC. Terminal screws rated for 14 AWG wire maximum.

---

### J6 — AC Pass-Through (TE 3-213598-4, 3-pin)

Provides a switched or unswitched AC outlet point for downstream wiring.

| Pin | Signal |
|---|---|
| 1 | ACN — AC Neutral |
| 2 | ACL — AC Line |
| 3 | ACE — Earth |

---

## Shift Register Interface

The 74HC595 (U1) is clocked by the host board. The output register drives Q1–Q4 MOSFETs, which in turn drive the relay coils.

| 74HC595 Pin | Signal | Source |
|---|---|---|
| SER (pin 14) | SDI | Host SDI |
| SRCLK (pin 11) | CLK | Host CLK |
| RCLK (pin 12) | LATCH | Host LATCH |
| QH' (pin 9) | SDO | To J7 daisy-chain |
| VCC (pin 16) | 3V3 | HLK-PM03 |
| GND (pin 8) | GND | — |

### Output Bit → Relay Mapping

| 74HC595 Output | Relay | Load Connector |
|---|---|---|
| Q0 (bit 7, MSB) | K1 | J1 |
| Q1 (bit 6) | K2 | J3 |
| Q2 (bit 5) | K3 | J5 |
| Q3 (bit 4) | K4 | J8 |
| Q4–Q7 | — | (unused / daisy-chain) |

---

## Power Architecture

```
Mains AC (J2)
  ├── L / N ──► HLK-PM03 ──► 3.3V ──► 74HC595, relay coils, LEDs
  ├── L / N ──► Relay contacts (switched load)
  └── E ──► Chassis ground (J6 pin 3)
```

The HLK-PM03 is an isolated AC-DC converter. The 3.3V output is electrically isolated from mains. The relay contacts switch mains directly — there is no electrical connection between the control side (3.3V) and the load side (mains) except through the relay coil isolation (rated 2500VAC).

---

## PCB Design Parameters

| Parameter | Value |
|---|---|
| High-voltage trace width | 5.6mm (223 mil) |
| Copper weight | 2 oz |
| Current rating | 15A |
| Creepage distance | 2.5mm minimum |
| Rated voltage | 250VAC |
| Board thickness | 1.6mm (94 mil) |

See `tracewidth-creepage-clearance.txt` in the original KiCad source for calculation references.
