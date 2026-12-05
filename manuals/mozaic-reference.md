# Mozaic 1.3 — scripting reference (condensed)

Source: Mozaic Programming Guide 1.3, doc rev. 2 (PDF not kept). Full text with page markers: `mozaic-manual.txt`. Grep it for full command docs and examples (chapter 9, pages 46–86, alphabetical).

## Language essentials
- Case-insensitive. One instruction per line. Comments use `//`. Strings use `{braces}`.
- Blocks: `@EventName … @End`. User subroutines: `@MyName … @End`, invoked with `Call @MyName`. No parameters, no return values; pass data through variables.
- **All variables are global** to the plugin instance. They are created on first assignment; reading an unassigned variable is an error. Initialise in `@OnLoad`.
- Every variable is also an array of up to 1024 cells; `x` is `x[0]`. Bulk init: `a = [1,2,3]` or `a[8] = [..]` (start at index 8).
- Variables (including arrays) are saved with AU state. Use `if Unassigned var` in `@OnLoad` to avoid clobbering restored state.
- Numbers are 24-bit accurate; floats are allowed. Hex literals: `0x90`. Booleans: `YES` / `NO`.
- `if … elseif … else … endif`. Operators: `= <> < > <= >=`, `and`, `or`, `NOT`, `+ - * / %`, integer `& | ^`, unary `-`. Logical operators evaluate left to right, so use parentheses.
- System state (e.g. `HostRunning`) does not update inside a loop.
- Loops: `for i = 0 to 7 … endfor`, `while cond … endwhile`, `repeat … until cond`.
- Nested function calls with arguments need parentheses: `SetKnobValue LastKnob, (Random 0, (GetKnobValue 5))`.
- `Exit` leaves the current event.
- `GLOBAL0`–`GLOBAL99`: shared across all Mozaic instances, unreliable.
- **MIDI channels are 0–15** (channel 10 is `9`).

## Events
Ordered generic → specific: `@OnMidiInput` → `@OnMidiNote` → `@OnMidiNoteOn` / `@OnMidiNoteOff`; `@OnMidiInput` → `@OnMidiCC` → `@OnPedalDown` / `@OnPedalUp`.

| Event | Fires when |
|---|---|
| `@OnLoad` | Script uploaded, preset loaded, or host restores state |
| `@OnMidiInput` | Any MIDI (not SysEx) |
| `@OnMidiNote` / `@OnMidiNoteOn` / `@OnMidiNoteOff` | Notes. Incoming vel-0 note-ons arrive as note-offs |
| `@OnMidiCC` | CC (`MIDIByte2` = CC#, `MIDIByte3` = value) |
| `@OnPedalDown` / `@OnPedalUp` | Sustain pedal |
| `@OnSysex` | SysEx < 1024 bytes |
| `@OnHostStart` / `@OnHostStop` | Host transport |
| `@OnNewBar` / `@OnNewBeat` | Only while the host is playing |
| `@OnMetroPulse` | `SetMetroPPQN` pulses per beat |
| `@OnTimer` | `SetTimerInterval` ms; `StartTimer` / `StopTimer` / `ResetTimer` |
| `@OnKnobChange` | `LastKnob` |
| `@OnPadDown` / `@OnPadUp` | `LastPad`, `LastPadVelocity` |
| `@OnShiftDown` / `@OnShiftUp` | On-screen Shift |
| `@OnXYChange` | `GetXValue`, `GetYValue` |
| `@OnAUParameter` | `LastAUParameter`, `GetAUParameter n` (8 params) |
| `@Description` | Text block, not an event |

## MIDI
```
SendMIDIOut <b1>, <b2>, <b3> [,<delay_ms>]
SendMIDINoteOn <chan>, <note>, <vel> [,<delay>]
SendMIDINoteOff <chan>, <note>, <vel> [,<delay>]
SendMIDICC <chan>, <cc>, <value> [,<delay>]
SendMIDIPitchbend <chan>, <value> [,<delay>]
SendMIDIProgramChange <chan>, <value> [,<delay>]
SendMIDIBankSelect <chan>, <MSB>, <LSB> [,<delay>]
SendMIDIThru [<delay>]
SendMIDIThruOnCh <chan> [,<delay>]
ConfigureMPE <lowerzone>, <upperzone>
```
Read-only values in handlers: `MIDIByte1/2/3`, `MIDICommand` (status with channel stripped, e.g. `0x90`), `MIDIChannel`, `MIDINote`, `MIDIVelocity`, `MIDISustainPedalDown`.
Delays are scheduled by Mozaic internally. Byte count is inferred from the status byte.

## SysEx
```
SendSysex <array>, <length> [,<checksum_algo>, <checksum_start_index>]   // algo: 0 none, 1 Roland/Boss, 2 Fractal
SendSysexThru
ReceiveSysex <array>
<n> = SysexSize
```
- Arrays hold **only the data between F0 and F7**; Mozaic adds or strips them.
- Max 1024 bytes per message, 16 KB per time slice. SysEx **cannot be delayed or queued**: it goes out at the end of the current time slice.
- SysEx never triggers `@OnMidiInput` and isn't passed through unless the script handles it. Some AU hosts block SysEx.

## Host / timing
`HostTempo`, `HostBar`, `HostBeat`, `HostBeatsPerMeasure`, `HostRunning`, `QuarterNote` (ms), `CurrentMetroPulse`, `SetMetroPPQN n`, `SetMetroSwing %`, `SetAUParameter p, v`, `SetShortName {name}`, `SystemTime` (ms).

LFOs: `SetupLFO lfo, min, max, sync, freq`, `SetLFOType lfo, {Sine|Cosine|Square|Triangle|RampUp|RampDown|SH}`, `ResetLFO lfo [,phase]`, `GetLFOValue lfo`.

## GUI
22 knobs/sliders (0–21, value 0–127 float), 16 pads (0–15), 1 XY pad, 1 Shift.
`ShowLayout n` (0 Mix, 1 Knobs, 2 Pads, 3 Sliders, 4 Minimal with description).
`LabelKnob n, {..}`, `LabelKnobs {title}`, `SetKnobValue n, v`, `GetKnobValue n`, `LabelPad n, {..}`, `LabelPads {title}`, `ColorPad n, 0–7` (white, red, yellow, green, light blue, lavender, violet, magenta), `LatchPad n, state`, `FlashPad n`, `PadState n`, `FlashUserLed`, `LabelXY {..}`, `SetXYValues x, y`, `GetXYMorphValue tl, tr, bl, br`, `ShiftPressed`, `MotionPitch/Roll/Yaw`.
`Log a, {text}, b …`, `LogTime`.

## Scales
`PresetScale {name}|n`, `CustomScale c, c#, …, b`, `SetRootNote n`, `InScale note`, `ScaleQuantize note`, `NoteName note [,showOctave]`, `RootNoteName`, `ScaleName [n]`.

## Math / arrays
`FillArray v, val`, `CopyArray src, dst [,n]` (always pass n; arrays are 1024 cells), `Inc v [,max]`, `Dec v [,min]`, `Unassigned v`, `Round`, `RoundUp`, `RoundDown`, `Random [min, max]`, `Clip v, min, max`, `TranslateScale v, inMin, inMax, outMin, outMax`, `TranslateCurve v, curve [,min, max]`, `Sin`, `Cos`, `Tan`, `Tanh`, `Exp`, `Sqrt`, `Abs`, `Logn`, `Log10`, `Pow b, e`, `Div a, b` (integer).

## Note state matrix (16 × 128, not saved)
`ResetNoteStates [default]`, `SetNoteState chan, note, v`, `GetNoteState chan, note`.
