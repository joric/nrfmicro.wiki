Welcome to the nRFMicro hardware wiki!

Bluetooth firmware for the keyboards moved here: https://github.com/joric/qmk_firmware/wiki

## Disclaimer

The board is based on the [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) board and [nrf52]( https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) QMK firmware branch, both by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). The components were way too Japanese and there was no Li-Po charger or USB-C on board so I decided to make my own version using a cheap Ebyte E73 module and common components.

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C (used in nRFMicro) and MDBT50Q module (used in BLE-Micro-Pro) have different sets of pins.

## New!

There's a new configurable firmware (not quite ported yet), related links:

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/tree/master/AboutDefaultFirmware
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro

## nRFMicro Features

* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Supports fully wireless split keyboards over Bluetooth, does not need ANY wires or receivers
* Also supports fully wired split keyboards via USB-C, MicroUSB and I2C/Serial extension cables

## Pictures

* https://imgur.com/a/zUSlpPi

## References

* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/jpconstantineau/NRF52-Board (NRF52-Board hardware)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)
* https://github.com/joric/qmk_firmware/wiki (keyboard firmware that uses nRFMicro)
