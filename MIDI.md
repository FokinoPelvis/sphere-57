# MIDI with Link / ArduinoBoy

**English** | [Español](MIDI.es.md) · [Home](README.md)

## What you need

- A compatible Game Boy and a flash cartridge containing the ROM.
- A Link/ArduinoBoy interface compatible with SPHERE's protocol.
- A MIDI keyboard or other MIDI source, with the appropriate connections.

A MIDI keyboard does not connect directly to the Link port. If your interface already works with the ROM, you do not need to change its firmware to use these files.

## Enable MIDI input in the base v057 ROM

1. Start the ROM.
2. Hold START + SELECT for about half a second.
3. Release both buttons when the mixer opens.
4. Press SELECT until **M** appears.
5. Press B to exit. Press your MIDI keys again after leaving the mixer.
6. Select MIDI channel 5 on your controller to try the polyphonic allocation described in the v057 manual. Channels 1, 2 and 3 use direct allocation according to that manual.

## Mapping described in the v057 manual

The mapping repeats every 24 semitones, using MIDI 60–83 as its reference. MIDI 60–71 steps through the ring's notes in the displayed octave. This is not always a chromatic mapping: it depends on the selected ring.

MIDI 72–83 selects arpeggios based on the last root played in the lower range, or the selected note if no previous root is available:

| MIDI note | Arpeggio |
| --- | --- |
| 72 | Major |
| 73 | Minor |
| 74 | Sus2 |
| 75 | Sus4 |
| 76 | Fifth |
| 77 | Major sixth |
| 78 | Minor sixth |
| 79 | Dominant seventh |
| 80 | Major seventh |
| 81 | Minor seventh |
| 82 | Diminished |
| 83 | Augmented |

Pitch bend: approximately ±2 semitones. CC1: vibrato. CC64: sustain. CC120/123: stop notes. Velocity response depends on the instrument and effect.

## CH5 variants

The November 24, 2026 delivery describes CH5_POLY as enabling MIDI at startup, using channel 5, and supporting three simultaneous notes without scale remapping. The project owner reports correct operation. Use ArduinoBoy in mGB mode with your existing compatible setup. **The ring-based mapping above belongs to the base v057 ROM and does not apply to CH5_POLY.** CH5 is retained as the earlier version.

## No sound or missing chord notes?

Check M input mode, exit the mixer, check your controller's channel and volume, and select ALL in the mixer. Try one note first, then three; record the ROM, interface, firmware and notes used if reporting an issue. The three tonal channels are shared with live playing and the looper, so polyphony is limited. The owner's working setup is not identified here by a specific interface model.
