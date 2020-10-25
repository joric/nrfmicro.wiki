Welcome to the nRFMicro hardware wiki! 

* See articles in the sidebar about hardware and software. Read about releases in the [Releases](https://github.com/joric/nrfmicro/releases) section.
* See [[Status]] article for the recent updates. Read [[Alternatives]] article about alternatives and preassembled boards.
* You can buy preassembled boards here [https://nicekeyboards.com](https://nicekeyboards.com/products/nice-nano-v1-0) and here [https://store.jpconstantineau.com](https://store.jpconstantineau.com/#/group/bluemicro)
* Join Discord chat (#nrfmicro channel) here: https://discord.gg/CHd6hUy

## Disclaimer

The board is based on the [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) board and [nrf52 QMK firmware branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). I've made my version using E73 module and other cheap components instead of rare Japanese ones. I've also added Li-Po charger, USB Type-C and a physical ON/OFF switch on board. There's almost no room on a board this size so I had to remap GPIO pins to the closest physical positions (see [[Pinout]]). The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C modules have different layout and lack a few pins.

## nRFMicro Features
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Runs fully wireless split keyboards over Bluetooth, does NOT need TRRS cables or receivers
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial extension cables

## FAQ

![](https://external-preview.redd.it/oaDEC_k2cZXxXpI77q8ZX-slx-BKltYytxA7DfjbgqA.jpg?width=357&auto=webp&s=13361523cf943a2fe76a07e605a19a7dbe22ca88)

* **Do you sell them?**
* No. It's a DIY project for kids. It's NOT suitable for mass production. See [[PCBA]].
* **What's the battery life?**
* 2 weeks on a 100 mAh battery, a year on a 2500 mAh battery. Charger is built in.
* **Do I still need TRRS cable for the wireless split keyboard?**
* No. But it's supported in wired mode (power and data over TRRS, no charging though).
* **Is there a lag while typing?**
* BLE latency is officially 1.3 ms, so no, there's virtually no lag.
* **Can it switch between bluetooth devices?**
* QMK firmware supports ADV_ID0 ... ADV_ID4 keycodes to switch between 5 host devices.
* **What are you using to render pictures for GitHub?**
* I am using [kicadScripts](https://github.com/gregdavill/kicadScripts) both for pictures and for gerbers.

### Comparison table

Board | MCU | Architecture | Clock | Flash | RAM
---|---|---|---|---|---
nRFMicro | nRF52840 | 32-bit Cortex M4 | 64 Mhz | 1 Mb | 256 Kb
Pro Micro | ATmega32u4 | 8-bit AVR | 8/16 Mhz (3.3V/5V) | 32 Kb | 2.5 Kb
Bluepill | STM32F103C8T6 | 32-bit Cortex M4 | 72/48 Mhz (w/USB) | 64 Kb | 20 Kb
Proton-C | STM32F303CCT6 | 32-bit Cortex M4 | 72 Mhz | 256 Kb | 40 Kb

* nRFMicro does not have or need Atmega32u4, it only uses a single nRF52480 both for BLE and USB.
* Bluepill needs 48 Mhz core for USB (there's a single 8 Mhz HSI, so it works only as 8 / 2 * 1 * 12).

## Testimonials

* [Stretching a single sculpted set to two keyboards, not a problem](https://www.reddit.com/r/ErgoMechKeyboards/comments/e2tokc/stretching_a_single_sculpted_set_to_two_keyboards/) (reddit)
* [nrfmicro bluetooth hotswap numpad](https://www.reddit.com/r/MechanicalKeyboards/comments/ew83mk/nrfmicro_bluetooth_hotswap_numpad/) (reddit) ([Hardware](https://easyeda.com/andrew_8176/numbersetc)/[Firmware](https://github.com/chasingendgame/qmk_firmware/tree/chasingendgame/keyboards/numbersetc_ble)/[Pictures](https://imgur.com/a/JCkTms2))
* [Another BLE corne in the stable](https://www.reddit.com/r/ErgoMechKeyboards/comments/hs45rq/another_ble_corne_in_the_stable/) (A build by Lenbok, also [imgur album](https://imgur.com/a/IgRxhXj))
* [Hardwired Atreus50 wireless + hotswap](https://www.reddit.com/r/MechanicalKeyboards/comments/ii1xnl/hardwired_atreus50_wireless_hotswap/) (reddit)

## References
* https://imgur.com/a/zUSlpPi (my album of nRFMicro pictures)
* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)
* https://github.com/joric/qmk_firmware/wiki (keyboard firmware that uses nRFMicro)
* [ShiroMicro - ProMicro clone with Mid-Mount USB Type-C connector](https://github.com/elfmimi/MMCProMicro)
