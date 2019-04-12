## Build log

* Got PCB version 0.01 from the manufacturer (OSHPark), assembled two pieces, see the [pictures](https://imgur.com/a/zUSlpPi).
Charger via Type-C works (4.2V on the battery), voltage regulator works (3.3V on VCC), module autodetection works.
* Uploaded firmware after removing protection (it's either `nrfjprog --recover` from J-Link or [mass_erase](https://github.com/AndruPol/nrf52832-recover/issues/1) from BMP).
* Coulnd't find 32K crystal at home so I've [set all LF_SRC to 0](https://devzone.nordicsemi.com/f/nordic-q-a/41504/nrf52840-bluetooth-not-work) and Bluetooth finally worked
(most examples use external crystal but this E73 module doesn't have one).
* MicroUSB seems to work fine (still needs testing), mass storage works without external crystal.
* Type-C does not work! Have to fix Type-C issue in the next revision (see [c-pro-micro](https://github.com/zgtk-guri/c-pro-micro) schematics for example)
* Flashed pca10056_bootloader-0.2.10_s140_6.1.1.hex - USB UF2 updates work (use uf2conv.py), double reset works!
* Fixed Type-C issues (added CC-pulldowns, flipped footprint), see pictures [here](https://i.imgur.com/jI2B2X8.jpg) and [here](https://i.imgur.com/P91i97V.jpg). Drafted new release 0.02.
* Soldered everything for the test Jian build. External crystal [also works](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) (tested, see the [picture](https://i.imgur.com/PMa9ZQh.jpg))
* Managed to compile and run QMK firmware for the Jian keyboard ([fork](https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble)) ([video](https://youtu.be/7cxeZ5oJXlo))

### Version 0.02 PCB (untested!)

* fixed Type-C - SMD pads, flipped footprint, added CC pulldowns, tested (only on the stand)
* fixed MicroUSB footprint (pads and lower mounting legs moved 0.25 mm up)
* fixed Pro Micro and battery footprints (every hole is 0.85mm now)
* swapped places for R3 and C4 to make it look a little bit nicer
* enlarged holes for E73 underside pads from 0.3mm to 0.5mm for easier soldering

### Version 0.01 PCB issues

* **Type-C doesn't work - swapped D+/D- for A-C cables, not powering up from C-C cables (no client signature, needs 5.1K pulldowns)**
* **2-pin SMD crystals this size are rare, should be either 2-pin TH or 4-pin oscillator (crystal capacitors are optional)**
* Holes for E73 underside pads are just 0.3mm, they should be bigger for the solder to flow
* GND hole (BAT-) is 0.75 mm instead of 0.825 (seems small for spring headers too, should've used 0.85)
* SWC/SWD pins are swapped (SWD, SWC, GND, VCC), standard connector should be SWC, SWD, GND, VCC
* MicroUSB footprint is a bit [misaligned](https://i.imgur.com/qf8ukQi.jpg) (sits just fine with slightly bent mounts), pads are shifted back too much

#### Low priority issues

* Charger indication is pretty annoying (red LED flashes if no battery), maybe use digital pin
* ON/OFF switch currently just disconnects the battery from the voltage regulator (charging still works), maybe use digital pin on the second SPDT pole to switch Bluetooth off
* Tactile Reset button would be nice (but there's almost no space for that)
* Maybe add reverse polarity protection (those MCP73831's fry real fast)