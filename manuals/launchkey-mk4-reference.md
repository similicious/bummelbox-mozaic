# Launchkey 49 MK4 — MIDI reference (condensed)

Source: Launchkey MK4 Programmer's Reference Guide v3.0, checked against v2.0 (PDFs not kept). Full text: `launchkey-mk4-programmers-guide-v3.txt`.
Tables that are images in the PDF are transcribed below. Images: `launchkey-mk4-button-ccs.png` (button CCs, 49-key), `launchkey-mk4-colour-palette.png`.

Conventions: the guide numbers channels 1–16. **Mozaic numbers them 0–15**, so guide "Channel 7" is `SendMIDICC 6, …` in Mozaic and status byte `B6h`.

## Ports
- **MIDI In/Out** (USB port 1): keys, wheels, Custom Mode pads/pots/faders. DIN out mirrors this port.
- **DAW In/Out** (USB port 2): DAW mode, LEDs, screen, feature controls. All DAW-mode traffic goes here.
- Sends Note On vel 0 as note off; accepts 80h or 90h vel 0.

## SysEx header
`F0 00 20 29 02 14 <cmd> … F7` (regular SKUs, incl. 49). Mini: `… 02 13 …`.
Mozaic's `SendSysex` adds `F0`/`F7` itself; the payload starts at `00 20 29 …`.

| cmd | Function |
|---|---|
| `01 43 <padID> <R> <G> <B>` | RGB colour for a pad (R/G/B 0–127) |
| `01 53 <buttonID> <R> <G> <B>` | RGB colour for a button (new in v3; the guide doesn't define buttonID, probably the button's CC index) |
| `04 <target> <config>` | Configure display |
| `06 <target> <field> <text…>` | Set display text |
| `09 <target> <1216 bytes>` | Bitmap (ends with `7F` per guide, not `F7`); reply `… 09 7F` when ready for next |

## Mode control
| Message (guide ch / hex) | Meaning |
|---|---|
| ch16 Note `9F 0C 7F` / `9F 0C 00` | DAW mode on / off |
| ch16 Note `9F 0B 7F` / `9F 0B 00` | Feature controls on / off (standalone) |
| ch7 CC `B6 54 01` / `B6 54 00` | DAW takes over Drum mode / Drum back to standalone |

The guide gives DAW mode on/off as plain MIDI. In this repo, `lk.mozaic` sends them wrapped in the Launchkey SysEx header, and that works on the user's hardware: don't "fix" it.

### Mode report / select (ch7, `B6h`)
Sent by the device when the user changes mode; send to change it.

| CC | Area | Values |
|---|---|---|
| `1Dh` (29) | Pads | 1 Drum, 2 DAW, 4 User Chord, 5–8 Custom 1–4, 13 Arp Pattern, 14 Chord Map, 15 DAW Drum (new in v3) |
| `1Eh` (30) | Encoders | 1 Mixer, 2 Plugin, 4 Sends, 5 Transport, 6–9 Custom 1–4 |
| `1Fh` (31) | Faders | 1 Volume, 6–9 Custom 1–4 |

On entering DAW mode: Pads=DAW, Encoders=Plugin, Faders=Volume.

## Surface map

### Pads (2×8)
| Mode | In (from device) | Top row L→R | Bottom row L→R |
|---|---|---|---|
| DAW | Note ch1 (`90h`), poly AT `A0h` | 96–103 (`60h–67h`) | 112–119 (`70h–77h`) |
| DAW Drum (after `B6 54 01`) | Note ch10 (`99h`), poly AT `A9h` (v2 wrongly said `9Ah`/`AAh`) | 40,41,42,43,48,49,50,51 | 36,37,38,39,44,45,46,47 |

### Encoders (8), ch16 `BFh`
- Plugin / Mixer / Sends (absolute): CC 21–28 (`15h–1Ch`). They pick up position if the DAW sends values back.
- Transport (relative): CC 85–92 (`55h–5Ch`). 64 = no move, 65 = +1 CW, 63 = −1 CCW.
- Touch events (if enabled): ch15 `BEh`, same CC, 127 = touch, 0 = release.

### Faders (49/61 only), Volume mode, ch16 `BFh`
- Faders 1–9: CC 5–13 (`05h–0Dh`).
- Fader buttons 1–9: CC 37–45 (`25h–2Dh`).
- Touch: ch15 `BEh`, same CC as fader.

### Buttons in DAW mode, ch16 `BFh` CC (also the LED index)
| CC | Button |
|---|---|
| 51 / 52 (`33h`/`34h`) | Up / Down (right of encoders) |
| 63 (`3Fh`) | Shift |
| 103 / 102 (`67h`/`66h`) | Track ◀ / ▶ |
| 106 / 107 (`6Ah`/`6Bh`) | Pad page Up / Down (left of pads) |
| 104 (`68h`) | `>` (right of pads, top) |
| 105 (`69h`) | Function (right of pads, bottom) |
| 74, 77 / 75, 76 | Top transport cluster: 74 & 77 top row (77 = Undo, Shift → Redo), 75 & 76 bottom row. Likely Capture MIDI 74, Quantise 75, Metronome 76 (MK3 convention; labels not printed in guide) |
| 115 / 116 / 117 / 118 | Play / Stop / Record / Loop |

In standalone mode, 102/103, 74–77, 117, 118 still send CC on ch16 on the MIDI port. Play/Stop send MIDI Realtime Start/Stop.

## LEDs / colour
Send note or CC with the **same index** as the control; velocity/value = palette index.

| Channel (guide / Mozaic) | Effect |
|---|---|
| 1 / 0 | Static |
| 2 / 1 | Flashing (alternates with the static/pulse colour, 1 beat period, 50% duty) |
| 3 / 2 | Pulsing (25%→100%, 2-beat period) |
| 4 / 3 | Monochrome LED brightness: CC = LED index, value = brightness |
| 10 / 9, 11 / 10, 12 / 11 | Static / flash / pulse for DAW-controlled Drum pads |

Flash and pulse follow MIDI clock (or 120 bpm / the last clock).

### Palette (approx. hues; see `launchkey-mk4-colour-palette.png`)
- 0 dark grey, 1 grey, 2 light grey, 3 white
- 4–7 red (light→dark), 8–11 orange/amber, 12–15 yellow
- 16–19 lime, 20–23 green, 24–31 green/mint
- 32–39 cyan/teal, 40–47 sky→blue, 48–51 purple, 52–55 magenta, 56–59 pink
- 60–63 orange/gold/olive, 64–127 mixed extras: 67 blue, 72 red, 78 light blue, 79 blue, 80 violet, 81 purple, 84 orange, 87 bright green, 95 hot pink, 106 red, 119 white, 122 green

## Screen
`F0 00 20 29 02 14 04 <target> <config> F7` configures; `… 06 <target> <field> <ASCII…> F7` sets text.

Targets:
- `00h–1Fh`: temp display for the analogue control with that CC (faders `05h–0Dh`, encoders `15h–1Ch`)
- `20h`: stationary display
- `21h`: global temporary display
- `22h–28h`: mode display names (DAW pad, DAW drum, Mixer, Plugin, Sends, Transport, Volume). Field 0, empty means default

Config byte: `00h` cancels, `7Fh` triggers with current contents. Otherwise bit 6 = auto temp display on change, bit 5 = auto on touch, bits 0–4 = arrangement:

| ID | Layout | Fields |
|---|---|---|
| 1 | 2 lines: name + text value | F0 name, F1 value |
| 2 | 3 lines: title, name, text value | F0 title, F1 name, F2 value |
| 3 | title + 2×4 names (encoder labels) | F0 title, F1–F8 names |
| 4 | name + numeric value (default) | F0 name |

Text is ASCII 32–126, plus 27 empty box, 28 filled box, 29 flat, 30 heart.
Bitmap: 128×64, 19 bytes per row × 64 rows = 1216 bytes, 7 px per byte MSB-first. Targets `20h`/`21h` only.

## Feature controls (CC on ch7 to DAW port; query on ch8; replies on ch7)
`*` = non-volatile, `#` = always enabled in DAW mode.

| CC | Feature |
|---|---|
| 2:34 | Arp swing (14-bit signed) |
| 3:35 | Tempo |
| 4:36 / 5:37 / 6:38 / 7:39 | Arp deviate / ties / accents / ratchets (nibble-split bitmask) |
| 29# / 30# / 31# | Pads / Encoders / Faders layout select |
| 60 | Scale behaviour |
| 61# / 62# | Scale root / scale mode |
| 63# | Shift |
| 68 | DAW 14-bit analogue output |
| 69 | DAW encoder relative output |
| 70 | DAW fader pickup |
| 71 | DAW touch events |
| 73 | Arp on/off |
| 74 | Scale mode on/off |
| 76 | DAW performance note redirect (keybed → DAW port) |
| 77 | Keyboard zones: 0 Part A, 1 Part B, 2 Split, 3 Layer |
| 78 | Split key |
| 79* | Arp connected to Part A (0) / B (1) |
| 83 | DAW drumrack active colour |
| 84 | DAW drumrack on/off |
| 85 / 86 / 87 / 88 | Arp type / rate (incl. triplets) / octave / latch |
| 89 / 90 / 92 | Arp gate % / gate minimum ms / mutate |
| 100*–103* | MIDI channel: Part A, Part B, Chords, Drums (0–15) |
| 104*–106* | Keys velocity curve, pads velocity curve, fixed velocity value |
| 107* | Arp velocity source |
| 108* / 109* | Pad aftertouch type / threshold |
| 110* | MIDI clock out |
| 111* / 112* | LED / screen brightness (0–127) |
| 113* | Temp display timeout (1/10 s, min 1 s) |
| 114* | Vegas mode |
| 115* | External feedback |
| 116*–118* | Power-on default mode: pads / pots / faders |
| 119* | Custom mode fader pickup (0 jump, 1 pickup) |
| 122–125 | Chord Map adventure (1–5), explore (1–8), spread (0–2), roll (0–100 ms) |

Note: the guide lists CC 60 (`3Ch`) for scale behaviour; the decimal column there has a typo.

## Bootloader
Hold Octave Up + Octave Down while powering on. Record toggles Easy Start (mass storage); Play starts the app.
