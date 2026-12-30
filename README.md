# TrafficMap

An LED map of the Bay Area Caltrain line on a single PCB. The board is drawn as a
map of the Peninsula, with the 26 stations from San Francisco 4th and King down to
Tamien labelled in silkscreen and a chain of addressable RGB LEDs running along the
route. The goal is to light the LEDs to show activity along the line.

**Status: work in progress.** The hardware design (v1) is in this repo. No firmware
has been written yet, the board is laid out and routed but has not been fabricated
or through a final review — see
[Known issues](#known-issues) before building anything from these files.

## Repository layout

| Path | Contents |
| --- | --- |
| `ECAD/` | KiCad 9 project: schematics and PCB layout |
| `SW/` | Firmware (empty for now) |
| `TrafficMap.ods` | Table of the 52 LED positions, marking which ones sit on a station |

## Hardware

- **Microcontrollers:** nRF52840 module (MDBT50Q, BLE) and ESP32-C3-WROOM-02
  (Wi-Fi and BLE). Both modules sit at the right edge with
  their antennas facing out.
- **Board:** 298 mm × 298 mm, 4-layer, 1.6 mm, three M5 mounting holes. See
  [PCB layout](#pcb-layout).
- **LEDs:** 52 × SK6812-E addressable RGB LEDs in one daisy chain, each with its
  own 100 nF decoupling capacitor. 26 of them sit on stations (circular footprint)
  and 26 sit between stations.
- **LED data:** SN74AHCT125 buffer shifting the 3.3 V data signal up to the 5 V
  the LEDs expect.
- **Power:** USB-C only, no battery, with TVS over-voltage protection (SMAJ5.0A on
  VBUS, plus a USBLC6-2SC6 array on the D+/D- lines). The LEDs
  and the 74AHCT125 run straight from the 5 V rail. A TPS63051 buck-boost converter
  (0.5 A; current limit pin `ILIM0` tied high for the maximum), fed from the 5 V rail, produces a single 3.3 V rail (`VDD_3p3`) for
  the ESP32, nRF52840, light sensor and pull-ups. The nRF52840 runs in normal
  voltage mode, with `VDD` and `VDDH` both on 3.3 V.
- **ESP32 ↔ nRF52840 link:** UART at 3.3 V. ESP32 TX (`IO21`) goes to nRF `P0.04`
  (RX), and ESP32 RX (`IO20`) comes from nRF `P0.05` (TX). The nRF polls the ESP32
  for Caltrain data.
- **Wake line:** nRF `P0.07` drives ESP32 `IO3` (RTC wake-capable) so the nRF can wake
  the ESP32 from deep sleep. ESP32 `IO2` has a 10 k pull-up (strapping pin) and EN
  has a 10 k / 1 µF reset delay.
- **LED data:** the nRF output has a 100 k pull-down so the LEDs stay dark while the
  nRF is in reset.
- **Light sensor:** TSL25911 ambient light sensor on I²C (address `0x29`).
- **Controls and indicators:** nRF52840 reset button and a user button (`P0.11`,
  4.7 M pull-up, active low), a red status LED on `P0.13` (active high, 2.2 k), ESP32 EN and BOOT buttons, plus a 2×5 1.27 mm SWD header.
- **Test points:** 3V3, 5V, two GND, ESP TX/RX, LED data, I²C SDA/SCL and the wake line.
- All passives are 0805 with hand-solder footprints.

### Schematic sheets

| Sheet | Contents |
| --- | --- |
| `TrafficMap.kicad_sch` | Top level: nRF52840, light sensor, level shifter, switches, status LED, test points, debug header, mounting holes |
| `USB_POWER.kicad_sch` | USB-C connector, protection (TVS, ESD array), 3.3 V buck-boost |
| `ESP32.kicad_sch` | ESP32-C3-WROOM-02 module with two push buttons |
| `LEDS.kicad_sch` | The 52-LED chain |

## PCB layout

| Layer | Use |
| --- | --- |
| `F.Cu` | Map artwork, the light sensor and its short traces |
| `In1.Cu` | Ground plane |
| `In2.Cu` | Signals |
| `B.Cu` | All other parts, most traces, ground fill |

- Parts are on the back, except the light sensor, which is on the front beside the
  top-right mounting hole.
- Buttons are along the top edge and USB-C is on the right edge, both in the top
  right.
- Vias (0.6 mm, 0.3 mm drill, tented) are only in the top-right quarter, clear of the
  map artwork. Order with tented vias.
- The inner layers have copper keep-outs under both antennas.

### Stations

North to south: San Francisco 4th and King, 22nd Street, Bayshore, South San
Francisco, San Bruno, Millbrae, Burlingame, San Mateo, Hayward Park, Hillsdale,
Belmont, San Carlos, Redwood City, Atherton, Menlo Park, Palo Alto, Stanford,
Cal Ave, San Antonio, Mountain View, Sunnyvale, Lawrence, Santa Clara,
College Park, San Jose, Tamien.

## Known issues

- **Not fabricated or tested.** No Gerbers, BOM or pick-and-place files are included.
- **USB current budget.** 52 LEDs can draw about 3 A at full white. Limit the
  brightness in firmware to what the USB source supplies. The ferrite bead (`FB1`,
  1.5 A at 85 °C) carries the LED current, and nothing limits over-current; consider a
  PTC or e-fuse.
- **Narrow spots in the power traces.** The 5 V and USB power traces are mostly wide,
  but neck down to 0.2 mm in a few short places. Check these before ordering.
- **Map artwork on `F.Cu`.** Three art shapes carry the `GND` net name without being
  connected, so DRC lists them as unconnected. A thin line of art also crosses the
  edge of the ESP32 antenna area.
- **DRC** also reports solder-mask bridge, edge-clearance, thermal-relief and
  silkscreen messages, and hole-clearance errors on the USB connector footprint. Check
  the latter against your fab's limits.
- **Some 3D models are missing** (USB connector, reset switch, buck-boost, light
  sensor and tactile buttons).
- **Custom libraries live outside the repo** (some symbols and footprints, and
  absolute 3D-model paths), so KiCad may report library warnings.

## Programming

- **ESP32-C3:** over the USB-C connector, using its built-in USB-Serial/JTAG
  (`IO19` = D+, `IO18` = D-).
- **nRF52840:** over SWD with the 2×5 1.27 mm header (`J3`) and a J-Link. It has
  no USB connection in the schematic.

## Opening the design

Open `ECAD/TrafficMap.kicad_pro` in [KiCad](https://www.kicad.org/) 9 or later.
Some symbols and footprints come from personal and third-party libraries; copies
are embedded in the schematic and board files, so the design opens without them,
but KiCad may warn about missing libraries.

## License

Released under the [MIT License](LICENSE).

Not affiliated with or endorsed by Caltrain.
