# CLAUDE.md

Mozaic scripts (iOS AUv3 MIDI plugin) that integrate a Novation Launchkey 49 MK4 with Loopy Pro.

## Reference docs (`manuals/`)
- `manuals/mozaic-reference.md`: condensed Mozaic 1.3 language and API reference. Read it before writing or editing `.mozaic` code.
- `manuals/launchkey-mk4-reference.md`: Launchkey MK4 MIDI/SysEx reference (DAW mode, pad/button/encoder CCs, LED colours, screen). Read it before touching Launchkey communication.
- Local only (gitignored, copyrighted source material; may be missing in a fresh clone):
  - Full extracted text, grep-able, with `===== Page N =====` markers: `manuals/mozaic-manual.txt`, `manuals/launchkey-mk4-programmers-guide-v3.txt` (Launchkey guide v3.0).
  - Images: `manuals/launchkey-mk4-button-ccs.png`, `manuals/launchkey-mk4-colour-palette.png`.

Watch out: the Launchkey guide numbers channels 1–16, and Mozaic uses 0–15.
