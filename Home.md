Welcome to the nrfmicro wiki!

## Disclaimer

UNTESTED! NOT COMPATIBLE WITH ADAFRUIT FEATHER! NO WORKING SOFTWARE AVAILABLE!

A double-layer board this size is very limiting so I had to remap GPIO pins to the closest physical positions.
I'm still figuring out the best layout and pin options.
Supposed to be used with a modified Adafruit Feather nRF52840 Express bootloader.

## Status

* Got PCB version 0.01 from the manufacturer (OSHPark), assembled one piece, see the [pictures](https://imgur.com/a/zUSlpPi).
Charger via Type-C works (4.2V on the battery), voltage regulator works (3.3V on VCC), module autodetection works.

* Uploaded firmware after removing protection (it's either `nrfjprog --recover` from J-Link or [mass_erase](https://github.com/AndruPol/nrf52832-recover/issues/1) from BMP).

* Coulnd't find 32K crystal at home so I've set all LF_SRC to 0 and Bluetooth finally worked
(most examples use external crystal but this E73 module doesn't have one).

* MicroUSB seems to work fine (still needs testing), mass storage works without external crystal.

* Type-C does not work! Have to fix Type-C issue in the next revision (see [c-pro-micro](https://github.com/zgtk-guri/c-pro-micro) schematics for example)

### Version 0.01 PCB issues

* **Type-C doesn't work - swapped D+/D- (bad footprint), not powering up from C-C cables (needs 5.1K pulldowns)**
* **2-pin SMD crystals this size are rare, should be either 2-pin TH or 4-pin oscillator (crystal capacitors are optional)**
* Holes for E73 underside pads are just 0.3mm, they should be bigger for the solder to flow
* GND hole (BAT-) is 0.75 mm instead of 0.825 (seems small for spring headers too, should've used 0.85)
* SWC/SWD pins are swapped (SWD, SWC, GND, VCC), standard connector should be SWC, SWD, GND, VCC
* MicroUSB footprint is a bit [misaligned](https://i.imgur.com/qf8ukQi.jpg) (sits just fine with slightly bent mounts), pads are shifted back too much

#### Low priority issues

* Charger indication is pretty annoying (red LED flashes if there's no battery), maybe use digital pin
* ON/OFF switch currently just disconnects the battery, maybe use digital pin to switch Bluetooth off
* Reset button would be nice

![](https://i.imgur.com/nqUL0rZ.jpg)

More pictures: https://imgur.com/a/zUSlpPi

## Software

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/

## Hardware

* [CDEBYTE E73-2G4M08S1C-nRF52840 module](https://www.aliexpress.com/item//32944356249.html) ($7.39 on Aliexpress)
* [16-pin USB Type-C female connector, top-mount, model MC-372](https://www.aliexpress.com/item//32840308311.html) ($0.19 on Aliexpress)

## PCB manufacturers

* https://oshpark.com ($4.70 for 3 PCBs, including shipping), recommended!
* https://pcbs.io ($3.77 for 4 PCBs, but needs margins instead of edge cuts, and doesn't support oval drill holes)

## References

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express module (see reference schematics there)](https://www.adafruit.com/product/4062)
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/jpconstantineau/NRF52-Board (NRF52-Board hardware)
