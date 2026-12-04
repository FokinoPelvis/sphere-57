[English](README.md) | **Español**

# SPHERE 57 — instrumento musical para Game Boy

Toca notas, acordes y arpegios, cambia timbres y efectos y graba pequeñas interpretaciones con el looper. Incluye la versión v057 y las variantes MIDI CH5 recuperadas del proyecto.

![SPHERE v057 en ejecución](SPHERE_v057_PS2_tocando.png)

## Descargas

| ROM | Uso |
| --- | --- |
| [SPHERE v057](SPHERE_v057_PS2.gb) | Versión unificada: botones, PS/2, MIDI y modo IR en Color. El sufijo PS2 es el nombre del archivo conservado. |
| [MIDI CH5](SPHERE_v057_MIDI_CH5.gb) | Variante posterior identificada como MIDI canal 5. |
| [MIDI CH5 POLY](SPHERE_v057_MIDI_CH5_POLY.gb) | Variante posterior identificada como polifónica de canal 5; funcionamiento confirmado por el usuario. |

[Manual completo en español (PDF)](SPHERE_v057_Manual_ES.pdf) · [Guía MIDI](MIDI.es.md) · [Notas IR y arranque](SPHERE_v057_IR_LEEME.txt)

## Empezar

1. Abre la ROM en un emulador compatible o cópiala a tu flashcart.
2. Mantén **A** para tocar. Usa **izquierda/derecha** para elegir nota y **arriba/abajo** para cambiar octava.
3. Pulsa y suelta **SELECT** para cambiar anillo/escala y **B** para cambiar efecto.
4. Mantén **B + izquierda/derecha** para cambiar de instrumento.

## Controles de v057

| Control | Acción |
| --- | --- |
| A | Tocar |
| Cruceta horizontal | Elegir nota |
| Cruceta vertical | Cambiar octava |
| SELECT corto | Cambiar anillo/escala |
| B corto | Cambiar efecto al soltar |
| B + izquierda/derecha | Cambiar instrumento |
| B + arriba/abajo | Cambiar acorde/arpegio |
| B + SELECT | Alternar catálogo de 24/127 sonidos |
| SELECT mantenido | Capturar timbre custom mientras suena |
| START corto | Reproducir/parar loop o terminar toma |
| START mantenido | Iniciar toma o añadir capa |
| B + START corto | Activar/desactivar batería |
| B + START mantenido | Deshacer última capa |
| START + SELECT mantenidos | Abrir mezclador; soltar ambos al entrar |

En el mezclador: izquierda/derecha elige canal; A recorre MUTE/SOLO/ALL; START cambia L/R/LR; SELECT cambia entrada; B sale. En Color las entradas son N (normal), I (IR), K (PS/2) y M (MIDI).

## Guardado

La ROM ocupa 2 MiB. El guardado musical es de 128 KiB. Haz copia del SAV antes de actualizar y conserva el mismo nombre base que la ROM. Los custom se guardan al capturarlos y las tomas al terminarlas. No sustituyas el SAV musical por archivos del capturador IR.

## Capturas reales

Capturas obtenidas ejecutando las ROM en PyBoy, ampliadas 4× sin suavizado. No son montajes ni pruebas del accesorio MIDI.

| v057 | MIDI CH5 POLY |
| --- | --- |
| ![v057](SPHERE_v057_PS2.png) | ![MIDI POLY](SPHERE_v057_MIDI_CH5_POLY.png) |

## Estado y alcance

Se ha comprobado el arranque y la respuesta visual al botón A en emulación para v057 y MIDI CH5 POLY. El usuario confirma que la ROM funciona correctamente. En esta preparación no se ha repetido una prueba MIDI con hardware físico. El manual describe v057; las diferencias detalladas de las variantes CH5 requieren recuperar sus fuentes/notas específicas.

Este paquete conserva ROM, documentación y capturas. No incluye fuentes de v057: los ZIP recuperados contienen las ROM compiladas. No se ha asignado una licencia nueva a esos materiales.

## Créditos y procedencia

Consulta [CREDITS.md](CREDITS.es.md): referencias originales de trash80 para ArduinoBoy/mGB, procedencia de los archivos y alcance de las atribuciones.
