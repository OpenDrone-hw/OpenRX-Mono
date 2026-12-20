# OpenRX Mono

Open-source dual-band ExpressLRS receiver. An ESP32-C3 controls one LR1121;
2.4 GHz and sub-GHz RF paths share one U.FL antenna through an RF switch. A
separate ceramic antenna serves the ESP32-C3 Wi-Fi interface.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

## Architecture

The ESP32-C3 (U1) runs ExpressLRS, communicates over UART0/CRSF, and drives the
WS2812B status LED (D1). It controls the LR1121 (U3) over SPI. At 2.4 GHz,
`RFIO_HF` passes through FL1, the RFX2401C PA/LNA (U4), and SKY13373 switch (U5)
to U.FL J1. Sub-GHz transmit uses the LR1121 high-power output through T1 and
U5; receive returns through U5 and T1 to `RFI_P/N_LF`. T1's low-power TX port is
unused. LR1121 DIO5/DIO6 drive U4 RXEN/TXEN and DIO7/DIO8 drive U5 V1/V2.

## Power

```text
5V pad (TP3)
└── TLV75533PDQNR (U2), 3.3 V
    ├── ESP32-C3 (U1) and status LED (D1)
    ├── LR1121 (U3) and 32 MHz TCXO (OSC1)
    └── RFX2401C (U4) and SKY13373 (U5)
```

## Key parts

| Function | Ref | Part | LCSC | Note |
|---|---|---|---|---|
| MCU | U1 | ESP32-C3 | | QFN-32 |
| 3.3 V LDO | U2 | TLV75533PDQNR | C2861882 | 500 mA |
| Dual-band radio | U3 | LR1121IMLTRT | C7498014 | |
| 2.4 GHz PA/LNA | U4 | RFX2401C | C19213 | |
| RF switch | U5 | SKY13373-460LF | C150853 | Shared antenna |
| Sub-GHz IPD | T1 | 0900PC16J0042001E | C19842466 | |
| 2.4 GHz filter | FL1 | 2450FM07D0034T | C2651081 | |
| ELRS connector | J1 | U.FL-R-SMT-1(80) | C88374 | |
| Wi-Fi antenna | AE1 | 2450AT18A100E | C89334 | ESP32-C3 only |
| Radio TCXO | OSC1 | OW7EL89CENUYO3YLC-32M | C22381772 | 32 MHz, YXC YSO510TP clipped sine; pin 1 not connected |
| MCU crystal | X1 | CJ17-400001010B20 | C2875272 | 40 MHz |
| Status LED | D1 | XL-1010RGBC-WS2812B | C5349953 | |

## Connectors and I/O

| Pad | Net | ESP32-C3 | Function |
|---|---|---|---|
| RX (TP1) | U0RXD | GPIO20 | CRSF telemetry from the controller |
| TX (TP2) | U0TXD | GPIO21 | CRSF channel data to the controller |
| 5V (TP3) | +5V | - | Supply input |
| GND (TP4) | GND | - | Ground |
| BOOT (TP5) | BOOT | GPIO9 | UART download mode when held low at power-up |

Radio SPI uses GPIO6/4/5 for SCK/MOSI/MISO and GPIO7 for NSS (LR1121 DIO1).
Reset and BUSY use GPIO2 and GPIO3. The interrupt on GPIO1 is LR1121 DIO9,
called `radio_dio1` in the ExpressLRS layout.
The RGB status LED is GPIO8 in GRB order.

## Layout rules

Preserve both controlled-impedance RF paths, the ground-via fences around the
front end, and the Wi-Fi antenna keepout. Keep the LR1121, IPD, PA/LNA, RF
switch and U.FL interconnects short; do not disturb the exposed-pad via arrays.

## Firmware

ExpressLRS target `opendrone.rx_dual.mono` (firmware
`Unified_ESP32C3_LR1121_RX`, platform `esp32-c3`, minimum version 4.1.0): the
`Generic C3 LR1121` layout with the board's RF switch table. Upload methods are
UART, Wi-Fi and Betaflight passthrough. The definition lives in
[OpenDrone-hw/OpenRX
`firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware), the
one source for all OpenRX boards; this repository keeps no copy.

The standard layout lists LR1121 settings of 12, 16, 19 and 22 dBm for
sub-GHz and -12, -9, -6 and -2 dBm for 2.4 GHz.

The [EU target](https://github.com/OpenDrone-hw/OpenRX/blob/main/firmware/targets-incutec.json)
(`mono_eu`, Incutec releases only) uses 12 dBm at 868 MHz and -17 dBm
at 2.4 GHz. The RFX2401C amplifies the 2.4 GHz signal. The conducted power
targets at J1 are 10 dBm and 5 dBm respectively.
The EU build uses `Regulatory_Domain_EU_CE_2400` and `eu_868`.

## Repo

| | |
|---|---|
| Maintainer | @bastian2001 |
| KiCad project | `hardware/OpenRX-Mono.kicad_pro` |
| Root schematic | `hardware/OpenRX-Mono.kicad_sch`; radio/core sheet `hardware/esp32c3_lr1121_mono.kicad_sch` |
| Board | `hardware/OpenRX-Mono.kicad_pcb`, 6 layers, 1.0 mm |
| Local library | `hardware/lib.pretty/` and `hardware/lib.3dshapes/`, nickname `OpenRX-Shared` retained by the design; `shared/libs/OpenRX-Shared.3dshapes` is a compatibility link for embedded legacy model paths |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Design rules | `hardware/OpenRX-Mono.kicad_dru` |
| Board setup | 0.09 mm clearance and track, via 0.35 on 0.20 drill |
| Firmware target | [OpenDrone-hw/OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) |

## Parts and datasheets

- **Per-repository part index:** `hardware/OpenRX-Mono.kicad_sch` and its
  listed sub-sheet are authoritative for what this board fits. Export the
  netlist with the command below when a script-readable board index is needed;
  do not maintain a second hand-written BOM.
- **Proven shared parts:**
  `hardware/KiCad-Library/PARTS-USED.md` is the catalogue index. Its `Boards`
  column identifies every repository using each LCSC part; filter it for
  `OpenRX-Mono` to get this repository's proven shared-part view.
- **Local-only parts:** inspect `hardware/lib.pretty/` and
  `hardware/lib.3dshapes/`, then verify supplier fields in the board
  schematic. Do not duplicate a shared part or datasheet.

## Environment

```sh
kicad-cli sch erc hardware/OpenRX-Mono.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRX-Mono.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRX-Mono.net hardware/OpenRX-Mono.kicad_sch
```

This board has no board-specific scripts; any it gets go in a `tools` folder under `hardware`.

## Rules

The [Board rules](#board-rules) at the end of this file apply, a CI-checked copy of the [hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules) section. Only what differs for this board is listed here.

## Revisions

| Rev | Date | Change |
|---|---|---|
| rev2.3 | 2026-12-20 | Left OSC1 pin 1 (NC) floating instead of on GND. Outline 10.6 x 17.6 mm: 0.3 mm added on the top, left and right edges, the castellated edge unchanged. Removed footprint silkscreen except the D1 and OSC1 pin-1 dots. |
| rev2.2 | 2026-09-15 | Added LCSC fields for placed parts. The PCB title block reads `rev2`. |
| rev2.1 | 2026-08-14 | Fab set re-exported. Updated renders and schematic PDF. |
| rev2 | 2026-08-12 | Updated the RFX2401C and SKY13373 3D models. |
| rev1 | 2026-03-23 | First released OpenRX Mono design. |

## By task

- Render the board for the README: `$KPY <hardware-tooling>/hardware/kicad/render_board.py hardware/OpenRX-Mono.kicad_pcb --outdir images`, KiCad closed.

## Board rules

The same in every board repository, checked in CI. Edit only in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#board-rules).

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first (`PARTS-USED.md`), else import into `hardware/lib` with
  `<hardware-tooling>/hardware/kicad/import_part.py`, never raw `easyeda2kicad` output. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.
`<hardware-tooling>` is a checkout of Incutec hardware tooling.
Full guide: [CONTRIBUTING](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md).
