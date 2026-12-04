# SPHERE 57 — a musical instrument for Game Boy

**English** | [Español](README.es.md)

Play notes, chords and arpeggios, explore sounds and effects, and record short performances with the looper. This repository includes SPHERE v057 and its MIDI CH5 variants.

![SPHERE v057 running](SPHERE_v057_PS2_tocando.png)

## Downloads

| ROM | Description |
| --- | --- |
| [SPHERE v057](SPHERE_v057_PS2.gb) | Unified version with button controls, PS/2, MIDI and infrared input on Game Boy Color. PS2 is the preserved original filename suffix. |
| [MIDI CH5](SPHERE_v057_MIDI_CH5.gb) | Earlier MIDI channel 5 variant. |
| [MIDI CH5 POLY](SPHERE_v057_MIDI_CH5_POLY.gb) | Channel 5 polyphonic variant; working operation reported by the project owner. |

[MIDI guide](MIDI.md) · [Full original manual — Spanish PDF](SPHERE_v057_Manual_ES.pdf) · [Original IR and startup notes — Spanish](SPHERE_v057_IR_LEEME.txt)

## Quick start

1. Open the ROM in a compatible emulator or copy it to your flash cartridge.
2. Hold **A** to play. Press **Left/Right** to select a note and **Up/Down** to change the octave.
3. Tap and release **SELECT** to change the ring/scale, or **B** to change the effect.
4. Hold **B + Left/Right** to choose an instrument.

## v057 controls

| Control | Action |
| --- | --- |
| A | Play the selected note |
| Left / Right | Select a note |
| Up / Down | Change octave |
| Tap SELECT | Change ring/scale |
| Tap B | Change effect on release |
| B + Left / Right | Change instrument |
| B + Up / Down | Change chord/arpeggio |
| B + SELECT | Switch between the 24-sound and 127-sound catalogs |
| Hold SELECT | Capture a custom sound while it is playing |
| Tap START | Play/stop a loop, or finish a recording |
| Hold START | Start recording or add a layer |
| Tap B + START | Enable/disable drums |
| Hold B + START | Undo the last layer |
| Hold START + SELECT | Open the mixer; release both buttons once it opens |

In the mixer: Left/Right selects a channel; A cycles through MUTE/SOLO/ALL; START switches L/R/LR output; SELECT changes input mode; B exits. On Game Boy Color, input modes are N (normal), I (infrared), K (PS/2) and M (MIDI).

## Saving

The ROM is 2 MiB; the musical save file is 128 KiB. Back up your SAV before updating and give it the same base filename as the ROM. Custom sounds are saved when captured; recordings are saved when completed. Do not replace your musical SAV with an infrared capture file.

## Screenshots

Actual ROM captures from PyBoy, enlarged 4× using nearest-neighbor scaling. These show emulator output, not tests of the external MIDI interface.

| v057 | MIDI CH5 POLY |
| --- | --- |
| ![v057](SPHERE_v057_PS2.png) | ![MIDI POLY](SPHERE_v057_MIDI_CH5_POLY.png) |

## Status and scope

Startup and the visual response to the A button were checked in emulation for v057 and MIDI CH5 POLY. The project owner reports that the ROM works correctly. Physical MIDI testing was not repeated when preparing this repository. The original manual covers v057; see the MIDI guide for the documented CH5_POLY differences.

This repository contains compiled ROMs, documentation and screenshots. The recovered ZIP archives did not include v057 source code. No new license has been assigned to these materials.

## Credits and provenance

See [CREDITS.md](CREDITS.md) for the original ArduinoBoy/mGB references by trash80, the provenance of the included files, and the limits of the available attribution evidence.
