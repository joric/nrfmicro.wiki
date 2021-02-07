Welcome to the nRFMicro wiki! 

* Read articles in the sidebar about hardware and software. Read about releases in the [Releases](https://github.com/joric/nrfmicro/releases) section.
* Read [[Status]] article for the recent updates. Read about alternative and preassembled boards in the [[Alternatives]] article.
* Read about firmware in [[ZMK]] (preferred keyboard firmware for now), [[Bluemicro]], [[QMK]] and [[Circuitpython]] articles.
* Join Discord chat (#nrfmicro channel) here: https://discord.gg/CHd6hUy

## Disclaimer

The board is based on the [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) board and [nrf52 QMK firmware branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). I've made my version using E73 module and other cheap components instead of rare Japanese ones. I've also added Li-Po charger, USB Type-C and a physical ON/OFF switch (earlier versions). There's almost no room on a board this size so I had to remap GPIO pins to the closest physical positions (see [[Pinout]]). The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) (MDBT50Q-based) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C modules have different layout and lack a few pins.

## Preassembled boards

If you're not particularly skilled there are stores that sell compatible wireless controllers (I'm not affiliated in any way):

* https://nicekeyboards.com
* https://store.jpconstantineau.com
* https://pohjola.works
* https://boardsource.xyz
* https://keyhive.xyz
* https://www.littlekeyboards.com
* https://mechboards.co.uk
* https://splitkb.com
* https://dailyclack.com

## nRFMicro Features
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Runs fully wireless split keyboards over Bluetooth, does NOT need TRRS cables or receivers
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial extension cables

## FAQ

* **Do you sell them?**
* No. It's a DIY project for kids. It's NOT suitable for mass production. See [[PCBA]].
* **Do I still need TRRS cable for the wireless split keyboard?**
* No, it uses wireless link between the halves. Cables are supported too (no charging over TRRS though).
* **What's the battery life?**
* 2 weeks on a 100 mAh battery, a year on a 2500 mAh battery (2xAA). Charger is built in.
* **Is there a lag while typing?**
* BLE devices can reach a latency of 1.3 ms, so no, there's virtually no lag.
* **Can it switch between bluetooth devices?**
* QMK firmware supports ADV_ID0 ... ADV_ID4 keycodes to switch between 5 host devices.

## Advanced FAQ

* **Why there are no capacitors on the board (in the latest revisions)?**
* No room. It reuses capacitors from the bluetooth module (there are two large 4.7uF ones).
* **Why the board is single sided, is it for the automated assembly?**
* It's NOT automated assembly compatible at all. It's just trying to be as thin as Pro Micro.
* **I'm designing my keyboard specifically for your controller, where to get footprints?**
* Please stop. This board is a drop-in Pro Micro replacement, use Pro Micro footprints.
* **What are the EXT_VCC and EXT_GND? Are they the same pins as VCC and GND?**
* Yes. Power output is sofware-controlled to save battery (RGB LEDs draw up to 1 mA each when off).
* **What are you using to render pictures for GitHub?**
* I am using [kicadScripts](https://github.com/gregdavill/kicadScripts) both for pictures and gerbers.

### MCU comparison

Board | MCU | Architecture | Clock | Flash | RAM
---|---|---|---|---|---
nRFMicro | nRF52840 | 32-bit Cortex M4 | 64 Mhz | 1 MB | 256 kB
Pro Micro | ATmega32u4 | 8-bit AVR | 16 Mhz | 32 kB | 2.5 kB
Bluepill | STM32F103C8T6 | 32-bit Cortex M4 | 72 Mhz | 64 kB | 20 kB
Proton-C | STM32F303CCT6 | 32-bit Cortex M4 | 72 Mhz | 256 kB | 40 kB

### Size comparison

Board| Size (mm) | Comment
---|---|---
[[nRFMicro 1.1]] | 18x33x6.35 | height is limited by double-sided SMT and topmount USB-C
Proton-C | 18x33x4.80 | limited by topmount USB-C height
[[nRFMicro 1.2]] | 18x33x4.50 | midmount USB-C, limited by shielding height
Pro Micro | 18x35x3.75 | limited by topmount Micro USB height
[[nRFMicro 1.3]] | 18x33x3.45 | no shielding, limited by ceramic antenna and 1.6 mm PCB
nice!nano | 18x33x3.20 | limited by midmount USB-C for 1.6 mm PCBs
[[nRFMicro 1.4]] | 18x34x3.20 | no shielding, 0.8 mm PCB, limited by midmount USB-C for 0.8 mm PCBs

## Testimonials

* [Stretching a single sculpted set to two keyboards, not a problem](https://www.reddit.com/r/ErgoMechKeyboards/comments/e2tokc/stretching_a_single_sculpted_set_to_two_keyboards/) (reddit)
* [nrfmicro bluetooth hotswap numpad](https://www.reddit.com/r/MechanicalKeyboards/comments/ew83mk/nrfmicro_bluetooth_hotswap_numpad/) (reddit) ([Hardware](https://easyeda.com/andrew_8176/numbersetc)/[Firmware](https://github.com/chasingendgame/qmk_firmware/tree/chasingendgame/keyboards/numbersetc_ble)/[Pictures](https://imgur.com/a/JCkTms2))
* [Another BLE corne in the stable](https://www.reddit.com/r/ErgoMechKeyboards/comments/hs45rq/another_ble_corne_in_the_stable/) (A build by Lenbok, also [imgur album](https://imgur.com/a/IgRxhXj))
* [Hardwired Atreus50 wireless + hotswap](https://www.reddit.com/r/MechanicalKeyboards/comments/ii1xnl/hardwired_atreus50_wireless_hotswap/) (reddit)
* [wireless ortho 40% split](https://imgur.com/gallery/oM1E9ty) (imgur album)


## References
* https://imgur.com/a/zUSlpPi (my album of nRFMicro pictures)
* https://github.com/joric/qmk_firmware/wiki (keyboard firmware that uses nRFMicro)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/luantty2/nRF52840-instruction (everything in Chinese, but check this out!)
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)
* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52
