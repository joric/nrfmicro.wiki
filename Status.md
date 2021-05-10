## Build log
* 2021-05-09 - [1.4t](https://github.com/joric/nrfmicro/tree/devel-1.4-topmount) branch tested (not me). Pictures: [jorne v3](https://cdn.discordapp.com/attachments/718844332760760422/840812704225558528/IMG_20210509_122218__01.jpg), [2.1](https://cdn.discordapp.com/attachments/718844332760760422/840812575142051850/IMG_20210509_092833__01.jpg), [PCBs](https://cdn.discordapp.com/attachments/718844332760760422/840761547734253608/20210509_092457.jpg). Moved SW1 0.4 mm up.
* 2021-02-02 - Soldered/tested 6 nRFMicro 1.4. FML. https://i.imgur.com/OZ6HEce.jpg https://i.imgur.com/T6hbzya.jpg
* 2021-01-29 - nRFNano 1.0 picked up. Everything works except radio (VSS_PA?): https://youtu.be/xmzxtMZCiEU
* 2021-01-11 - nRFNano 1.0 shipped ($41.16 total, $34.39 for parts and $6.77 shipping), see [picture](https://i.imgur.com/iTKEVBh.png)
* 2021-01-04 - nRFNano 1.0 ([[PCBA]] version with PCB USB-C connector and nRF52840 in AQFN-73) ordered on JLCPCB
* 2020-12-22 - Added new board BluePhage by /u/southpawengineer to the [[Alternatives]] section, check it out.
* 2020-12-18 - Got 0.8mm 1.4 PCBs from PCBWay, took 50 days. Drills are fine, good silk resolution. [my picture](https://i.imgur.com/8fIbN9M.jpg)
* 2020-12-05 - JLCPCB got nRF52840 https://jlcpcb.com/parts/componentSearch?searchTxt=nrf52840. See [[PCBA]].
* 2020-11-28 - Another failed PCB from OSHPark (old batch, fixed now). Not my picture: https://i.imgur.com/99t82Xc.jpg
* 2020-11-20 - Updated [[nRFMicro 1.4]] OSHPark and gerbers because JLCPCB cuts through drills (-0.15mm) ([not my picture](https://i.imgur.com/QrqCVrc.png)).
* 2020-11-07 - Updated [[nRFMicro 1.4]] OSHPark and gerbers because OSHPark messes up multiple drills ([not my picture](https://i.imgur.com/oxkVnTr.jpg)).
* 2020-10-29 - 1.4 PCBs ordered from PCBWay, https://www.pcbway.com/project/shareproject/nRFMicro_1_4.html
* 2020-10-15 - Looks like [[nRFMicro 1.4]] is fully operational, pushed to master (I haven't tested them personally).
* 2020-10-14 - First [[nRFMicro 1.4]] soldered and checked by [Ariamelon](https://github.com/Ariamelon), seems to work fine, now in testing stage.
* 2020-10-12 - 1.4 PCBs ordered from PCBS.io
* 2020-09-29 - Created [devel-1.4](https://github.com/joric/nrfmicro/tree/devel-1.4) branch, based on PR [#28](https://github.com/joric/nrfmicro/pull/28) by [Ariamelon](https://github.com/Ariamelon) (thanks!) lots of good changes, still untested.
* 2020-08-19 - Rolled out nRFMicro 1.3 as default release because it's thinner and needs fewer parts and mostly works.
* 2020-08-11 - Great success, figures there's no [matrix capacitance issue](https://github.com/joric/nrfmicro/wiki/Issues#matrix-capacitance-issue) in 1.3 if you don't use tweezers!
* 2020-08-04 - Got 1.3 PCBs from PCBS.io (took 54 days overall) https://i.imgur.com/SWukCEf.jpg
* 2020-08-03 - Weird problem in 1.3. Video: https://youtu.be/X0pHlg528f8. Don't know how to fix yet.
* 2020-07-28 - Fixing [1.3 firmware](https://github.com/joric/qmk/wiki/jorne_ble) (RGB_MOD calls DELBNDS for some reason), floating EXT_VCC (fixed), [video](https://youtu.be/HHN1oMOVxyI).
* 2020-07-26 - Soldered 1.3 - stencil, hot air, 4 TH for USB-C ([pic](https://i.imgur.com/UGl3VZ4.jpg)). Charger/radio/internal GPIOs work. Now testing.
* 2020-07-24 - Etched [stencil](https://github.com/joric/nrfmicro/releases/download/1.3/nrfmicro-1.3-stencil.svg) for 1.3 ([pic1](https://i.imgur.com/IMWqEPV.jpg), [pic2](https://i.imgur.com/wrh9dHV.jpg), [pic3](https://i.imgur.com/iEoVpV7.jpg)), see this tutorial: https://youtu.be/JWUJtmgh55M.
* 2020-07-21 - Got 1.3 PCBs from PCBWay (took 38 days), now up to soldering and some testing.
* 2020-07-11 - A couple of 1.3 soldered by NOT ME, charger works, VCC switch works, master/slave work. [pic](https://i.imgur.com/DbEZXF5.jpg)
* 2020-07-01 - First 1.3 soldered by NOT ME, USB works, advertises via Bluetooth. [pic.1](https://i.imgur.com/0R0EtCE.jpg) [pic.2](https://i.imgur.com/V8NAHbv.jpg) [pic.3](https://i.imgur.com/gVP20zi.jpg)
* 2020-06-30 - 1.3 PCBs shipped from PCBS.io
* 2020-06-16 - 1.3 PCBs shipped from PCBWay
* 2020-06-13 - 1.3 PCBs ordered from PCBWay
* 2020-06-11 - 1.3 PCBs ordered from PCBS.io.
* 2020-06-10 - Drafted [1.3 pre-release](https://github.com/joric/nrfmicro/releases/tag/1.3) (3.3V regulator mode, no inductor).
* 2020-06-08 - Soldered 1.2 PCB. Seems to work fine except the need for the external 3.3V source for SWD.
* 2020-06-05 - Got 1.2 PCBs from JLCPCB ($5 for 30 pcs). Now up to soldering and some testing.
* 2020-05-14 - Drafted [1.2 pre-release](https://github.com/joric/nrfmicro/releases/tag/1.2) (high voltage mode, no AP2112K), ordered PCBs for testing.
* 2020-05-09 - Ordered 1.2 alpha boards (sadly no 2-nd schottky for powering from TRRS)
* 2020-05-07 - [RGB sync](https://youtu.be/db0lufQQNZY), eeprom.c from https://github.com/chie4hao/qmk_firmware_nrf52840
* 2020-04-23 - experimental 1.2 PCBs shipped out from PCBS.io
* 2020-04-13 - got PCBs version 1.1 from PCBS.io
* 2020-03-16 - PCBS.io shipped PCB version 1.1 (4 pcs)
* 2020-03-11 - ordered nRFMicro 1.2 ([devel branch](https://github.com/joric/nrfmicro/tree/devel)) on OSHPark (clear mask, black substrate)
* 2020-03-03 - added "nrfMicro V2" to the [Alternatives](https://github.com/joric/nrfmicro/wiki/Alternatives#nrfmicro-v2) article, check it out!
* 2020-02-27 - version 1.1 pushed to master (added connection between 0.26 and 0.04), untested!
* 2020-02-26 - version 1.0 pushed to master, ordered version 1.1 on PCBs io
* 2020-02-24 - power mosfet works ([video](https://www.youtube.com/watch?v=IeS5fJtMFu4)), LEDs need USB ([video](https://youtu.be/H9Vw5rEFeG4)), battery voltage works with 0.26 shorted to 0.04/AIN2 ([adc.c](https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/protocol/nrf/nrf52/adc.c#L50))
* 2020-02-20 - Got nRFMicros 1.0 PCBs from mail. Now up to soldering and some testing.
* 2020-01-29 - OSHPark shipped 6 nRFMicro PCBs (After Dark, clear mask on black substrate, [pic](https://i.imgur.com/2aMzi6k.jpg))
* 2020-01-16 - pcbs.io seems lost, reordered [nRFMicro 1.0 boards on OSHPark](https://oshpark.com/shared_projects/qKXfBu0d) (see [devel branch](https://github.com/joric/nrfmicro/tree/devel))
* 2019-11-05 - nRFMicro 1.0 PCBs shipped from pcbs.io, tracking number created
* 2019-11-02 - tried to remove inner pads ([minimal-outer-pins](https://github.com/joric/nrfmicro/tree/minimal-outer-pins) branch), but it lacks reset pin
* 2019-10-17 - layouted and ordered [devel](https://github.com/joric/nrfmicro/tree/devel) branch (nrfmicro-1.0, with an extra mosfet, Si2036) for free (got [$12 credit](https://i.imgur.com/lZRT0hS.jpg) from referrals on [pcbs.io](https://pcbs.io/share/rEVPb), thank you guys!).
* 2019-07-11 - soldered 2 more boards ([pic](https://i.imgur.com/tvgS765.jpg)), added testing guide to the [[Hardware]] section.
* 2019-07-08 - Built [Jorne Keyboard](https://github.com/joric/jorne/wiki
), uploaded a video (https://youtu.be/MHdYclGr3EE).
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



