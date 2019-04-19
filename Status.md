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

#### Low priority issues

* Charger indication is pretty annoying (red LED flashes if no battery), maybe use digital pin
* ON/OFF switch currently just disconnects the battery from the voltage regulator (charging still works), maybe use digital pin on the second SPDT pole to switch Bluetooth off
* Tactile Reset button would be nice (but there's almost no space for that)
* Maybe add reverse polarity protection (those MCP73831's fry real fast)