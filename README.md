<a id="es"></a>
# X1 GRX — firmware para la Raspberry X1

**Español** · [English](#english)

Firmware alternativo para el receptor SDR de HF **HamGeek Raspberry X1** (80–10 m, RP2350), y una
guía para añadirle la etapa de transmisión.

**Autor:** EA7LJY — [@ea7ljy73](https://github.com/ea7ljy73)

> **Versión actual: [0.1.0 (pre-release)](firmware/)** — solo recepción, con la transmisión
> bloqueada. Es una versión de pruebas y puede tener fallos. Se ofrece «tal cual» y **el autor no se
> hace responsable de ningún daño** que pueda causar. Lee el [aviso](#aviso) antes de instalarla.

<p align="center">
  <img src="docs/img/es-arranque.png" width="640" alt="Pantalla de arranque de X1 GRX">
</p>

---

## Capturas

Son capturas reales de la pantalla de 320×170 del equipo, ampliadas ×3.

| | |
| --- | --- |
| ![Pantalla principal en LSB](docs/img/es-principal.png) | ![Monitor FT8 con países](docs/img/es-ft8.png) |
| **Pantalla principal:** S-meter, frecuencia, espectro y cascada con zoom | **FT8:** decodificación continua, con el país de cada estación |
| ![CQ automático](docs/img/es-ft8-cq.png) | ![QSO automático](docs/img/es-ft8-qso.png) |
| **CQ automático:** llama y contesta solo | **QSO automático:** eliges una estación y el intercambio se completa solo |
| ![Menú](docs/img/es-menu.png) | ![Acerca de](docs/img/es-about.png) |
| **Menú** en español o inglés | **Acerca de:** versión y datos de la estación |
| ![Pantalla de QSO en CW](docs/img/es-cw-qso.png) | |
| **QSO en CW:** decodificación en pantalla (blanco, lo recibido; naranja, lo enviado) y macros CQ / LLAMA / 599 / 73 / LOG | |

## Funciones

- **Modos:** LSB, USB, CW, AM, FM, digital (DGL/DGU) y FT8.
- **Espectro y cascada:** ancho de 15,6 a 1 kHz, siempre centrados en el dial.
- **Procesado de audio:** AGC de tres velocidades, supresor de ruido (NB), reductor de ruido (NR)
  y notch automático.
- **CW:** decodificador en pantalla y pantalla propia para hacer QSO: la conversación (lo recibido
  y lo enviado), macros CQ / llamada / 599 / 73 con los indicativos ya puestos y anotación en el
  libro. **Entrenador de CW:** ejercicios para copiar de oído (letras, mixto, indicativos, palabras
  de QSO) y práctica de manipulación con las palas, con la velocidad medida. Sin transmitir.
- **FT8:** monitor con hora UTC y país de cada estación. El QSO puede ser automático (CQ o
  respuesta a una estación) o manual.
- **Libro de guardia** en la propia radio, exportable en formato ADIF por USB.
- **Estación:** indicativo y locator editables desde el menú.
- **Idioma:** pantallas en español o inglés.
- **Transmisión bloqueada** en esta versión: el firmware nunca transmite. Los envíos de CW y los
  QSO de FT8 se muestran simulados. La transmisión (con secuenciador, corte por ROE y tiempo máximo)
  se activará en una versión futura, cuando se haya probado con la etapa TX montada.

## Instalación

Descarga `X1-GRX-0.1.0-prerelease.uf2` de la carpeta [`firmware/`](firmware/) y cópialo en la
radio puesta en modo BOOTSEL. Los pasos detallados, cómo comprobar la versión y cómo volver al
firmware de fábrica están en [`firmware/README.md`](firmware/README.md).

## Manual de uso

El [**manual de uso**](docs/MANUAL.md) explica los mandos, el menú, la pantalla de QSO en CW, el
entrenador de CW, FT8 y el libro de guardia.

## Modificación TX

En [`hardware/`](hardware/) tienes:
- la guía para montar la etapa de potencia, los filtros paso bajo, el acoplador de ROE y los relés;
- la lista de compra.

## Licencia

- **Firmware X1 GRX (binario):** © 2026 EA7LJY, todos los derechos reservados. Puedes usarlo y
  copiarlo gratis, sin modificarlo ni venderlo.
- **Componentes de terceros:** el binario incluye ft8_lib (MIT), kiss_fft (BSD), TFT_eSPI, el core
  arduino-pico (LGPL-2.1) y el Pico SDK (BSD-3-Clause). Sus licencias se entregan con cada versión.
- **Documentación de hardware:** véase [`LICENSE`](LICENSE).

<a id="aviso"></a>
## ⚠️ Aviso

Proyecto independiente: **no está afiliado** a HamGeek, al diseñador de la Raspberry X1 ni a
Raspberry Pi Ltd. Las marcas pertenecen a sus titulares.

**X1 GRX es una pre-release**, una versión de pruebas que puede tener fallos. El firmware y la
documentación se ofrecen **«tal cual»**, sin garantía de ningún tipo. **Ni el autor ni el proyecto
se hacen responsables de ningún daño** que pueda causar el firmware, directo o indirecto: al equipo,
a la antena, a otros equipos, a personas, ni de pérdidas de datos o de configuración. Instalar y usar
el firmware es decisión tuya y bajo tu exclusiva responsabilidad.

**Transmitir requiere licencia de radioaficionado.** Para hacer pruebas, usa carga fantasma y
vatímetro.

---

<a id="english"></a>
# X1 GRX — firmware for the Raspberry X1

[Español](#es) · **English**

Alternative firmware for the **HamGeek Raspberry X1** HF SDR receiver (80–10 m, RP2350), and a guide
to adding the transmit stage.

**Author:** EA7LJY — [@ea7ljy73](https://github.com/ea7ljy73)

> **Current version: [0.1.0 (pre-release)](firmware/#english)** — receive only, with transmit
> locked. This is a test version and may have bugs. It is provided "as is" and **the author is not
> liable for any damage** it may cause. Read the [disclaimer](#disclaimer) before installing it.

<p align="center">
  <img src="docs/img/en-arranque.png" width="640" alt="X1 GRX boot screen">
</p>

## Screenshots

These are real captures of the radio's 320×170 display, scaled ×3.

| | |
| --- | --- |
| ![FT8 monitor](docs/img/en-ft8.png) | ![About](docs/img/en-about.png) |
| **FT8:** continuous decoding with each station's country | **About:** version and station data |
| ![CW QSO screen](docs/img/es-cw-qso.png) | |
| **CW QSO:** on-screen decoding (white received, orange sent) and CQ / call / 599 / 73 / log macros | |

See the [Spanish section](#es) for more screenshots. The whole interface is available in English:
**Menu → Idioma / Language**.

## Features

- **Modes:** LSB, USB, CW, AM, FM, digital (DGL/DGU) and FT8.
- **Spectrum and waterfall:** span from 15.6 down to 1 kHz, always centred on the dial.
- **Audio processing:** three-speed AGC, noise blanker (NB), noise reduction (NR) and auto notch.
- **CW:** on-screen decoder and a QSO screen of its own: the conversation (received and sent),
  CQ / call / 599 / 73 macros with the callsigns filled in, and logging. **CW trainer:** drills to
  copy by ear (letters, mixed, callsigns, QSO words) and paddle practice with the measured speed.
  Nothing is transmitted.
- **FT8:** monitor with UTC time and each station's country. QSOs can be automatic (calling CQ or
  answering a station) or manual.
- **Logbook** stored in the radio, exported as ADIF over USB.
- **Station:** callsign and locator, editable from the menu.
- **Language:** screens in Spanish or English.
- **Transmit locked** in this version: the firmware never transmits. CW sending and FT8 QSOs are
  shown as simulated. Transmit (with sequencer, SWR cut-off and time limit) will be enabled in a
  future version, once it has been tested with the TX stage fitted.

## Installation

Download `X1-GRX-0.1.0-prerelease.uf2` from the [`firmware/`](firmware/) folder and copy it onto
the radio in BOOTSEL mode. Step-by-step instructions, how to check the version and how to go back to
the factory firmware are in [`firmware/README.md`](firmware/README.md#english).

## User manual

The [**user manual**](docs/MANUAL.md#english) covers the controls, the menu, the CW QSO screen, the
CW trainer, FT8 and the logbook.

## TX modification

[`hardware/`](hardware/) contains:
- the guide to building the power stage, the low-pass filters, the SWR bridge and the relays;
- the shopping list.

## Licence

- **X1 GRX firmware (binary):** © 2026 EA7LJY, all rights reserved. You may use and copy it free
  of charge; you may not modify or sell it.
- **Third-party components:** the binary includes ft8_lib (MIT), kiss_fft (BSD), TFT_eSPI, the
  arduino-pico core (LGPL-2.1) and the Pico SDK (BSD-3-Clause). Their licences ship with every
  release.
- **Hardware documentation:** see [`LICENSE`](LICENSE).

<a id="disclaimer"></a>
## ⚠️ Disclaimer

This is an independent project: it is **not affiliated** with HamGeek, the Raspberry X1 designer or
Raspberry Pi Ltd. Trademarks belong to their owners.

**X1 GRX is a pre-release**, a test version that may have bugs. The firmware and the documentation
are provided **"as is"**, without warranty of any kind. **Neither the author nor the project accepts
any liability for damage** the firmware may cause, direct or indirect: to the radio, the antenna,
other equipment or people, or for lost data or settings. Installing and using the firmware is your
decision and entirely at your own risk.

**Transmitting requires an amateur radio licence.** Use a dummy load and a power meter for testing.
