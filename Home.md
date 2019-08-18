Welcome to the nrfmicro wiki!

# Main pages
From here you can browse the most important pages in this wiki:

## [[Hardware]]
Where you can find bill of materials and board assembly guide

## [[Software]]
Where you can read about building and uploading board software

## [[Status]]
A brief glance into the project development history

## [[Alternatives]]

Where you can read about alternative modules and boards already available on market.

## Keyboards

There are also articles about keyboards more or less supported by this board:

### [[Jian BLE]]
### [[Corne BLE]]
### [[HHKB BLE]]
### [[Nyquist BLE]]

## nRFMicro Features

* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial TRRS extension cables
* Supports fully wireless split keyboards over Bluetooth, does not need dedicated receivers

### Versions

Mind that there are also [minimal](https://github.com/joric/nrfmicro/tree/minimal) and [hhkb-ble](https://github.com/joric/nrfmicro/tree/hhkb-ble) branches that are yet untested.

#### 0.03

* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Convenient status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

#### 0.02

* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

#### 0.01

* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)

## Disclaimer

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C and MDBT50Q modules have different sets of pins.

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
