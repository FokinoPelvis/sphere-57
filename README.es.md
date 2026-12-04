# SPHERE 57 — haz música con tu Game Boy

[English](README.md) | **Español**

SPHERE convierte tu Game Boy en un pequeño instrumento musical. Elige un sonido, mantén A y recorre el círculo de notas. Prueba una melodía, conviértela en un acorde, añade un eco o deja que un arpegio toque las notas una detrás de otra.

La idea es hacer música jugando y escuchando. No necesitas leer partituras para empezar: eliges una escala, exploras sus notas y escuchas cómo cambia una misma frase al probar otros acordes y sonidos. Sirve para improvisar, probar ideas musicales y disfrutar del sonido de Game Boy.

También puedes grabar una frase corta, dejarla sonando en bucle y tocar encima. Si prefieres las teclas de un piano, la versión MIDI permite tocar mediante una interfaz ArduinoBoy compatible, incluidos acordes de tres notas por el canal MIDI 5.

![Tocando con SPHERE](SPHERE_v057_PS2_tocando.png)

## Empieza con una nota y prueba un acorde

Mantén **A** y usa **izquierda/derecha** para recorrer las notas. **Arriba/abajo** cambia la octava. No hace falta correr: con unas pocas notas ya puedes empezar una melodía.

Ahora usa **B + arriba/abajo** para elegir un acorde o arpegio y vuelve a tocar. Prueba un acorde mayor, cambia a menor y escucha la diferencia. Un acorde hace sonar varias notas juntas; un arpegio las toca en una secuencia. Al mover la nota principal puedes probar distintas progresiones de acordes con los mismos controles.

Pulsa **SELECT** brevemente para explorar otro anillo o escala. Cambia de instrumento con **B + izquierda/derecha** o pulsa **B** brevemente para probar un efecto. Echo añade repeticiones y Slide desliza la altura del sonido. Una frase sencilla puede cambiar mucho al tocarla con otro timbre.

## Algunas cosas que puedes probar

- **Jugar con acordes:** toca una melodía corta y pruébala con acordes mayores, menores o suspendidos.
- **Explorar arpegios:** mantén una nota, escucha el patrón y cambia la nota principal o la octava.
- **Crear un bucle:** mantén START para empezar a grabar, toca una frase y pulsa START brevemente para terminar. Otra pulsación corta la reproduce; mantén START de nuevo para añadir una capa.
- **Crear tus propios sonidos:** combina instrumento, acorde y efecto; mantén SELECT mientras suena para capturar un timbre personalizado.
- **Tocar con un teclado MIDI:** usa CH5 POLY para tocar hasta tres notas a la vez mediante un ArduinoBoy compatible en modo mGB.

El looper y lo que tocas en directo comparten los canales de sonido de Game Boy. Una parte sencilla puede dejar más espacio para la siguiente.

## Descargas

| ROM | Uso |
| --- | --- |
| [SPHERE v057](SPHERE_v057_PS2.gb) | Empieza por esta para tocar con los botones de la consola. También incluye PS/2, MIDI e infrarrojos en Game Boy Color. |
| [MIDI CH5](SPHERE_v057_MIDI_CH5.gb) | Variante posterior identificada como MIDI canal 5. |
| [MIDI CH5 POLY](SPHERE_v057_MIDI_CH5_POLY.gb) | Para tocar con teclado MIDI: entrada MIDI desde el arranque, canal 5 y hasta tres notas simultáneas. |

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

Capturas de las ROM en PyBoy, ampliadas 4× sin suavizado.

| v057 | MIDI CH5 POLY |
| --- | --- |
| ![v057](SPHERE_v057_PS2.png) | ![MIDI POLY](SPHERE_v057_MIDI_CH5_POLY.png) |

## Sobre esta versión

Las descargas incluyen las ROM listas para usar. No se incluye el código fuente. El PDF original explica v057; la [guía MIDI](MIDI.es.md) detalla las diferencias de CH5 POLY.

## Créditos

Un proyecto de **David Antúnez (FokinoPelvis)**. En los [créditos y referencias](CREDITS.es.md) encontrarás ArduinoBoy, mGB y los detalles de esta edición.
