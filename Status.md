* 2019-07-11 - soldered 2 more boards ([pic](https://i.imgur.com/tvgS765.jpg)), added testing guide to the [[Hardware]] section.
* 2019-07-08 - Built Jorne keyboard ([Video](https://youtu.be/MHdYclGr3EE)).
* 2019-05-20 - PCB 0.03 built and tested, everything works fine. [Video](https://youtu.be/ivS6rnsvafo).
* 2019-05-17 - Got [2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) from mail.
* 2019-05-15 - Got [PCBs 0.03](https://pcbs.io/share/rEVPb) from the manufacturer, USB footprints are OK, maybe fix plastic stems. Silk is mostly fine, needs adjusting. Plated slots look fine (maybe add a common shielding net). [Video](https://youtu.be/zy3RVpzz0n8).
* 2019-05-11 - Tried to [implement HHKB Pro 2 controller](https://geekhack.org/index.php?topic=57008.msg2464033#msg2464033) and realized I need a mosfet to switch off VCC line.
* 2019-05-10 - Added shipping estimate table to the [[Hardware]] page, check it out!
* 2019-05-08 - Got [SMD components](https://i.imgur.com/uyw9knM.jpg), waiting for [0.03 PCBs](https://pcbs.io/share/rEVPb) from PCBS.io (shipped in 9 days)
* 2019-04-19 - Drafted new release 0.03 with reversible layout (untested)
* 2019-04-12 - Managed to compile and run QMK firmware for the Jian keyboard ([fork](https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble)) ([video](https://youtu.be/7cxeZ5oJXlo))
* 2019-04-11 - Soldered everything for the test Jian build. External crystal [also works](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) (tested, see the [picture](https://i.imgur.com/PMa9ZQh.jpg))
* 2019-04-10 - Fixed Type-C issues (added CC-pulldowns, flipped footprint), see pictures [here](https://i.imgur.com/jI2B2X8.jpg) and [here](https://i.imgur.com/P91i97V.jpg). Drafted new release 0.02.
* 2019-04-04 - Flashed pca10056_bootloader-0.2.10_s140_6.1.1.hex - USB UF2 updates work (use uf2conv.py), double reset works!
* 2019-04-03 - Type-C does not work! Have to fix Type-C issue in the next revision (see [c-pro-micro](https://github.com/zgtk-guri/c-pro-micro) schematics for example)
* 2019-04-03 - MicroUSB seems to work fine (still needs testing), mass storage works without external crystal.
* 2019-04-03 - Coulnd't find 32K crystal at home so I've [set all LF_SRC to 0](https://devzone.nordicsemi.com/f/nordic-q-a/41504/nrf52840-bluetooth-not-work) and Bluetooth finally worked (most [examples](https://i.imgur.com/pX2y39k.jpg) use [external crystal](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) but this E73 module doesn't have one).
* 2019-04-03 - Uploaded firmware after removing protection (it's either `nrfjprog --recover` from J-Link or [mass_erase](https://github.com/AndruPol/nrf52832-recover/issues/1) from BMP).
* 2019-04-03 - Assembled two pieces, see the [pictures](https://imgur.com/a/zUSlpPi).Charger via Type-C works (4.2V on the battery), voltage regulator works (3.3V on VCC), module autodetection works.
* 2019-03-23 - Got PCB version 0.01 from the manufacturer (OSHPark)

### Archive

#### PCBS.io plot options

If you need to modify the board, manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer), and use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

#### Shipping log for 0.01

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-02-18 | 2019-02-19 | 2019-03-06 | 16
[OSHPark PCBs 0.01](https://oshpark.com) | 3 | $4.70 | 2019-02-23 | 2019-03-06 | 2019-03-23 | 28
