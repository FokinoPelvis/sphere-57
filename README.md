# SPHERE 57 — make music on your Game Boy

**English** | [Español](README.es.md)

SPHERE turns your Game Boy into a small musical instrument. Pick a sound, hold A and move around the circle of notes. Try a melody, turn it into a chord, add an echo, or let an arpeggio play the notes one after another.

The idea is to make music by playing and listening. You do not need to read sheet music to get started: choose a scale, explore its notes and hear how the same phrase changes with different chords and sounds. It is a way to improvise, try out musical ideas and enjoy the Game Boy's sound.

You can record a short phrase, loop it and play over it. If you prefer piano keys, the MIDI version lets you play through a compatible ArduinoBoy interface, including three-note chords on MIDI channel 5.

![Playing SPHERE on Game Boy](SPHERE_v057_PS2_tocando.png)

## Start with a note, then try a chord

Hold **A** and use **Left/Right** to move between notes. **Up/Down** changes the octave. Take your time: a few notes are enough to start a melody.

Now use **B + Up/Down** to choose a chord or arpeggio, then play again. Try a major chord, switch to minor and listen to the difference. A chord plays notes together; an arpeggio plays them in a sequence. Moving the root note lets you try different chord progressions with the same controls.

Tap **SELECT** to explore another ring or scale. Change the instrument with **B + Left/Right**, or tap **B** to try an effect. Echo adds repetitions; Slide makes the pitch glide. A simple phrase can feel quite different with a new sound.

## A few things to try

- **Explore chords:** play a short melody, then try it with major, minor or suspended chords.
- **Play with arpeggios:** hold a note and listen to the pattern, then move to another root or octave.
- **Build a loop:** hold START to begin recording, play a phrase and tap START to finish. Tap START to play it back; hold START again to add a layer.
- **Make your own sounds:** combine an instrument, chord and effect, then hold SELECT while it is sounding to capture a custom sound.
- **Use a MIDI keyboard:** choose CH5 POLY and play up to three notes together through a compatible ArduinoBoy in mGB mode.

The looper and live playing share the Game Boy's sound channels. Keeping a part simple can leave more room for the next one.

## Downloads

| ROM | Description |
| --- | --- |
| [SPHERE v057](SPHERE_v057_PS2.gb) | Start here to play with the console's buttons. Also includes PS/2, MIDI and infrared input on Game Boy Color. |
| [MIDI CH5](SPHERE_v057_MIDI_CH5.gb) | Earlier MIDI channel 5 variant. |
| [MIDI CH5 POLY](SPHERE_v057_MIDI_CH5_POLY.gb) | For playing with a MIDI keyboard: MIDI enabled at startup, channel 5 and up to three simultaneous notes. |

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

Captured in PyBoy and enlarged 4× without smoothing.

| v057 | MIDI CH5 POLY |
| --- | --- |
| ![v057](SPHERE_v057_PS2.png) | ![MIDI POLY](SPHERE_v057_MIDI_CH5_POLY.png) |

## About this release

The downloads contain the ready-to-play ROMs. Source code is not included. The original PDF covers v057; the [MIDI guide](MIDI.md) explains how CH5 POLY differs.

## Credits

A project by **David Antúnez (FokinoPelvis)**. See the [credits and references](CREDITS.md) for ArduinoBoy, mGB and details about this release.
