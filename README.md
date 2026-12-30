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

- **Microcontrollers:** nRF52840 module (MDBT50Q, BLE) and ESP32-C3-WROOM-02
  (Wi-Fi and BLE). Both are in the schematic; only the nRF52840 is on the PCB so far.
- **Board:** 298 mm × 298 mm, 2-layer, 1.6 mm, three M5 mounting holes.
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
- **ESP32 ↔ nRF52840 link:** UART at 3.3 V. ESP32 TX (`IO21`) goes to nRF `P0.02`
  (RX), and ESP32 RX (`IO20`) comes from nRF `P0.03` (TX). The nRF polls the ESP32
  for Caltrain data.
- **Wake line:** nRF `P0.07` drives ESP32 `IO3` (RTC wake-capable) so the nRF can wake
  the ESP32 from deep sleep. ESP32 `IO2` has a 10 k pull-up (strapping pin) and EN
  has a 10 k / 1 µF reset delay.
- **LED data:** the nRF output has a 100 k pull-down so the LEDs stay dark while the
  nRF is in reset.
- **Light sensor:** TSL25911 ambient light sensor on I²C (address `0x29`).
- **Controls and indicators:** nRF52840 reset button and a user button (`P0.11`),
  a green 3.3 V power LED, ESP32 EN and BOOT buttons, plus a 2×5 1.27 mm SWD header.
- **Test points:** 3V3, 5V, two GND, ESP TX/RX, LED data, I²C SDA/SCL and the wake line.
- All passives are 0805 with hand-solder footprints.

### Schematic sheets

| Sheet | Contents |
| --- | --- |
| `TrafficMap.kicad_sch` | Top level: nRF52840, light sensor, level shifter, switches, power LED, test points, debug header, mounting holes |
| `USB_POWER.kicad_sch` | USB-C connector, protection (TVS, ESD array), 3.3 V buck-boost |
| `ESP32.kicad_sch` | ESP32-C3-WROOM-02 module with two push buttons |
| `LEDS.kicad_sch` | The 52-LED chain |

### Stations

North to south: San Francisco 4th and King, 22nd Street, Bayshore, South San
Francisco, San Bruno, Millbrae, Burlingame, San Mateo, Hayward Park, Hillsdale,
Belmont, San Carlos, Redwood City, Atherton, Menlo Park, Palo Alto, Stanford,
Cal Ave, San Antonio, Mountain View, Sunnyvale, Lawrence, Santa Clara,
College Park, San Jose, Tamien.

## Known issues

- **The schematic and PCB are out of sync.** The schematic has both an nRF52840
  module (MDBT50Q, on the top-level sheet) and an ESP32-C3-WROOM-02 sheet. The PCB
  has the nRF52840 module but no ESP32 footprint. The PCB needs updating from the
  schematic before it can be fabricated.
- **The PCB is also behind on the newer schematic changes** (UART, single 3.3 V rail,
  USB TVS array, power LED, user button, test points, wake line, pull-ups).
- **The PCB doesn't match the schematic's USB change.** In the schematic, USB D+/D-
  now go to the ESP32 (`IO19`/`IO18`) and the nRF52840's USB pins are left
  unconnected. The PCB still has the old wiring and needs the same change.
- **The PCB still has the battery power switch (`U14`).** The schematic no longer
  has it, so it will be removed when the PCB is updated from the schematic.
- **USB current budget.** 52 LEDs can draw about 3 A at full white. Limit the
  brightness in firmware to what the USB source supplies, and check the ferrite
  bead (`FB1`, 1.5 A at 85 °C) rating against the LED current. Nothing in the design
  limits over-current (the ferrite bead is not a protection device); consider a PTC
  or e-fuse.
- **Custom libraries live outside the repo** (some symbols and footprints, and an
  absolute 3D-model path for the LED), so KiCad's ERC reports a few library warnings.
- ERC still reports about 15 pin-type warnings from unspecified pin types on a
  couple of symbols.
- No fabrication outputs (Gerbers, BOM, pick-and-place) are included.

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
