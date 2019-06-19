Welcome to the nrfmicro wiki!

See project development status on the [[Status]] page. See [[Hardware]] page for BOM.

## nRFMicro Features

* nRFMicro is the **same** size as Pro Micro, has USB Type-C, MicroUSB, Li-Po charger and BT 5.0
* supports full-featured **QMK** software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses internal USB drive for firmware updates
* runs completely wireless multipart split keyboards, does **not** need receivers or any wires at all
* also **works** with USB and I2C/Serial TRRS extension cables as a wired keyboard, if needed

### Versions

#### 0.03

* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Better status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

#### 0.02

* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

#### 0.01

* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Drop-in replacement for a regular Pro Micro board (PCB size 18.034mm x 33.274mm)
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)


## Disclaimer

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C and MDBT50Q modules have different sets of pins.

## Pictures

* https://imgur.com/a/zUSlpPi

## Videos

* [nRFMicro playlist on YouTube](https://www.youtube.com/playlist?list=PLkwgzJXGwD08D4fKSHfFtrMSzYIeeoUSM)

## References

* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/jpconstantineau/NRF52-Board (NRF52-Board hardware)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)
