# Credits and provenance

**English** | [Español](CREDITS.es.md) · [Home](README.md)

## The SPHERE project

SPHERE is a musical project by **David Antúnez (FokinoPelvis)**, developed with assistance from ChatGPT. Thanks to the Game Boy music community and the projects listed below.

## Original MIDI references

| Project / contributors | Original reference | Documented relationship |
| --- | --- | --- |
| ArduinoBoy — trash80 and contributors | https://github.com/trash80/Arduinoboy | MIDI interface over Link; compatibility reference for the external hardware. |
| mGB — trash80 and contributors | https://github.com/trash80/mGB | Game Boy MIDI program and reference for ArduinoBoy's mGB mode. |

Both repositories identify GPL-2.0 as their license. Their authors retain their respective rights and credits. These links establish compatibility references; **they do not, on their own, prove that SPHERE contains copied code from either project**. Without SPHERE v057's source files, specific routines cannot be attributed and a complete list of reused code cannot be established. SPHERE as a whole is not attributed to trash80, and no license for SPHERE is inferred from these links.

References checked on December 4, 2026. If the source files are recovered, preserve their author and license notices and complete the attribution file by file.

## Included materials

| File | Provenance |
| --- | --- |
| SPHERE_v057_PS2.gb | SPHERE_v057.zip preserved in the project archives. |
| SPHERE_v057_MIDI_CH5.gb | SPHERE_v057_MIDI_CH5.zip, delivered November 24, 2026. |
| SPHERE_v057_MIDI_CH5_POLY.gb | SPHERE_v057_MIDI_CH5_POLY.zip, delivered November 24, 2026. |
| SPHERE_v057_Manual_ES.pdf | Original v057 manual dated October 25, 2026. |
| SPHERE_v057_IR_LEEME.txt | Preserved original notes about startup fixes and infrared input. |
| *.png | New captures of the ROMs running in PyBoy, enlarged without smoothing. |
| English Markdown documentation | Translation of this repository's Spanish documentation; the Spanish versions remain available. |

The ROM bytes have not been modified. SHA256SUMS identifies the distributed files. The source files referenced in the original manual were absent from the recovered ZIPs: this is a distribution of ROMs and documentation, not a reproducible build package.

## Checks for this release

Startup and the visual response to A were checked in PyBoy for v057 and CH5 POLY. External MIDI hardware testing was not repeated for this release. No new license has been assigned to the distributed materials.
