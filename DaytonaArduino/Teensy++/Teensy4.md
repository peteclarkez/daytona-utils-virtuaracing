# Teensy 4.1 Migration — Considered, Rejected

This document records a one-time assessment of porting the DaytonaUSB firmware
from the Teensy++ 2.0 (AT90USB1286, 8-bit AVR, 5 V I/O) to the Teensy 4.1
(NXP IMXRT1062, 32-bit ARM Cortex-M7, 3.3 V I/O). **The migration was not
adopted.** See [Why we stopped](#why-we-stopped) below.

The purpose of this note is to stop anyone revisiting the idea from redoing
the same research.

---

## Why we looked at this

The Teensy++ 2.0 is a legacy board. It is still available from PJRC, but:

- It's based on an AVR microcontroller from 2008.
- Teensy 4.1 is the current flagship from the same vendor and the obvious
  successor.
- If T++ 2.0 stock ever becomes difficult to source, we want a known fallback.

## Decision

**Stay on the Teensy++ 2.0** for the foreseeable future. The current firmware
builds cleanly (see [README.md](README.md)) and uses 1.6% of flash and 1.8%
of RAM — there is no functional pressure to upgrade.

## Why we stopped

The blocker is hardware, not firmware:

- **Teensy 4.1 is 3.3 V only and *not* 5 V tolerant on any GPIO or ADC pin.**
  Driving the cabinet's 5 V signals directly into it will damage the chip.
- The Daytona / Virtua Racing cabinet interface runs 5 V TTL throughout:
  24 buttons with 5 V pull-ups, 3 analog axes from 5 V pots, an 8-bit drive
  board command bus, and an 8-bit lamp output bus. That's ~38 cabinet-facing
  signals that would need level shifters.
- A new interface PCB would be required regardless of the firmware port —
  the T4.1 has a different pinout, a different pin pitch, and a different
  form factor.
- The cabinet user sees **no functional benefit** from a faster processor.
  The existing firmware is headroom-bound by the USB HID poll rate, not by
  the AVR's MIPS.

Taking all of that together: this is a hardware redesign project that happens
to include a firmware port, not a firmware project. We don't have a reason
to pay that cost today.

## When to revisit

Revisit this decision if:

- Teensy++ 2.0 boards become unobtainable from PJRC and the secondary market.
- A new cabinet interface PCB is being designed for unrelated reasons
  (broken board, new cabinet type, etc.) — at that point the level-shifter
  work is effectively free and the calculus flips.
- A new feature is requested that genuinely doesn't fit on the AT90USB1286
  (very unlikely given current 1.6% flash usage).

---

## Engineering outline (for a future porter)

If the blocker is ever resolved, here's the shape of the port. Everything
below assumes Teensyduino (Arduino framework for Teensy), which eliminates
most of the current AVR-specific code.

### PlatformIO configuration

Replace the current `atmelavr` config in [platformio.ini](platformio.ini) with:

```ini
[env:teensy41]
platform = teensy
board = teensy41
framework = arduino
```

Drop the AVR-specific compile flags (`-funsigned-char`, `-funsigned-bitfields`,
`-fpack-struct`, `-fshort-enums`). Remove the local
[boards/teensy2pp.json](boards/teensy2pp.json) — no longer needed.

### USB stack

Delete [usb_gamepad.c](usb_gamepad.c) and [usb_gamepad.h](usb_gamepad.h)
entirely. The ~220 lines of custom AT90USB1286 USB device code (descriptor
tables in `PROGMEM`, `USB_GEN_vect` / `USB_COM_vect` ISRs, SETUP/GET_DESCRIPTOR
handling) map to **nothing** on the IMXRT1062 — the USB peripheral is
completely different.

Replace with Teensyduino's USB HID support. Use a custom HID descriptor so
the device enumerates identically to today (4× 16-bit axes, 24 buttons,
11 bytes per report) — the host-side software will see no difference.

### GPIO

Every `DDRx`/`PORTx`/`PINx` access in [DaytonaUSB.c](DaytonaUSB.c) becomes
`pinMode` / `digitalRead` / `digitalWrite`. On T4.1 these are ~50 ns each,
which is irrelevant at the USB-HID poll rate the main loop runs at.

Note: today's code writes `PORTA = driveCommand` and `PORTB = lampData` as
single byte-wide operations. On T4.1, those 8-bit buses become 8 separate
`digitalWrite`s. That's fine.

### ADC

Delete [analog.c](analog.c) and [analog.h](analog.h). Replace with
Teensyduino's `analogRead()` plus `analogReadResolution(10)` at startup —
this preserves the existing 0–1023 range the HID descriptor expects, so no
host-side change.

### Pin remap

Every AVR pin name used in [DaytonaUSB.c](DaytonaUSB.c) (`C7–C0`, `D7/D5/D4`,
`E0/E6/E7`, `F0–F2`, `A7–A0`, `B7–B0`) is meaningless on T4.1. Put a single
`#define` block at the top of the file mapping every logical signal to a
T4.1 digital pin number, then reference those defines throughout.

### Small stuff

- `_delay_ms(1000)` → `delay(1000)`.
- `CPU_PRESCALE(0)`, `wdt_disable()`, `MCUSR` clearing — all delete; no
  equivalent needed on T4.1.
- `PROGMEM` arrays and `pgm_read_*` calls — plain `const` arrays and direct
  reads (ARM has a flat address space). Only relevant if any descriptor code
  is retained — if the USB stack is replaced with Teensyduino HID (as
  recommended), this disappears.
- `upload_protocol = teensy-cli` still works on T4.1 — same
  `teensy_loader_cli` tool, different bootloader protocol underneath.

---

## Alternative modern platforms (if not T4.1)

The combination this firmware needs — **5 V I/O + native USB HID + ~40 GPIO**
— is an unusually narrow niche. Most modern MCUs moved to 3.3 V, so there
are few drop-in upgrades.

| Board | MCU | USB HID | GPIO | 5 V? | Notes |
|---|---|---|---|---|---|
| **Teensy++ 2.0** *(current)* | AT90USB1286 | Native | 46 | Yes | Still in production at PJRC. Already works. |
| **Teensy 2.0** | ATmega32U4 | Native | 25 | Yes | Fewer pins — not enough for ~43-pin cabinet I/O. |
| **Arduino Mega 2560** | ATmega2560 | Via 16U2 (not HID) | 70 | Yes | Plenty of pins but no native HID — needs HoodLoader2 or a firmware hack on the 16U2 to act as a USB HID device. |
| **Arduino Micro / Leonardo / Pro Micro** | ATmega32U4 | Native | ~20 | Yes (5V variant) | Not enough pins. |
| **PIC18F4550 / 47J53** | PIC18 | Native | ~35 | Yes | Genuine fit, but different toolchain (XC8) — steep switch from avr-libc. |
| **STM32F103 / F4 (Bluepill / Blackpill)** | Cortex-M3/M4 | Native | 30–50 | **Inputs only** | FT pins are 5 V-tolerant on inputs, **outputs are still 3.3 V** — cabinet's 5 V CMOS inputs may not see 3.3 V as logic high reliably. Half-solution; would still need output-side level shifters. |

### Recommendation

**Stay on Teensy++ 2.0** — it's the only mainstream board that ticks all
three boxes (5 V native, native USB HID, 40+ GPIO) and PJRC still stocks it.
The category is thin because 5 V native has largely disappeared from new
silicon.

### Fallback if T++2.0 goes EOL

Lowest-friction path: **ATmega2560-based board with the USB chip reflashed
as HID** (e.g. HoodLoader2 on an Arduino Mega). Keeps the project on
avr-libc, preserves the existing direct-register code style, and retains
true 5 V I/O. Downside: two-chip firmware (main ATmega2560 + ATmega16U2
USB-HID bridge) is more complex to maintain than the single-chip T++2.0
setup.
