# Relay Board — Automato Ag

Hardware documentation for the **Automato Relay Board**, a mains-powered 4-channel relay expansion board for the Automato ecosystem. The board contains no microcontroller — it is controlled entirely via a 74HC595 shift register over a USB-C control interface, driven by a host board such as the Automato Sensor Board.

---

## Hardware

| Component | Details |
|---|---|
| Relays | 4× Omron G5LE-14 DC3 — SPDT, 3V coil, 10A/250VAC |
| Shift Register | 74HC595 — SPI-like interface, daisy-chainable |
| AC Power Supply | HiLink HLK-PM03 — mains to 3.3V, powers board internally |
| AC Input | IEC C14 inlet with fuse (J2) |
| Control Interface | USB-C (J4 input, J7 daisy-chain output) |
| Logic Level | 3.3V |

See [`hardware/Relay_Board_Reference.md`](hardware/Relay_Board_Reference.md) for full connector pinout, relay wiring, and interface signal reference.

---

## How It Works

The Relay Board takes mains AC in through the IEC C14 inlet. The onboard HLK-PM03 converter generates 3.3V to power the shift register and relay coils. A host board (e.g. the Automato Sensor Board) connects via USB-C and drives the 74HC595 shift register using SDI, CLK, and LATCH signals, which controls which relays are energized.

Each relay has a dedicated 3-pin load connector (COM, NO, NC) and a green LED status indicator. A varistor (V1) provides mains transient suppression at the AC input.

```
Mains AC ──► IEC C14 (J2) ──► HLK-PM03 ──► 3.3V rail
                                              │
                                         74HC595 ──► K1, K2, K3, K4 (relays)
                                              │
USB-C (J4) ──► SDI / CLK / LATCH / 3V3 ──────┘
               │
               └──► USB-C (J7) ──► next board (daisy-chain)
```

---

## Connectors

| Ref | Type | Function |
|---|---|---|
| J2 | IEC C14 with fuse | Mains AC input (L, N, E) |
| J4 | USB-C | Control input from host (Sensor Board) |
| J7 | USB-C | Daisy-chain output to next relay board |
| J1 | TE 3-213598-4 (3-pin) | Relay 1 load — COM / NO / NC |
| J3 | TE 3-213598-4 (3-pin) | Relay 2 load — COM / NO / NC |
| J5 | TE 3-213598-4 (3-pin) | Relay 3 load — COM / NO / NC |
| J8 | TE 3-213598-4 (3-pin) | Relay 4 load — COM / NO / NC |
| J6 | TE 3-213598-4 (3-pin) | AC pass-through (L, N, E) |

---

## Connecting to the Sensor Board

The Relay Board has no microcontroller. It requires a host board to drive the 74HC595 shift register. The Automato Sensor Board is the intended host.

### Interface Cable

Use the **USB-C breakout board** (Amazon B0CB2VFJ54 or equivalent) to access the control signals on each end. Wire the following signals between the Sensor Board's J4 screw terminal and the Relay Board's J4 USB-C input:

| Signal | Sensor Board J4 Pin | Relay Board USB-C Pin |
|---|---|---|
| SDI (data) | Pin 12 (GPIO27) | D+ |
| CLK (clock) | Pin 10 (GPIO33) | D- |
| LATCH | Pin 11 (GPIO32) | CC1 |
| SDO (daisy-chain out) | — | CC2 |
| 3V3 | Pin 15 | VBUS |
| GND | Pin 5 | GND |

> See [`docs/SensorBoard_Wiring.md`](docs/SensorBoard_Wiring.md) for detailed wiring instructions including the USB-C breakout board.

---

## Relay Bit Assignments

The 74HC595 shift register output bits map to relays as follows:

| Bit | Relay | Sensor Board Function |
|---|---|---|
| 7 (0b10000000) | K1 | HEAT |
| 6 (0b01000000) | K2 | — (available) |
| 5 (0b00100000) | K3 | HUMID |
| 4 (0b00010000) | K4 | — (available) |
| 3 (0b00001000) | — | LIGHT (if second 595 daisy-chained) |

> Bit assignments match the Sensor Board firmware defaults. See `config.h` in the [Sensor-Board](https://github.com/Automato-ag/Sensor-Board) repository.

---

## Safety

> ⚠️ **This board operates at mains voltage (120VAC / 240VAC). Lethal voltages are present when AC power is connected. All wiring must be performed with power disconnected.**

- Relay contacts rated 10A at 250VAC
- Board designed with 5.6mm trace width on high-voltage traces (2 oz copper, 15A rated)
- Creepage distance 2.5mm minimum (rated for 250VAC)
- Varistor V1 provides transient suppression on AC input
- IEC C14 inlet includes integrated fuse holder
- 2500VAC isolation between relay coil and contacts (Omron G5LE-14 spec)

See [`docs/Safety.md`](docs/Safety.md) for full safety guidance.

---

## Repository Structure

```
Relay-Board/
├── README.md
├── CHANGELOG.md
├── .gitignore
├── LICENSE
├── hardware/
│   └── Relay_Board_Reference.md
└── docs/
    ├── Safety.md
    └── SensorBoard_Wiring.md
```

---

## Original Design

The Automato Relay Board hardware was originally designed by [Interstitial Technology](https://github.com/InterstitialTech/automato-relay). This repository contains documentation and integration guidance for use with the Automato Sensor Board.

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Automato Ag — [automato.ag](https://automato.ag)*
