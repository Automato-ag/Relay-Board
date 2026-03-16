# Safety Guide

> ⚠️ **READ THIS BEFORE CONNECTING ANY WIRING.**
> The Automato Relay Board operates at mains voltage (120VAC or 240VAC). Contact with live conductors can cause serious injury or death. Always disconnect mains power before making any wiring changes.

---

## General Rules

- **Never touch the board while mains power is connected**, even if relays are off
- **Always disconnect mains before wiring** load connectors, the IEC inlet, or any relay terminals
- **One hand rule** — when working near live equipment, keep one hand behind your back to prevent a conduction path across your chest
- **Never point at live circuits** — describe locations verbally instead
- This board is intended for **experienced users** with knowledge of mains wiring. If you are not comfortable working with mains voltages, do not use this board

---

## Isolation

The relay board uses two levels of isolation:

1. **HLK-PM03 AC-DC converter** — the 3.3V control side is electrically isolated from mains. The control interface (USB-C, shift register, host board) has no direct electrical connection to mains voltage
2. **Omron G5LE-14 relays** — rated for 2500VAC isolation between coil and contacts. The relay coil (3.3V side) is isolated from the switched load (mains side)

Despite this isolation, lethal voltages are present on the load connectors (J1, J3, J5, J8, J6) and IEC inlet (J2) whenever mains is connected.

---

## Wiring Requirements

| Wire | Minimum Rating | Notes |
|---|---|---|
| Load connectors (J1, J3, J5, J8) | 14 AWG, 300V minimum | Relay contacts rated 10A/250VAC |
| IEC inlet (J2) | 14 AWG, 300V minimum | Use appropriate mains cable for your region |
| Earth / ground | Required | Connect earth pin on IEC inlet |

- Use only **approved mains-rated wire** with appropriate voltage and temperature ratings for your jurisdiction
- Do not exceed **10A** on any relay contact
- Terminal screws accept up to **14 AWG** wire — do not exceed this
- Relay contacts are rated for **resistive loads**. Inductive loads (motors, compressors) derate the contact rating — consult the Omron G5LE-14 datasheet for derating curves

---

## Fusing

The IEC C14 inlet (J2) includes an integrated fuse holder. Ensure the correct fuse is installed for your load:

- Use a slow-blow (time-delay) fuse rated for the total load current
- Do not install a fuse rated higher than 10A (relay contact limit)
- Replace blown fuses only with fuses of the same rating and type

---

## Enclosure

This board must be installed in a **suitable enclosure** that:

- Prevents accidental contact with mains-voltage conductors
- Provides strain relief on all mains cables
- Is rated for the installation environment (indoor, outdoor, humidity, etc.)
- Has appropriate ventilation for the HLK-PM03 converter

Do not operate the board open on a bench with mains connected unless you are qualified to do so and are taking appropriate precautions.

---

## Regulatory Note

This board is a prototyping and component-level device. It does not carry UL, CE, or other safety certifications. It is the user's responsibility to ensure any installation complies with local electrical codes and regulations.
