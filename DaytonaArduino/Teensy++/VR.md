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

### Debugging tips

- **Double-shifts** in Mode 2 = switch bounce. The v1 firmware does **no
  software debouncing** (see *Known limitations*). If you see them, options
  are:
  1. Hardware debounce (RC filter on the paddle line).
  2. Add a counter-based debounce in the Mode 2 branch — require N
     consecutive loops in the same state before accepting the edge.
- **Wrong paddle direction**: D2 and D3 swapped on the wiring side. Either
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
