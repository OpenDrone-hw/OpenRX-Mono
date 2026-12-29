# OpenRX Mono

Open-source dual-band ExpressLRS receiver. An ESP32-C3 controls one LR1121;
2.4 GHz and sub-GHz RF paths share one U.FL antenna through an RF switch. A
separate ceramic antenna serves the ESP32-C3 Wi-Fi interface.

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

Preserve both controlled-impedance RF paths and the ground-via fences around
the front end. Keep the LR1121, IPD, PA/LNA, RF
switch and U.FL interconnects short; do not disturb the exposed-pad via arrays.

## Firmware

ExpressLRS. Version, target and how to update: [README](README.md#firmware), the
one place. The target file is in
[OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware): the
upstream layout `Generic C3 LR1121`, with pins and power, and the RF switch table
of this receiver. Regions: [README](README.md#specifications).

## Repo

| | |
|---|---|
| Maintainer | @bastian2001 |
| KiCad project | `hardware/OpenRX-Mono.kicad_pro` |
| Root schematic | `hardware/OpenRX-Mono.kicad_sch`; radio/core sheet `hardware/esp32c3_lr1121_mono.kicad_sch` |
| Board | `hardware/OpenRX-Mono.kicad_pcb` |
| Local library | `hardware/lib.pretty/` and `hardware/lib.3dshapes/`, nickname `OpenRX-Shared`; `shared/libs/` keeps old model paths working |
| Shared library | `hardware/KiCad-Library/`, submodule of [OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library), nickname `OpenDrone`; exact component datasheets resolve through the project text variable `OPENDRONE_LIB` |
| Design rules | `hardware/OpenRX-Mono.kicad_dru` |
| Firmware target | [OpenDrone-hw/OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) |

## Environment

```sh
kicad-cli sch erc hardware/OpenRX-Mono.kicad_sch
kicad-cli pcb drc --schematic-parity --refill-zones hardware/OpenRX-Mono.kicad_pcb
kicad-cli sch export netlist --format kicadsexpr -o /tmp/OpenRX-Mono.net hardware/OpenRX-Mono.kicad_sch
```

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.

## Revisions

Per revision, with what changed: [releases](https://github.com/OpenDrone-hw/OpenRX-Mono/releases).
