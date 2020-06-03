Welcome to the nRFMicro hardware wiki! 

Read about alternative and prebuilt boards ([**check out Nice!nano IC**](https://github.com/joric/nrfmicro/wiki/Alternatives#nicenano)) in the [[Alternatives]] article.

nRFMicro-based keyboards wiki moved here: http://github.com/joric/qmk/wiki

See [[Status]] article for the recent updates.

## How to Build

Current version is 1.1. See [[Hardware]] article for BOM and soldering. See [[Software]] article for flashing.

## nRFMicro Features
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial extension cables
* Runs fully wireless split keyboards over Bluetooth, does NOT need TRRS cables or receivers

### Comparison table

Board | MCU | Architecture | Clock | Flash | RAM 
---|---|---|---|---|---
nRFMicro | nRF52840 | 32-bit Cortex M4 | 64 Mhz | 1 Mb | 256 Kb
Pro Micro | ATmega32u4 | 8-bit AVR | 8/16 Mhz (3.3V/5V) | 32 Kb | 2.5 Kb

### Battery Life

Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life [here](https://twitter.com/_gonnoc/status/1108306431579553794):

_It higly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in stanby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 130 mAh battery in about 130/0.2 = 650 hours (27 days). With 2500 mAh battery that would be about 2500/0.2 = 12500 hours (520 days).

Also check out this video by [jpconstantineau](https://github.com/jpconstantineau):

[![](http://img.youtube.com/vi/bMEYIw4oQrw/maxresdefault.jpg)](https://youtu.be/bMEYIw4oQrw)

## Disclaimer

The board is based on the [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) board and [nrf52]( https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) QMK firmware branch by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). I've made my own version using E73 module and other cheap components instead of rare Japanese ones. I've also added Li-Po charger, USB Type-C and a physical ON/OFF switch on board.

There's almost no wiggle room on a board this size so I had to remap GPIO pins to the closest positions (see [[Pinout]]). The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C modules have different layout and lack a few pins.

Remember this is not mass product, it's a DIY project for kids (c).

## Pictures

* https://imgur.com/a/zUSlpPi

## Testimonials

* [Stretching a single sculpted set to two keyboards, not a problem](https://www.reddit.com/r/ErgoMechKeyboards/comments/e2tokc/stretching_a_single_sculpted_set_to_two_keyboards/) (Reddit)
* [nrfmicro bluetooth hotswap numpad](https://www.reddit.com/r/MechanicalKeyboards/comments/ew83mk/nrfmicro_bluetooth_hotswap_numpad/) (Reddit) ([Hardware](https://easyeda.com/andrew_8176/numbersetc)/[Firmware](https://github.com/chasingendgame/qmk_firmware/tree/chasingendgame/keyboards/numbersetc_ble)/[Pictures](https://imgur.com/a/JCkTms2))

## References

* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)
* https://github.com/joric/qmk_firmware/wiki (keyboard firmware that uses nRFMicro)
* [ShiroMicro - ProMicro clone with Mid-Mount USB Type-C connector](https://github.com/elfmimi/MMCProMicro)
