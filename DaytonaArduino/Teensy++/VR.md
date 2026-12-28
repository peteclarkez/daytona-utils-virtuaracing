# Virtua Racing / Shifter Mode Switching

The DaytonaUSB firmware supports four shifter configurations, selected by
two jumpers on PORTE pins **E5** and **E6**. The same board can drive a
Daytona cabinet (gear stick) or a Virtua Racing cabinet (paddle shifters)
without re-flashing.

This document exists so the behaviour can be tuned during bench / in-cabinet
testing without re-reading the whole source.

---

## Jumper configuration

Jumpers short the selected E-port pin to GND (internal pull-up keeps an
un-fitted pin high). Read once per USB HID frame inside
`getControllerData()` in [DaytonaUSB.c](DaytonaUSB.c).

| E6 jumper | E5 jumper | Mode                                      |
|-----------|-----------|-------------------------------------------|
| off       | off       | **1 — Gear stick** (Daytona, the default) |
| off       | **on**    | **2 — Paddle shifter** (VR)               |
| **on**    | **on**    | **3 — Paddles as buttons** (VR)           |
| **on**    | off       | **4 — Decoder off** (raw shifter inputs)  |

With E5 open, E6 works exactly as it did in the original firmware, so
existing cabinets need no jumper changes when upgrading. Fitting E5 is what
selects the paddle modes.

**E5 is not an edge pin.** On the Teensy++ 2.0 it is a small interior pad
between the USB socket and the processor, so the jumper needs a soldered wire.

## Pin map (PORTD bits used by the shifter logic)

| Pin | Mode 1 (gear stick) | Mode 2 (paddle shift) | Mode 3 (paddle buttons) | Mode 4 (decoder off) |
|-----|---------------------|-----------------------|-------------------------|----------------------|
| D1  | gear-stick bit 2    | unused                | unused                  | button15             |
| D2  | gear-stick bit 1    | down paddle (shift)   | down paddle → button17  | button14             |
| D3  | gear-stick bit 0    | up paddle (shift)     | up paddle → button18    | button13             |

D4 is button12 in every mode.

All other pins — PORTC buttons 1–8, D7/D5/D4/D0 for buttons 9/11/12/16, E0 for
button10, E7 for flight-vs-racing ADC mode, PORTF analog in, PORTA drive
board, PORTB lamp output — are unchanged from the original firmware.

## Virtua Racing cabinet buttons

These names assume straight-through wiring: button 1 to pin A1 on the
cabinet's 50-pin I/O connector, button 2 to A2, and so on.

| Button         | Pin            | Cabinet control          |
|----------------|----------------|--------------------------|
| 1              | C7             | Coin 1                   |
| 2              | C6             | Coin 2                   |
| 3              | C5             | Test                     |
| 4              | C4             | Service                  |
| 5              | C3             | Start                    |
| 6              | C2             | VR1 (red)                |
| 7              | C1             | VR2 (blue)               |
| 8              | C0             | VR3 (yellow)             |
| 9              | D7             | VR4 (green)              |
| 10, 11, 12, 16 | E0, D5, D4, D0 | Unused in Virtua Racing  |

Names are from MAME's `model1.cpp`. The
[Model 1 pinout sheet](https://www.arcade-museum.com/manuals-misc/Sega-Model-1_pinout.pdf)
agrees, except that it leaves Coin 2 blank.

### Check the paddle wiring first

The sources disagree on the paddle pins, and neither fully matches this
firmware:

| Source        | Shift down | Shift up |
|---------------|------------|----------|
| This firmware | D2         | D3       |
| MAME          | A13 → D3   | A14 → D2 |
| Pinout sheet  | A14 → D2   | A15 → D1 |

If MAME is right, up and down are swapped on a straight-through cabinet. If
the sheet is right, the up paddle does nothing, because Modes 2 and 3 ignore
D1.

To find out, fit only the E6 jumper (Mode 4) and pull each paddle: button 13
is D3, button 14 is D2 and button 15 is D1. Then wire down to D2 and up to D3,
or change the pins in the Mode 2 and Mode 3 branches of `getControllerData()`.

## HID button output per mode

| Button       | Mode 1           | Mode 2                    | Mode 3           | Mode 4 |
|--------------|------------------|---------------------------|------------------|--------|
| 13           | 0                | 0                         | 0                | D3     |
| 14           | 0                | 0                         | 0                | D2     |
| 15           | 0                | 0                         | 0                | D1     |
| 17           | 0                | 0                         | D2 (down paddle) | 0      |
| 18           | 0                | 0                         | D3 (up paddle)   | 0      |
| 19           | 0                | 0                         | 0                | 0      |
| 20 (neutral) | 1 when stick = N | **never** (skips neutral) | 0                | 0      |
| 21 (gear 1)  | 1 when stick = 1 | 1 when `paddleGear == 1`  | 0                | 0      |
| 22 (gear 2)  | 1 when stick = 2 | 1 when `paddleGear == 2`  | 0                | 0      |
| 23 (gear 3)  | 1 when stick = 3 | 1 when `paddleGear == 3`  | 0                | 0      |
| 24 (gear 4)  | 1 when stick = 4 | 1 when `paddleGear == 4`  | 0                | 0      |

### Host-side note — "unset" vs "neutral"

Mode 2 has four *on-the-stick* gear states (1–4) and a fifth **"unset"**
state that only exists at cold boot / after jumper changes. In the HID
report, unset looks like **all of buttons 20–24 are zero**. This is
deliberately distinct from neutral (button 20 = 1, produced only by
Mode 1) so the host-side mapping software can tell "pre-first-shift" apart
from "neutral gear".

A host-side configuration should therefore bind buttons 21–24 to gears 1–4
and leave button 20 bound only for the Daytona cabinet.

## Mode 2 state machine

```
             +-------+
  boot ----> | unset | --(any paddle press)--> gear 1
             +-------+
                                     up paddle
  gear 1 <---- gear 2 <---- gear 3 <---- gear 4
             down paddle
```

- **Shift trigger**: rising edge of paddle press (not pressed last loop,
  pressed this loop). One physical press = exactly one shift. Hold does
  not repeat.
- **First press after boot**: either paddle (up or down) moves to gear 1.
- **Clamps**: gear 1 + down → stays at gear 1. Gear 4 + up → stays at
  gear 4.
- **No path back to "unset"** without a power cycle / jumper change —
  once you've started shifting, you're committed to gears 1–4.
- **Jumper change at runtime**: when the firmware sees any non-Mode-2
  jumper state, it zeros `paddleGear`, `prevPaddleUp` and `prevPaddleDown`,
  so re-entering Mode 2 always starts at "unset".

State lives in three file-scope statics in
[DaytonaUSB.c](DaytonaUSB.c):

```c
static uint8_t paddleGear = 0;       // 0 = unset, 1-4 = current gear
static uint8_t prevPaddleUp = 0;
static uint8_t prevPaddleDown = 0;
```

## Lamp and wheel commands (PC → board)

The PC sends 3-byte HID output reports: `command, value, 0`. Each value stays
in force until the next one replaces it; there is no timeout.

| Command | Goes to         | Value           |
|---------|-----------------|-----------------|
| `0x01`  | PORTA (A0–A7)   | Wheel command   |
| `0x02`  | PORTB (B0–B7)   | Lamp bits       |

### Lamps

One bit per lamp: 1 = on, 0 = off. Bit order is the one Virtua Racing uses
(from MAME's `model1.cpp`).

| Pin | Value  | Lamp           |
|-----|--------|----------------|
| B0  | `0x01` | Coin counter 1 |
| B1  | `0x02` | Coin counter 2 |
| B2  | `0x04` | Start          |
| B3  | `0x08` | VR1 (red)      |
| B4  | `0x10` | VR2 (blue)     |
| B5  | `0x20` | VR3 (yellow)   |
| B6  | `0x40` | VR4 (green)    |
| B7  | `0x80` | Race leader    |

Every write sets all eight outputs, so add the values of everything that
should be on:

- Start on: `02 04 00`
- Start and VR1 on: `02 0C 00`
- All four VR lamps on: `02 78 00`
- All off: `02 00 00`

B0–B7 are logic outputs. Drive the lamps through the cabinet's lamp driver,
not directly from the pins.

### Wheel feedback

The high digit is the action and the low digit (`x`) is the strength.

| Value  | Action                                 | Example             |
|--------|----------------------------------------|---------------------|
| `0x10` | Motor off                              | `01 10 00`          |
| `0x2x` | Hold (friction)                        | `01 23 00`          |
| `0x3x` | Centre                                 | `01 3B 00`          |
| `0x4x` | Uncentre (push away from centre)       | `01 43 00`          |
| `0x5x` | Roll left                              | `01 53 00`          |
| `0x6x` | Roll right                             | `01 63 00`          |

**Strength range depends on the drive board.** Virtua Racing sends 0–F. In its
default (Model 2) mode, DaytonaDriveFeedbackUSB halves that to suit a Daytona
board: 0–7 for most actions and 8–F for centre (`0x38`–`0x3F`). Set
`direct=true` in `drive.ini` to send the game's values unchanged.

The firmware passes these bytes straight through. The meanings come from
`src/src/DriveTranslation.bas` and have not been checked on a Virtua Racing
drive board. Start with low strengths, keep hands clear of the wheel, and
finish with `01 10 00`, because the last command stays active.

### Sending commands from Linux

Each write is 4 bytes: `00` (report ID), command, value, `00`.

1. Find the board (USB ID `0ca3:3cfc`):

   ```bash
   grep -il '0CA3.*3CFC' /sys/class/hidraw/*/device/uevent
   ```

   If this prints `/sys/class/hidraw/hidraw3/...`, the device is
   `/dev/hidraw3`. Use your own number below.

2. Lamps (command `02`):

   ```bash
   printf '\x00\x02\x04\x00' | sudo tee /dev/hidraw3 >/dev/null   # Start on
   printf '\x00\x02\x7C\x00' | sudo tee /dev/hidraw3 >/dev/null   # Start and VR1-4 on
   printf '\x00\x02\x00\x00' | sudo tee /dev/hidraw3 >/dev/null   # all off
   ```

3. Wheel (command `01`). Run `sudo -v` first so a password prompt cannot
   delay the motor-off command. Each line moves the wheel for half a second,
   then turns the motor off:

   ```bash
   # roll left, low strength
   printf '\x00\x01\x51\x00' | sudo tee /dev/hidraw3 >/dev/null; sleep 0.5; printf '\x00\x01\x10\x00' | sudo tee /dev/hidraw3 >/dev/null
   # roll right, low strength
   printf '\x00\x01\x61\x00' | sudo tee /dev/hidraw3 >/dev/null; sleep 0.5; printf '\x00\x01\x10\x00' | sudo tee /dev/hidraw3 >/dev/null
   ```

   To stop the motor at any time:

   ```bash
   printf '\x00\x01\x10\x00' | sudo tee /dev/hidraw3 >/dev/null
   ```

   Keep the cabinet's power switch within reach, in case the wheel does not
   respond to motor off.

### Sending commands from Windows

Use DaytonaDriveFeedbackUSB from this repo:

- **With a game:** run it alongside MAME. It passes the game's lamp and wheel
  data to the board automatically.
- **By hand:** type a hex value in the lamp or drive box and press Enter.
  With no game running, the app resets both almost immediately, so Linux is
  better for bench testing.

### If nothing happens

- **Lamps:** send `0x04` and measure B2. About 5 V means the board is working
  and the fault is in the lamp driver or wiring.
- **Wheel:** with the drive board disconnected, send `0x10` and measure A4.
  It should be about 5 V, with the other A pins at 0 V. If so, check the
  wiring to the drive board and its power.

## Testing

After `pio run -t upload`, verify each mode in turn. A USB HID monitor
(`jstest` on Linux, *Game Controllers* on Windows, *Joystick Show* on macOS)
is enough — you don't need the cabinet.

1. **No jumpers fitted → Mode 1.** Buttons 20–24 should match the original
   firmware for a given gear-stick input. With D1–D3 open, button20
   (neutral) is asserted.
2. **E5 jumper only → Mode 2.** From a cold boot: buttons 20–24 all zero.
   - One press of D3 (up) → button21 asserted.
   - Further up presses step through button22, 23, 24; stay at 24.
   - Down presses step back 24 → 23 → 22 → 21; stay at 21.
   - button20 must never assert in this mode.
3. **E5 and E6 jumpers → Mode 3.** Grounding D2 should fire button17 only;
   grounding D3 should fire button18 only. Buttons 20–24 should stay zero.
4. **E6 jumper only → Mode 4.** Grounding D3, D2 and D1 should fire
   buttons 13, 14 and 15 respectively. Buttons 20–24 should stay zero.
5. **Lamps.** Send `0x04`, `0x08`, `0x10`, `0x20`, `0x40` and `0x80` in turn.
   Pins B2–B7 should go to 5 V one at a time.

### Debugging tips

- **Double-shifts** in Mode 2 = switch bounce. The v1 firmware does **no
  software debouncing** (see *Known limitations*). If you see them, options
  are:
  1. Hardware debounce (RC filter on the paddle line).
  2. Add a counter-based debounce in the Mode 2 branch — require N
     consecutive loops in the same state before accepting the edge.
- **Wrong paddle direction, or one paddle does nothing**: see
  [Check the paddle wiring first](#check-the-paddle-wiring-first). Either
  fix the wiring, or swap the `bitLow(bitD, 3)` / `bitLow(bitD, 2)` lines
  in the Mode 2 and Mode 3 branches of `getControllerData()`.
- **Mode isn't changing when you move a jumper**: check E5/E6 with a
  multimeter against GND — should read 0 V when the jumper is fitted, ~5 V
  when it isn't. If a pin stays high with the jumper fitted, the pull-up
  is fighting a short elsewhere on that net.

## Known limitations

- No software switch debouncing in v1 (see *Debugging tips*).
- No EEPROM persistence of `paddleGear` — boot always starts "unset".
- Mode 2 deliberately has no "neutral" HID output. If the host software
  *requires* neutral for the VR cab, we'd need another mode or a dedicated
  "to-neutral" input.
