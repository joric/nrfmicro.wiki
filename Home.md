Welcome to the nRFMicro wiki! Also check out my [Jorne Keyboard](https://github.com/joric/jorne/wiki) wiki. 

nRFMicro is a DIY drop-in Pro Micro controller replacement for converting wired Pro Micro-based keyboards to true wireless.

* Read the [[Hardware]] article about BOM, gerbers, and soldering, read the [[Software]] article about nRFMicro software.
* Other articles: [[Alternatives]], [[Modules]], [[Adapters]], [[Components]], [[Soldering]], [[Bootloader]], [[Pinout]], [[Batteries]], [[Sockets]], [[PCBA]].

Also see keyboards with the onboard modules: [Skean](https://github.com/krikun98/Skean) (uses [[E73|Modules#E73-2G4M08S1C]]), [Dao Choc BLE](https://github.com/yumagulovrn/dao-choc-ble) ([MS88SF2](https://github.com/joric/nrfmicro/wiki/Modules#ms88sf2)), [Jorian 840](https://github.com/krikun98/jorian840) and [wEnki44](https://github.com/aroum/wEnki44) ([Holyiot](https://github.com/joric/nrfmicro/wiki/Modules#holyiot-yj-18010)).

## TL;DR
Buy two [[SuperMini NRF52840|Alternatives#supermini-nrf52840]] - they are cheaper and better than nRFMicro. Buy two [[301230 batteries|Batteries#301230]] - they fit under the controller and last for weeks. Order two [Jorne](https://github.com/joric/jorne/wiki) PCBs, get your order from mail. Use ZMK firmware, it supports both true wireless (BT/RF) and wired (USB) modes. Left half is central (connects to computer), right half is peripheral (connects to central). 

* Drop-in replacement means battery belongs to the controller, so RAW/GND are doubled as B+/B- to solder the battery.
* RAW (4.2V charger) and VCC (3.3V output) are the separate circuits. TRRS uses 3.3V, so there is NO charging via TRRS.

## Pictures

![nrfmicro-1 4](https://github.com/user-attachments/assets/a412da57-61f9-4ea0-ab34-c8666d49783b)
_[[nRFMicro-1.4|Hardware]]. More pictures here: https://imgur.com/a/6Q52AY5). See [[Archive]] for older builds._

## Pinout

![nrfmicro](https://github.com/user-attachments/assets/03997862-bda6-40a5-ae38-b15f8217ce13)
_[nRFMicro-1.4](https://github.com/joric/nrfmicro/wiki/Releases#nrfmicro-14) pinout by [@pdcook](https://github.com/pdcook). Also see the [[Pinout]] article._

## Specifications

* MCU: nRF52840 (32-bit Cortex M4/64 Mhz/1 MB RAM/256 kB Flash), optional nRF52833 support.
* Size: 18 x 33 x 4.50 mm with shielding, 3.45 mm without shielding (3.20 mm with 0.8 mm PCB).
* GPIO pins: 28 pins max (18 side pins, 2 optional XTAL/GPIO pads at the top, 8 pads at the bottom).
* Charger: 100 mA 3.6V (TP4054), uses RAW and GND pins (same as B+/B-), voltage level on P0.04.
* VCC pin: output-only, VCC cut-off support. Set P1.09 to high to disable 3.3V output on the pin.
* Interfaces: Bluetooth 5.2, USB-C 2.0 (Mass Storage, USB client, HID profile), SPI, I2C, SWD.
* Through-hole diameter: 0.85 mm

## Disclaimer

This is a Pro Micro drop-in replacement for the Pro Micro-based keyboards. If your keyboard is not that, use a bare bluetooth module (nRF52840 has an internal 1.8V LDO so just solder VBUS and/or BAT+ to VDDH), and a charger module (see [[Batteries]]).

The board is based on the [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) board and [nrf52 QMK firmware branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). I've made my version using the cheapest nRF52840 bluetooth module available and the cheapest available components instead of rare japanese ones. I've also added Li-Po charger, USB Type-C and a physical ON/OFF switch on board. There's almost no room on a board this size so I had to remap GPIO pins to the closest physical positions (see [[Pinout]]). The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering that modules I use have different layout and different set of pins.

## Preassembled boards

Preassembled nRFMicros and closest alternatives (with a Li-Po charger and [ZMK](https://github.com/joric/nrfmicro/wiki/ZMK) support):

* [[Puchi-BLE|Alternatives#puchi-ble]], officialy endorsed preassembled nRFMicros. ([Keycapsss store](https://keycapsss.com/keyboard-parts/mcu-controller/202/puchi-ble-wireless-microcontroller)).
* [[Nice!nano|Alternatives#nicenano]] (Pro Micro-compatible layout), sells at [many stores](https://nicekeyboards.com/nice-nano/#find-a-store), discord chat: https://discord.gg/CHd6hUy.

Also there are Chinese clones (popped up on Aliexpress in Oct 2023, they are very cheap, but well made):

* [[SuperMini NRF54840|Alternatives#supermini-nrf52840]] Similar to Nice!nano V2, supports nice_nano_v2 ZMK shield. ([Aliexpress](https://aliexpress.com/item/1005006035267231.html))
* [[52840nano|Alternatives#52840nano]] Similar to Nice!nano V2 but EXT_VCC is unregulated (2.5-4.5V). ([Aliexpress](https://aliexpress.com/item/1005006112197135.html))

Other boards:

* [[BlueMicro840|Alternatives#bluemicro]] sells preassembled by the [BlueMicro Store](http://store.jpconstantineau.com/#/item/BMicro840) (open-source DIY, also Pro Micro-compatible).
* [[Seeduino XIAO BLE|Alternatives#xiao]] (non ProMicro, see [Corne-Xiao](https://github.com/lehmanju/corne-xiao), [Hummingbird](https://github.com/PJE66/hummingbird), [Kretsträd](https://www.reddit.com/r/olkb/comments/whqcsr/kretstrad_a_seeeduino_xiao_ble_based_34_keys/), [Slice 36](https://github.com/MReavley/Slice36), [Contest](https://www.seeedstudio.com/seeed-fusion-diy-xiao-mechanical-keyboard-contest.html), [Ergonaut One](https://github.com/ergonautkb/one). ([Store](https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html))
* [[If-Nano|Alternatives#if-nano]] (2-layer) by skxn ([GitHub](https://github.com/joric/if-nano)) and [[Mikoto|Alternatives#mikoto]] (4-layer) by zhiayang ([GitHub](https://github.com/zhiayang/mikoto)), not preassembled but PCBA-ready.

## Certification

Certification is a complicated topic, but the laws around complete products are unambiguous: anything you take out of the box, turn on, and use is supposed to have FCC/CE certification. This is not limited to wireless products — even wired keyboards have to be FCC certified and tested (FCC Part 15B). Using a modified antenna voids the certification for the whole product.

This board is not certified. Contrary to popular belief, putting an FCC-certified module on a board doesn’t make the whole product FCC certified. This is why most DIY boards (especially those that don’t use modules) are sold as “evaluation kits.” However, if you use an FCC-certified module, board certification may be cheaper ($2k–$5k instead of $8k–$15k).

Also you have to pay $8k (per product) to the Bluetooth SIG (upfront) to legally use the word Bluetooth (“BLE” isn’t free either, it falls under the same rules). Then you have to pay for multiple FCC tests, each test can run north of $2000. In the US, you can face substantial fines (up to $75,000/day) for failing to comply with FCC regulations.

Uncertified products sell, labeled as "Evaluation kit - not for resale". Keebtalk post: [your custom keyboard is probably illegal](https://www.keebtalk.com/t/your-custom-keyboard-is-probably-illegal-a-long-post-on-radio-interference-testing-regulations-and-keyboards/16104).

## FAQ

* Q. **Do RGB LEDs always draw battery even with the brightness turned off?**
* A. Yes, up to 1mA per LED, unless you use nRFMicro's built-in software VCC-off switch (supported by ZMK). Use it!
* Q. **How many free GPIO pins does nRFMicro have?**
* A. 28 free GPIO pins total (18 side pins, 2 XTAL/GPIO pins at the top, 8 through-hole pads at the bottom).
* Q. **Do you sell them?**
* A. No. It's a DIY project for kids. It's NOT suitable for mass production. See [[PCBA]] and [[Alternatives]].
* Q. **Do I still need TRRS cable for the wireless split keyboard?**
* A. No, it uses wireless link between the halves. Cables are supported too (no charging over TRRS though).
* Q. **What's the battery life?**
* A. 2 weeks on a 100 mAh battery, a year on a 2500 mAh battery (or 2xAA). Charger is built in.
* Q. **Is there a lag while typing?**
* A. BLE devices can reach a latency of 1.3 ms, so no, there's virtually no lag ([ZMK BLE - 7.5 ms, QMK - 8 ms](https://youtu.be/jWL4nU-vtWs)).
* Q. **Can it switch between bluetooth devices?**
* A. Both QMK and ZMK support at least up to 5 bluetooth profiles.

## Advanced FAQ

* Q. **Why there are no capacitors on the board (in the latest revisions)?**
* A. No room. It reuses capacitors from the bluetooth module (there are two large 4.7uF ones).
* Q. **Why the board is single sided, is it for the automated assembly?**
* A. It's NOT automated assembly compatible at all. It's just trying to be as thin as Pro Micro.
* Q. **Where to get footprints? I'm designing my keyboard specially for your controller.**
* A. Please stop. This board is nothing but a drop-in Pro Micro replacement, use Pro Micro footprints.
* Q. **What are the B+ and B-? Are they the same pins as RAW and GND?**
* A. Yes. It's 4.2V circuit for the battery. Make sure RAW and VCC are not shorted together on your keyboard.
* Q. **What are the EXT_VCC and EXT_GND? Are they the same pins as VCC and GND?**
* A. Yes. It's 3.3V output, software-controlled to save battery (RGB LEDs draw up to 1 mA each even when off).
* Q. **What are you using to render pictures for GitHub?**
* A. I used [kicadScripts](https://github.com/gregdavill/kicadScripts) both for pictures and gerbers, now I use [Kikit](https://github.com/yaqwsx/KiKit).
* Q. **Does it support Japanese solderless con-through (spring) pins?**
* A. Yes, nRFMicro through hole size is precisely 0.85 mm so they fit snugly (stay away of the boards with 1.0+ mm holes).
* Q. **Why it doesn't use internal LDO or internal DC-DC?**
* A. There was [nRFMicro 1.2](https://github.com/joric/nrfmicro/wiki/Archive#nrfmicro-12), with issues. I may use HV mode in future versions (with an external LDO for OLED/RGB).
* Q. **Could I power keyboard peripherals via internal nRF52840 LDO or via a GPIO pin?**
* A. Internal LDO is only 25 mA and GPIO is 15 mA, so it's not recommended. Use dedicated power bus (VCC pin).

## nRFMicro Features
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB (up to [v1.1](https://github.com/joric/nrfmicro/wiki/Archive#nrfmicro-11)) and Type-C, Li-Po charger and Bluetooth 5
* Runs full-featured QMK software (nrf52 fork) and ZMK, uses USB Mass Storage for firmware updates
* Runs true wireless split keyboards over Bluetooth, does NOT need TRRS cables or receivers
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial extension cables

## MCU comparison

Board | MCU | Architecture | Clock | Flash | RAM
---|---|---|---|---|---
nRFMicro | nRF52840 | 32-bit Cortex M4 | 64 Mhz | 1 MB | 256 kB
Pro Micro | ATmega32u4 | 8-bit AVR | 16 Mhz | 32 kB | 2.5 kB
Bluepill | STM32F103C8T6 | 32-bit Cortex M4 | 72 Mhz | 64 kB | 20 kB
Proton-C | STM32F303CCT6 | 32-bit Cortex M4 | 72 Mhz | 256 kB | 40 kB

## Size comparison

Board| Size (mm) | Comment
---|---|---
[nRFMicro-1.1](https://github.com/joric/nrfmicro/wiki/Archive#nrfmicro-11) | 18x33x6.35 | height is limited by double-sided SMT and topmount USB-C
[Proton-C](https://qmk.fm/proton-c/) | 18x33x4.80 | limited by topmount USB-C height
[nRFMicro-1.2](https://github.com/joric/nrfmicro/wiki/Archive#nrfmicro-12) | 18x33x4.50 | midmount USB-C, limited by shielding height
[Pro Micro](https://www.sparkfun.com/products/12640) | 18x35x3.75 | limited by topmount Micro USB height
[nRFMicro-1.3](https://github.com/joric/nrfmicro/wiki/Releases#nrfmicro-13) | 18x33x3.45 | limited by ceramic antenna and 1.6 mm PCB (no shielding)
[nice!nano](https://nicekeyboards.com/nice-nano) | 18x33x3.20 | limited by midmount USB-C for 1.6 mm PCBs
[nRFMicro-1.4](https://github.com/joric/nrfmicro/wiki/Releases#nrfmicro-14) | 18x33x3.20 | limited by midmount USB-C (0.8 mm PCB, no shielding)


<details>
<summary>Pictures</summary>

![picture-sizes](https://i.imgur.com/RJkMWJZ.jpg)

nRFMicro 1.2 with 1.6 mm PCB and midmount USB connector, shielding (on the last picture) adds 1+ mm so better remove it.

</details>

## References
* https://imgur.com/a/zUSlpPi (my album of nRFMicro pictures)
* [Adafruit Feather nRF52840 Express module reference hardware and schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* [Stretching a single sculpted set to two keyboards, not a problem](https://www.reddit.com/r/ErgoMechKeyboards/comments/e2tokc/stretching_a_single_sculpted_set_to_two_keyboards/) (reddit)
* [nrfmicro bluetooth hotswap numpad](https://www.reddit.com/r/MechanicalKeyboards/comments/ew83mk/nrfmicro_bluetooth_hotswap_numpad/) (reddit) ([Hardware](https://easyeda.com/andrew_8176/numbersetc)/[Firmware](https://github.com/chasingendgame/qmk_firmware/tree/chasingendgame/keyboards/numbersetc_ble)/[Pictures](https://imgur.com/a/JCkTms2))
* [Another BLE corne in the stable](https://www.reddit.com/r/ErgoMechKeyboards/comments/hs45rq/another_ble_corne_in_the_stable/) (A build by Lenbok, also [imgur album](https://imgur.com/a/IgRxhXj))
* [Hardwired Atreus50 wireless + hotswap](https://www.reddit.com/r/MechanicalKeyboards/comments/ii1xnl/hardwired_atreus50_wireless_hotswap/) (reddit)
* [wireless ortho 40% split](https://imgur.com/gallery/oM1E9ty) (imgur album)
* [nrfmicro board set](https://imgur.com/a/Gko7TXv) (testing radio signal, imgur album)
* https://habr.com/ru/post/566784 (Corne build guide, Russian)
* https://devpew.com/blog/corne-rus (Corne Bluetooth guide, Russian)
* https://youtu.be/EtowP7j7D5I Building an nrfmicro controller (by Keyboard Kitchen)
* https://www.tokopedia.com/ampastore preassembled nRFMicros spotted here
* https://likipiki.gitlab.io/posts/nrfbuild/ Build guide by @likipiki (russian)
* https://imgur.com/a/6Q52AY5 highres nRFMicro 1.4 pics (from [Reddit](https://www.reddit.com/r/ru_mechmarket/comments/1112s56/%D0%BF%D1%80%D0%BE%D0%B4%D0%B0%D0%B6%D0%B0%D0%B4%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D0%BA%D0%B0_%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D1%8B_nrfmicro_14/))
* https://github.com/ebastler/zmk-designguide awesome wireless hardware documentation
* https://kbd.news/Ripping-the-wires-out-of-relics-1800.html
* https://mechdb.net/keyboards?controller=Pro%20Micro (Pro Micro-based keyboards, may be dead)
