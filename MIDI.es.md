[English](MIDI.md) | **Español**

# MIDI con Link / Arduinoboy

## Material necesario

- Game Boy compatible y flashcart con la ROM.
- Interfaz Link/Arduinoboy compatible con el protocolo de SPHERE.
- Teclado o emisor MIDI y sus conexiones correspondientes.

El teclado MIDI no se conecta directamente al puerto Link. Si tu interfaz ya funciona con la ROM, no necesitas cambiar su firmware para usar estos archivos.

## Activar la entrada

1. Arranca la ROM.
2. Mantén START + SELECT aproximadamente medio segundo.
3. Suelta ambos botones al entrar en el mezclador.
4. Pulsa SELECT hasta que aparezca **M**.
5. Pulsa B para salir. Vuelve a pulsar las teclas MIDI después de salir.
6. Selecciona canal MIDI 5 en el emisor para probar la asignación polifónica documentada en v057. Los canales 1, 2 y 3 usan asignación directa según el manual.

## Mapeo descrito por el manual de v057

El reparto se repite cada 24 semitonos; la referencia es MIDI 60–83. MIDI 60–71 recorre las notas del anillo en la octava visible. No siempre equivale a una correspondencia cromática: depende del anillo seleccionado.

MIDI 72–83 selecciona arpegios sobre la última raíz inferior, o la nota seleccionada si no hay raíz previa:

| Nota MIDI | Arpegio |
| --- | --- |
| 72 | Mayor |
| 73 | Menor |
| 74 | Sus2 |
| 75 | Sus4 |
| 76 | Quinta |
| 77 | Mayor6 |
| 78 | Menor6 |
| 79 | Dominante7 |
| 80 | Mayor7 |
| 81 | Menor7 |
| 82 | Disminuido |
| 83 | Aumentado |

Pitch bend: aproximadamente ±2 semitonos. CC1: vibrato. CC64: sostenido. CC120/123: parar notas. La respuesta a velocidad depende del instrumento y efecto.

## Variantes CH5

CH5_POLY es la variante descrita en la entrega del 24 de noviembre de 2026 como MIDI desde el arranque, canal 5 y tres notas simultáneas sin remapeo de escalas. El usuario confirma que la ROM funciona correctamente. Utiliza ArduinoBoy en modo mGB con el montaje compatible que ya uses. El mapeo por anillos de la tabla anterior pertenece a la v057 base y no debe aplicarse a CH5_POLY. Se conserva CH5 como versión anterior.

## Si no suena o no hace un acorde

Comprueba M, salida del mezclador, canal del emisor, volumen y ALL. Prueba primero una nota y después tres; anota ROM, interfaz, firmware y notas usadas. Los tres canales tonales se comparten con el directo y el looper: no hay polifonía ilimitada. La confirmación de funcionamiento del usuario no identifica aquí un modelo concreto de interfaz.
