# TrafficMap

An LED map of the Bay Area Caltrain line on a single PCB. The board is drawn as a
map of the Peninsula, with the 26 stations from San Francisco 4th and King down to
Tamien labelled in silkscreen and a chain of addressable RGB LEDs running along the
route. The goal is to light the LEDs to show activity along the line.

**Status: work in progress.** The hardware design (v1) is in this repo. No firmware
has been written yet, and the board has not been through a final review — see
[Known issues](#known-issues) before building anything from these files.

## Repository layout

| Path | Contents |
| --- | --- |
| `ECAD/` | KiCad 9 project: schematics and PCB layout |
| `SW/` | Firmware (empty for now) |
| `TrafficMap.ods` | Table of the 52 LED positions, marking which ones sit on a station |

## Hardware

- **Board:** 298 mm × 298 mm, 2-layer, 1.6 mm, three M5 mounting holes.
- **LEDs:** 52 × SK6812-E addressable RGB LEDs in one daisy chain, each with its
  own 100 nF decoupling capacitor. 26 of them sit on stations (circular footprint)
  and 26 sit between stations.
- **LED data:** SN74AHCT125 buffer shifting the 3.3 V data signal up to the 5 V
  the LEDs expect.
- **Power:** USB-C input with TVS over-voltage protection. The LEDs run from the
  5 V rail; a TPS63051 buck-boost converter produces 3.3 V for the logic.
- **Light sensor:** TSL25911 ambient light sensor on I²C (address `0x29`).
- **Controls:** power switch and reset button, plus a 2×5 1.27 mm SWD header.
- All passives are 0805 with hand-solder footprints.

### Schematic sheets

| Sheet | Contents |
| --- | --- |
| `TrafficMap.kicad_sch` | Top level: light sensor, level shifter, switches, debug header, mounting holes |
| `USB_POWER.kicad_sch` | USB-C connector, protection, 3.3 V buck-boost |
| `ESP32.kicad_sch` | ESP32-C3-WROOM-02 module with two push buttons |
| `LEDS.kicad_sch` | The 52-LED chain |

### Stations

North to south: San Francisco 4th and King, 22nd Street, Bayshore, South San
Francisco, San Bruno, Millbrae, Burlingame, San Mateo, Hayward Park, Hillsdale,
Belmont, San Carlos, Redwood City, Atherton, Menlo Park, Palo Alto, Stanford,
Cal Ave, San Antonio, Mountain View, Sunnyvale, Lawrence, Santa Clara,
College Park, San Jose, Tamien.

## Known issues

- **The schematic and PCB are out of sync.** The design is partway through a move
  from a Nordic radio (MDBT50Q nRF52840 module plus an nRF7002 Wi-Fi module) to an
  ESP32-C3-WROOM-02. The schematic has the new ESP32 sheet, but the PCB layout
  still carries the Nordic modules and has no ESP32 footprint. The PCB needs
  updating from the schematic before it can be fabricated.
- No fabrication outputs (Gerbers, BOM, pick-and-place) are included.

## Opening the design

Open `ECAD/TrafficMap.kicad_pro` in [KiCad](https://www.kicad.org/) 9 or later.
Some symbols and footprints come from personal and third-party libraries; copies
are embedded in the schematic and board files, so the design opens without them,
but KiCad may warn about missing libraries.

## License

Released under the [MIT License](LICENSE).

Not affiliated with or endorsed by Caltrain.
