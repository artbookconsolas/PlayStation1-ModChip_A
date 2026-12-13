# PlayStation 1 ModChip (A)

Este repositorio reúne los **puntos de soldadura** y esquemas de instalación para modchips basados en el **PIC12C508/PIC12F508** en PlayStation 1 Fat y Slim, organizados por modelo de placa (PU-8, PU-20, PU-22, PU-23, PM-41 y PM-41(2)). El firmware, la explicación técnica y la PCB están al final.

[![Última versión](https://img.shields.io/github/v/release/artbookconsolas/PlayStation1-ModChip_A?label=release&color=2ea44f)](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest)
![Microcontrolador](https://img.shields.io/badge/MCU-PIC12F508-00599C)
![Consolas](https://img.shields.io/badge/PS1-Fat%20%7C%20Slim-6f42c1)

> [!TIP]
> Si ya sabes qué chip quieres instalar, ve directo a la [tabla de puntos de soldadura](#puntos-de-soldadura-por-placa).

## Índice

- [Puntos de soldadura por placa](#puntos-de-soldadura-por-placa)
- [Antes de soldar](#antes-de-soldar)
  - [El láser](#el-láser)
  - [Consolas japonesas (NTSC-J)](#consolas-japonesas-ntsc-j)
  - [Color en juegos de otra región](#color-en-juegos-de-otra-región)
- [Buenas prácticas de instalación](#buenas-prácticas-de-instalación)
- [Chips, firmware y PCB](#chips-firmware-y-pcb)
  - [Chips disponibles](#chips-disponibles)
  - [¿Qué es un modchip y cómo funciona?](#qué-es-un-modchip-y-cómo-funciona)
  - [PCB, fabricación y programación](#pcb-fabricación-y-programación)
- [Créditos](#créditos)
- [Aviso](#aviso)

## Puntos de soldadura por placa

El modelo de placa aparece serigrafiado en la propia PCB (por ejemplo, `PU-20` o `PM-41`). Busca el tuyo en la tabla y abre el esquema correspondiente.

**Recomendación rápida:**

- **MM3:** opción recomendada para PU-20, PU-22, PU-23 y para PM-41/PM-41(2) NTSC.
- **Mayumi V4:** misma instalación que el MM3, más la conexión del PIN 2.
- **OneChip:** solo para PM-41 y PM-41(2) de región PAL.
- **Stealth 2.8a:** para PU-7 y PU-8. Para uso permanente, se recomienda PsNee.

| Placa | MM3 | Mayumi V4 | OneChip (solo PAL) | Stealth 2.8a |
| --- | :---: | :---: | :---: | :---: |
| **PU-8** | — | — | — | [Ver](./Esquemas/Stealth-2.8a/PU-8.jpg) |
| **PU-20** | [Ver](./Esquemas/MM3/PU-20-MM3.jpg) | [Ver](./Esquemas/Mayumi-V4/PU-20-Mayumi.jpg) | — | — |
| **PU-22** | [Ver](./Esquemas/MM3/PU-22-MM3.jpg) | [Ver](./Esquemas/Mayumi-V4/PU-22-Mayumi.jpg) | — | — |
| **PU-23** | [Ver](./Esquemas/MM3/PU-23-MM3.jpg) | [Ver](./Esquemas/Mayumi-V4/PU-23-Mayumi.jpg) | — | — |
| **PM-41** | [Ver](./Esquemas/MM3/PM-41-MM3.jpg) | [Ver](./Esquemas/Mayumi-V4/PM-41-Mayumi.jpg) | [Ver](./Esquemas/OneChip/PM-41-OneChip.jpg) | — |
| **PM-41(2)** | [Ver](./Esquemas/MM3/PM-41-2-MM3.jpg) | [Ver](./Esquemas/Mayumi-V4/PM-41-2-Mayumi.jpg) | [Ver](./Esquemas/OneChip/PM-41-2-OneChip.jpg) | — |

> Un guion (—) indica que no hay esquema en este repositorio, no necesariamente que el chip sea incompatible con esa placa.

> [!NOTE]
> Para las placas **PU-7, PU-8 y PU-18** recomiendo instalar **PsNee**. Está cubierto en [PlayStation 1 ModChip (B)](https://github.com/artbookconsolas/PlayStation1-ModChip_B). El esquema de Stealth 2.8a para PU-8 se incluye como referencia.

**Carpetas de esquemas:** [MM3](./Esquemas/MM3/) · [Mayumi V4](./Esquemas/Mayumi-V4/) · [OneChip](./Esquemas/OneChip/) · [Stealth 2.8a](./Esquemas/Stealth-2.8a/)

## Antes de soldar

### El láser

El modchip no da vida a un lector gastado. Si la consola ya tiene problemas para leer originales, conviene revisar o sustituir el láser antes de instalar el chip; de lo contrario, los discos grabados serán todavía más difíciles de leer.

### Consolas japonesas (NTSC-J)

A partir de la serie **SCPH-3000**, las consolas japonesas añaden un bloqueo de región directamente en la BIOS, además de la verificación del lector. Si instalas este modchip en una consola japonesa:

- ✅ Podrás jugar copias de seguridad de juegos japoneses sin problemas.
- ❌ **No podrás arrancar juegos americanos (NTSC-U) ni europeos (PAL) directamente.** El chip engaña al lector, pero la BIOS detecta que el juego no es de su región y bloquea el arranque.

Para jugar títulos de otras regiones en una consola japonesa con modchip necesitarás un disco de arranque (como *Import Player*), usar *FreePSXBoot* con un juego japonés original o sustituir el chip BIOS de la consola.

### Color en juegos de otra región

El modchip permite saltar el bloqueo del CD y arrancar un juego europeo (PAL) en una consola americana (NTSC), o viceversa, pero **no modifica el hardware de vídeo**. El oscilador que genera la subportadora de color está fijado a la frecuencia de la región nativa de la consola.

Si fuerzas el arranque de un juego europeo (50 Hz) en una consola americana (60 Hz) —o al contrario—, el codificador de vídeo no consigue sincronizar la frecuencia cromática correcta. El resultado con vídeo compuesto (los clásicos RCA amarillo, blanco y rojo) o S-Video es una imagen **en blanco y negro** o **rodando verticalmente**.

**Soluciones:**

- **Cable RGB/SCART:** evita la codificación de color y suele ser la opción más sencilla si tu televisor lo admite. El juego seguirá corriendo a la velocidad de su región (50 o 60 Hz).
- **DFO/MFO (avanzado):** instalar un mod adicional conocido como **DFO** (*Dual Frequency Oscillator*) o **MFO**. Implica desoldar el oscilador original de la placa y sustituirlo por una pequeña placa que cambia la frecuencia según la región del juego insertado.

## Buenas prácticas de instalación

- Desconecta la consola de la corriente y espera unos minutos antes de soldar.
- Usa una punta fina, flux y estaño de calidad; los pads son pequeños.
- Mantén los cables cortos y fija la PCB con cinta de kapton o termorretráctil para evitar cortocircuitos.
- Comprueba con un multímetro que no haya cortos entre alimentación y masa antes de encender.
- Prueba la consola antes de cerrarla y verifica que el lector siga leyendo originales.
- Si algo no funciona, revisa primero las soldaduras y la orientación del chip antes de tocar el código.

## Chips, firmware y PCB

### Chips disponibles

Recopilación de códigos originales diseñados para el **PIC12C508**; el **PIC12F508** también sirve, ya que es la versión con memoria flash. Los archivos `.hex` listos para programar están en [Releases](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest).

| Chip | Placas recomendadas | Detalles | Descarga |
| --- | --- | --- | --- |
| **MM3** | PU-20, PU-22, PU-23 (cualquier región)<br>PM-41, PM-41(2) (NTSC) | No utiliza el PIN 2 del chip. Es la opción recomendada. | [`.7z`](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest/download/Modchip.MM3.PS1.12C508A.7z) |
| **Mayumi V4** | Mismos modelos que el MM3 | Usa la misma instalación base del MM3, más la conexión del PIN 2 (reloj). | [`.7z`](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest/download/Modchip.MayumiV4.PS1.12C508A.7z) |
| **OneChip** | PM-41 y PM-41(2) | Diseñado **solo** para placas europeas (PAL). | [`.7z`](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest/download/Modchip.OneChip.12C508.7z) |
| **Stealth 2.8a** | PU-7 a PU-8 | Código clásico. Lo he usado para probar su funcionamiento, pero no para dejarlo instalado de forma permanente. | [`.7z`](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest/download/Modchip.Stealth.2.8a.7z) |

> *Crédito y agradecimientos a los creadores originales de estos códigos.*

### ¿Qué es un modchip y cómo funciona?

Los modchips de PS1 permiten leer juegos de cualquier región (originales y copias de seguridad) y arrancar copias de seguridad de discos que ya posees. No hacen nada más: no mejoran la imagen, no aceleran la consola ni añaden funciones.

#### La protección regional

La consola comprueba al arrancar un código regional grabado físicamente en la pista del disco original (conocido como *wobble groove*). Las grabadoras de CD convencionales no pueden replicar esa pista física.

| Código | Región |
| --- | --- |
| **SCEA** | América (NTSC-U) |
| **SCEE** | Europa (PAL) |
| **SCEI** | Japón (NTSC-J) |

Los chips programados en el PIC (como el MM3 o el Mayumi V4) se conectan directamente al **Mechacon**, el controlador del lector de CD. Durante la comprobación de arranque, el PIC inyecta repetidamente el código de la región correspondiente; la consola lo interpreta como la pista física de un disco original y permite el arranque del juego o de la copia de seguridad.

#### La segunda comprobación

En los primeros chips la inyección era continua. Algunos juegos —*Spyro*, *Dino Crisis*, *MediEvil 2*— incluyen una segunda comprobación antipiratería: si el chip sigue inyectando datos, aparece la pantalla **"SOFTWARE TERMINATED"** (fondo negro con un símbolo rojo en el centro). Los códigos *stealth* incluidos aquí detectan el inicio del juego y **apagan el chip** para superar esa comprobación.

> [!NOTE]
> Como experiencia personal, he visto que un chip antiguo no-stealth puede provocar "SOFTWARE TERMINATED" incluso con una consola y un juego originales de la misma región, porque el chip sigue inyectando el código durante el juego.

### PCB, fabricación y programación

<p align="center">
  <img src="PCB/PCB-A-3-Placas.jpg" alt="Tres placas PCB del ModChip A para PlayStation 1" width="800">
</p>

La PCB está pensada para montar el **PIC12F508 en encapsulado SOIC-8** e incluye espacio para su condensador de desacoplo de **100 nF (0.1 µF)**.

- **Gerber:** [PS1.ModChip.A.100526.zip](https://github.com/artbookconsolas/PlayStation1-ModChip_A/releases/latest/download/PS1.ModChip.A.100526.zip)
- **Fotos:** [frente](./PCB/PCB-A-Frente.jpg) · [reverso](./PCB/PCB-A-Reverso.jpg) · [3 placas](./PCB/PCB-A-3-Placas.jpg)
- **Programación:** descarga el `.7z` del chip elegido, extrae el `.hex` y graba el PIC12F508 (o PIC12C508) con tu programador habitual.

## Créditos

- [Quade](https://quade.co/ps1-modchip-guide/) por la documentación y recopilación de la mayoría de los esquemas.
- [fatcat.co](https://www.fatcat.co.nz/psx/install/102/ONEchip8.html) por la instalación de OneChip en las PM-41 PAL.
- [Consoles Unleashed](https://www.consolesunleashed.com/guides/sony-playstation-stealth-2-8a-modchip-install-guide/?v=7885444af42e) por la guía de instalación de Stealth 2.8a en las PU-8.
- A los autores originales de los códigos MM3, Mayumi V4, OneChip y Stealth 2.8a.

## Aviso

Este proyecto se distribuye con fines educativos y de preservación. Modificar una consola anula su garantía y conlleva riesgo de dañarla; realiza las modificaciones bajo tu responsabilidad. Utiliza copias de seguridad solo de discos que poseas legalmente y respeta la legislación de tu país.

¿Encontraste un error en un esquema o quieres añadir una placa? Abre un *issue* o envía un *pull request*.
