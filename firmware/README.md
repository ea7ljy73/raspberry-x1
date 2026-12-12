<a id="es"></a>
# Firmware X1 GRX

**Español** · [English](#english)

Versiones compiladas del firmware X1 GRX (`.uf2`) para la HamGeek Raspberry X1.

> ⚠️ **Pre-release.** La versión 0.1.0 es una versión de pruebas y puede tener fallos. Se ofrece
> **«tal cual», sin garantía de ningún tipo**. **Ni el autor ni el proyecto se hacen responsables de
> ningún daño** que pueda causar el firmware, directo o indirecto: al equipo, a la antena, a otros
> equipos, a personas, ni de pérdidas de datos o de configuración. Si la instalas, lo haces bajo tu
> exclusiva responsabilidad.

## Versiones

| Versión | Fecha | Fichero | Estado |
| --- | --- | --- | --- |
| 0.1.0 | 2026-12-12 | [`X1-GRX-0.1.0-prerelease.uf2`](X1-GRX-0.1.0-prerelease.uf2) | **Pre-release**, solo recepción |

SHA-256 de `X1-GRX-0.1.0-prerelease.uf2`:
`08f4fa82444cc8efca03667c21bfb91d9b5651acd83828021764182a0e1a0e6f`

## Novedades de la 0.1.0

Primera versión publicada.

- **Solo recepción.** La transmisión está bloqueada en el propio firmware y no se puede activar. En
  el menú, «Etapa TX instalada» aparece como BLOQUEADA y en «Acerca de» pone «TX BLOQ.». Los envíos
  de CW y los QSO de FT8 se muestran simulados («TX SIM»).
- **Modos:** LSB, USB, CW, AM, FM, digital (DGL/DGU) y FT8.
- **Espectro y cascada** con ancho de 15,6 a 1 kHz, centrados en el dial.
- **Audio:** AGC de tres velocidades, supresor de ruido (NB), reductor de ruido (NR) y notch
  automático.
- **CW:** decodificador en pantalla, pantalla de QSO con macros y entrenador de CW.
- **FT8:** monitor con hora UTC y país de cada estación; QSO automático o manual (simulado).
- **Libro de guardia** en la radio, exportable en ADIF por USB.
- **Pantallas en español o inglés.**

Problemas conocidos: véase el [manual](../docs/MANUAL.md#8-problemas-conocidos-010).

## Cómo meterlo en la radio

Necesitas un ordenador (Windows, macOS o Linux) y un cable USB **de datos** (los que solo cargan no
sirven). No hace falta instalar ningún programa.

1. **Descarga** [`X1-GRX-0.1.0-prerelease.uf2`](X1-GRX-0.1.0-prerelease.uf2). En GitHub, abre el
   fichero y pulsa el botón de descarga («Download raw file»).
2. **Pon la radio en modo BOOTSEL:**
   - **Primera vez (desde el firmware de fábrica):** con la radio desconectada, mantén pulsado el
     botón **BOOTSEL** de la Pico 2 que va dentro de la radio y, sin soltarlo, conecta el USB al
     ordenador. Suelta el botón cuando aparezca una unidad llamada **`RP2350`**, como si fuera un
     pendrive.
   - **Si ya tienes X1 GRX:** no hace falta abrir la caja. Con la radio conectada por USB, envía
     `@BOOTSEL` por el puerto serie. En Linux: `echo @BOOTSEL > /dev/ttyACM0`. En Windows: con el
     «Monitor serie» del Arduino IDE, eligiendo terminar las líneas con «Nueva línea».
3. **Copia** el fichero `.uf2` en la unidad `RP2350`, arrastrándolo como cualquier otro fichero. La
   unidad desaparece sola y la radio se reinicia con el firmware nuevo. Si el sistema avisa de que
   la unidad se ha quitado sin expulsarla, no pasa nada.
4. **Comprueba** que arranca con la pantalla de X1 GRX. La primera vez aparece «Config. por
   defecto»: es normal. En **Menú → Acerca de** debe poner `v0.1.0` y «TX BLOQ.».
5. **Configura** tu indicativo y tu locator en el menú, y el idioma en **Menú → Idioma / Language**.

Si no aparece la unidad `RP2350`: prueba otro cable USB u otro puerto, y asegúrate de mantener
pulsado BOOTSEL **antes** de conectar el cable.

### Volver al firmware de fábrica

Repite los pasos con los ficheros originales del fabricante: primero `EEPROM_CLEAR_BOOT` y después
su firmware.

### Uso

Mandos, menú, CW, FT8 y libro de guardia: [manual de uso](../docs/MANUAL.md).

## Licencia

© 2026 EA7LJY, todos los derechos reservados. Puedes usar y copiar el firmware gratis; no puedes
modificarlo ni venderlo. Las licencias de los componentes de terceros que incluye van en
[`licencias/`](licencias/); véase también [`../NOTICE.md`](../NOTICE.md).

---

<a id="english"></a>
# X1 GRX firmware

[Español](#es) · **English**

Compiled X1 GRX firmware releases (`.uf2`) for the HamGeek Raspberry X1.

> ⚠️ **Pre-release.** Version 0.1.0 is a test version and may have bugs. It is provided **"as is",
> without warranty of any kind**. **Neither the author nor the project accepts any liability for
> damage** the firmware may cause, direct or indirect: to the radio, the antenna, other equipment or
> people, or for lost data or settings. If you install it, you do so entirely at your own risk.

## Releases

| Version | Date | File | Status |
| --- | --- | --- | --- |
| 0.1.0 | 2026-12-12 | [`X1-GRX-0.1.0-prerelease.uf2`](X1-GRX-0.1.0-prerelease.uf2) | **Pre-release**, receive only |

SHA-256 of `X1-GRX-0.1.0-prerelease.uf2`:
`08f4fa82444cc8efca03667c21bfb91d9b5651acd83828021764182a0e1a0e6f`

## What's in 0.1.0

First published version.

- **Receive only.** Transmit is locked in the firmware itself and cannot be turned on. In the menu,
  "TX stage installed" shows LOCKED, and About shows "TX LOCKED". CW sending and FT8 QSOs are shown
  as simulated ("TX SIM").
- **Modes:** LSB, USB, CW, AM, FM, digital (DGL/DGU) and FT8.
- **Spectrum and waterfall**, span from 15.6 down to 1 kHz, centred on the dial.
- **Audio:** three-speed AGC, noise blanker (NB), noise reduction (NR) and auto notch.
- **CW:** on-screen decoder, QSO screen with macros, and CW trainer.
- **FT8:** monitor with UTC time and each station's country; automatic or manual QSO (simulated).
- **Logbook** in the radio, exported as ADIF over USB.
- **Screens in Spanish or English.**

Known issues: see the [manual](../docs/MANUAL.md#8-known-issues-010).

## How to install it on the radio

You need a computer (Windows, macOS or Linux) and a USB **data** cable (charge-only cables do not
work). No software needs to be installed.

1. **Download** [`X1-GRX-0.1.0-prerelease.uf2`](X1-GRX-0.1.0-prerelease.uf2). On GitHub, open the
   file and press the download button ("Download raw file").
2. **Put the radio in BOOTSEL mode:**
   - **First time (from the factory firmware):** with the radio unplugged, hold the **BOOTSEL**
     button of the Pico 2 inside the radio and, still holding it, plug the USB cable into the
     computer. Release the button when a drive named **`RP2350`** appears, like a USB stick.
   - **If X1 GRX is already installed:** no need to open the case. With the radio connected over
     USB, send `@BOOTSEL` over the serial port. On Linux: `echo @BOOTSEL > /dev/ttyACM0`. On Windows:
     with the Arduino IDE "Serial Monitor", set to end lines with "New Line".
3. **Copy** the `.uf2` file onto the `RP2350` drive, dragging it like any other file. The drive
   disappears on its own and the radio restarts with the new firmware. If the system warns that the
   drive was removed without being ejected, that is fine.
4. **Check** that it starts with the X1 GRX screen. The first time it shows "Default settings": that
   is normal. **Menu → About** must show `v0.1.0` and "TX LOCKED".
5. **Set** your callsign and locator in the menu, and the language in **Menu → Idioma / Language**.

If the `RP2350` drive does not appear: try another USB cable or port, and make sure you hold BOOTSEL
**before** plugging in the cable.

### Going back to the factory firmware

Repeat the steps with the manufacturer's original files: `EEPROM_CLEAR_BOOT` first, then their
firmware.

### Using it

Controls, menu, CW, FT8 and logbook: [user manual](../docs/MANUAL.md#english).

## Licence

© 2026 EA7LJY, all rights reserved. You may use and copy the firmware free of charge; you may not
modify or sell it. The licences of the third-party components it includes are in
[`licencias/`](licencias/); see also [`../NOTICE.md`](../NOTICE.md).
