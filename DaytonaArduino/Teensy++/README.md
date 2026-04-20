# DaytonaUSB — Teensy++ 2.0 Firmware

USB HID gamepad firmware for the Daytona / Virtua Racing cabinet interface.
Runs on a **Teensy++ 2.0** board (Atmel **AT90USB1286** @ 16 MHz).

The code is bare-metal AVR C against `avr-libc` — it does **not** use the
Arduino framework. Sources:

- [DaytonaUSB.c](DaytonaUSB.c) — main loop, EEPROM config, button/axis mapping
- [usb_gamepad.c](usb_gamepad.c) / [usb_gamepad.h](usb_gamepad.h) — USB HID stack
- [analog.c](analog.c) / [analog.h](analog.h) — ADC helpers

Two build toolchains are supported. Pick whichever fits your environment —
both produce the same firmware.

---

## Option A — PlatformIO (recommended, cross-platform)

Works on Linux, macOS, and Windows. No IDE install required; the toolchain is
downloaded automatically on first build.

### One-time setup

1. Install PlatformIO Core:
   ```bash
   pip install platformio
   ```
   (or install the [PlatformIO IDE](https://platformio.org/platformio-ide)
   extension in VS Code, which bundles Core.)

2. Install `teensy_loader_cli` for flashing over the HalfKay bootloader:
   - **Linux (Debian/Ubuntu):** `sudo apt install teensy-loader-cli`
   - **macOS:** `brew install teensy_loader_cli`
   - **Windows:** download from <https://www.pjrc.com/teensy/loader_cli.html>
     and place `teensy_loader_cli.exe` on your `PATH`.

   On Linux you will also want the PJRC udev rules so non-root users can flash:
   <https://www.pjrc.com/teensy/00-teensy.rules>.

### Build

From this directory ([DaytonaArduino/Teensy++/](./)):

```bash
pio run
```

The firmware is written to `.pio/build/teensy2pp/firmware.hex`.

### Flash

```bash
pio run -t upload
```

Press the **reset button** on the Teensy++ when prompted — HalfKay enters
bootloader mode and `teensy_loader_cli` writes the hex file.

### Clean

```bash
pio run -t clean
```

### Configuration

See [platformio.ini](platformio.ini). The compiler flags there mirror the
Atmel Studio `Release` configuration (`-Os`, `-std=gnu99`, `-funsigned-char`,
`-funsigned-bitfields`, `-fpack-struct`, `-fshort-enums`, `F_CPU=16000000UL`).

---

## Option B — Atmel Studio (Windows, original toolchain)

This is how the firmware was originally developed. Still fully supported; use
it if you already have Atmel Studio installed or need the integrated debugger.

### Requirements

- Windows
- [Microchip Studio](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio)
  (formerly Atmel Studio 7) — includes the AVR 8-bit GCC toolchain
- [Teensy Loader](https://www.pjrc.com/teensy/loader.html) (GUI) for flashing

### Build

1. Open [DaytonaUSB.atsln](DaytonaUSB.atsln) in Microchip Studio.
2. Select the **Release** configuration.
3. **Build → Build Solution** (F7).

Output hex is written to `Release/MegaJoy.hex` (filename inherited from the
original MegaJoy project this was forked from — it is the Teensy++ firmware
despite the name).

### Flash

1. Open the **Teensy Loader** application.
2. **File → Open HEX File** and select `Release/MegaJoy.hex`.
3. Press the reset button on the Teensy++ — Teensy Loader auto-programs and
   reboots the board.

### Configurations

The `.cproj` defines four configurations (`Debug`, `Release`, `Hex Files`,
`HexFiles`) kept for historical reasons. `Release` is the one you want for
production firmware.

---

## Files you can ignore

- [Makefile](Makefile) — a stale WinAVR template left over from the upstream
  MegaJoy project. It references source files (`gamepad.c`, `PS2/*`, `Wii/*`)
  that are not part of this firmware. Do **not** use it; prefer PlatformIO or
  Atmel Studio.
- `Debug/`, `HexFiles/` — Atmel Studio build output directories (tracked in
  git only for reference hex files).
- `.pio/` — PlatformIO build output (gitignored).
