# OpenRX Mono

Open-source dual-band (868/915 MHz and 2.4 GHz) ExpressLRS radio control receiver
module with telemetry, for any radio-controlled build: cars, boats, robots and
aircraft. OpenRX Mono uses an ESP32-C3 and one LR1121 with a 2.4 GHz PA/LNA,
sub-GHz matching network and a shared U.FL antenna interface.
Over [CRSF](https://www.expresslrs.org/quick-start/receivers/wiring-up/), the
receiver sends channel data to the controller on TX and receives telemetry on RX.

<p>
<img src="images/front.png" width="400" alt="OpenRX Mono front" />
<img src="images/back.png" width="400" alt="OpenRX Mono back" />
</p>

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenRX-Mono.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)
[![Shop](https://img.shields.io/badge/shop-opendrone.be-ffb700)](https://opendrone.be/products/openrx?Model=Mono)
[![Discord](https://img.shields.io/badge/Discord-%23receivers-5865F2?logo=discord&logoColor=white)](https://discord.com/channels/1494019459822653512/1494758332903456969)
[![Video](https://img.shields.io/badge/YouTube-How%20ExpressLRS%20Receivers%20Work-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ssmQkRkXE84)
[![OSHWA](https://img.shields.io/badge/OSHWA-BE000032-0099b0)](https://certification.oshwa.org/be000032.html)

## Specifications

| | |
|---|---|
| Band | 2.4 GHz and sub-GHz |
| Radio | LR1121 |
| Antenna | U.FL (ELRS), ceramic (Wi-Fi) |
| Telemetry power | Up to 22 dBm LR1121 sub-GHz setting |
| Protocol | CRSF |
| MCU | ESP32-C3 |
| Input | 5 V pad |
| Firmware | ExpressLRS |
| Flashing | Betaflight passthrough or UART |
| Dimensions | 10.6 x 17.6 mm |
| PCB | 6-layer, 1.0 mm |

One firmware target serves every region. Choose the region when you flash
ExpressLRS:

| Region | 2.4 GHz | 900 MHz band |
|---|---|---|
| EU | LBT (`Regulatory_Domain_EU_CE_2400`) | EU868 |
| US | ISM (`Regulatory_Domain_ISM_2400`) | FCC915 |

The RFX2401C amplifies the 2.4 GHz signal before it reaches the U.FL connector.

Receiver and transmitter must run the same major version of ExpressLRS: 4.x does
not connect to 3.x ([ExpressLRS](https://www.expresslrs.org/faq/)).

## Firmware

| | |
|---|---|
| Firmware | [ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) |
| Ships with | [4.1.0](https://github.com/ExpressLRS/ExpressLRS/releases/tag/4.1.0) |
| Newest tested | 4.1.0 |
| Official release | None yet. [ExpressLRS does not list the receiver](https://github.com/ExpressLRS/Targets/pull/280) |
| Our target file | [targets.json](https://github.com/OpenDrone-hw/OpenRX/blob/main/firmware/targets.json), target `opendrone.rx_dual.mono` |

The receiver comes flashed, you don't have to update to fly. ExpressLRS
Configurator can't update it, because ExpressLRS does not list it yet. If you
build ExpressLRS yourself, add our target file to its list
[like this](https://github.com/OpenDrone-hw/OpenRX/blob/main/AGENTS.md#expresslrs-targets).

## Design files

- [KiCad source](hardware/)
- [Latest release](https://github.com/OpenDrone-hw/OpenRX-Mono/releases/latest), with schematic PDF and STEP model
- [ExpressLRS target](AGENTS.md#firmware)
- [Pinout](AGENTS.md#connectors-and-io) and [parts](AGENTS.md#key-parts)

## In the line

What pairs with what, and what is available:
[opendrone.be](https://opendrone.be).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE).
