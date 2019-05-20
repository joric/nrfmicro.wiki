## nRFMicro Features

### 0.01

* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Drop-in replacement for a regular Pro Micro board (PCB size 18.034mm x 33.274mm)
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)

### 0.02

* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

### 0.03

* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Better status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

(Latest events are in end of the list)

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
* Drafted new release 0.03 with reversible layout (untested)
* Got [SMD components](https://i.imgur.com/uyw9knM.jpg), waiting for [0.03 PCBs](https://pcbs.io/share/rEVPb) from PCBS.io (shipped in 9 days)
* Added shipping estimate table to the [[Hardware]] page, check it out!
* Tried to [implement HHKB Pro 2 controller](https://geekhack.org/index.php?topic=57008.msg2464033#msg2464033) and realized I need a mosfet to switch off VCC line.
* Got PCBs 0.03, USB footprints are OK, maybe fix plastic stems. Silk is mostly fine, needs adjusting. Plated slots look fine (maybe add a common shielding net). [Video](https://youtu.be/zy3RVpzz0n8).
* PCB 0.03 built and tested, everything works fine.