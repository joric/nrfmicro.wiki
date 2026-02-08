## Adapters

### UART Bluetooth HID Adapters

UART means you can control them from QMK as daughter modules to the wired controller. They understand a set of modem-like commands sent via the standard terminal (you just need a couple of free GPIO pins), handle Bluetooth pairing and send key codes via the Bluetooth HID protocol.

* QMK-compatible modules: https://beta.docs.qmk.fm/using-qmk/hardware-features/feature_bluetooth
* Turning HC-06 into RN-42 Bluetooth 2.0 HID module: https://imgur.com/a/1LHSR
* Turning HM-10, HM-11 into Bluetooth 4.0 HID modules: https://imgur.com/a/KWmz6
* Turning NRF51822 into Bluetooth 4.0 HID module: https://imgur.com/a/ej9hD 

#### Adafruit Bluefruit LE UART

It's probably also possible to use Adafruit Bluefruit LE UART Friend HID firmare for nRF51822:

* https://github.com/adafruit/Adafruit_BluefruitLE_Firmware
* https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/software
* https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend/hidkeyboard

### USB-to-BT Adapters

The USB host-based adapters are the last resort if you don't have access to the controller or do not want to open the keyboard. You could do much better with UART Bluetooth HID modules, as they don't use USB, they don't need 3.3V to 5V boost converter and much more battery friendly.
USB Bluetooth adapters are easier to use but the battery life is not good. You need either MAX3421e or PIC32 or STM32F105 for the USB host. Note some keyboards can work from 3V some won't even start (e.g. CM Novatouch needs 5V) so those adapters use 3.7V-5V DC-DC voltage booster for all the keyboards.

* GH60 thread: https://geekhack.org/index.php?topic=40514
* Imgur album: https://imgur.com/a/eIk8Y

![dirty_bullshit](https://i.imgur.com/Pawr7h9.png)

#### Handheld SCI

* Handheld SCI Bluetooth Keyboard Adapter, $39: http://handheldsci.com/kb

![sci1](https://i.imgur.com/QigDRCL.jpg)

![sci2](https://i.imgur.com/gsgf1hL.jpg)

There's also a new version (BT-500):

![](http://handheldsci.com/wp/wp-content/uploads/adapter_6.png)

![](http://handheldsci.com/wp/wp-content/uploads/arch_v5_1.png)


#### Taobao Adapter

* TaoBao Adapter, $20: https://world.taobao.com/item/542300386181.htm +$3 wakeup touch module https://world.taobao.com/item/548629862732.htm

Looks like there's no separate USB host (MAX3421E) on the PCB so that QFN controller could actually be STM32F105 (USB host and client) and the module on the rear side definitely looks like a CC2541 clone (I have a similar one).

There's also a funny thing, wake up touch module ($3) https://world.taobao.com/item/548629862732.htm Looks like people use it with the module above. According to the description you don't even need a physical button it's rather a proximity sensor (probably TTP223B based).

![taobao](https://i.imgur.com/rD3nOa2.jpg)

![taobao2](https://i.imgur.com/xzJtcMY.png)

#### USB2BT

Uses a standard Bluetooth dongle as Bluetooth HID. I have no idea how that works but apparently it works.
Uses PIC-32 as USB host. Firmware is closed source.

* USB2BT Adapter (PIC-32 based), $60: https://www.amazon.com/dp/B00PI7ZDOI/
* Schematics (japanese): http://sohta02.web.fc2.com/usb2bt.html
* Unboxing: https://www.youtube.com/watch?v=SRSyqky-WWk

![](https://i.imgur.com/xyvNatf.jpg)

![image](https://github.com/joric/nrfmicro/assets/852547/3ebc8cc4-6eb3-4c6a-b1a6-01b19d242d50)

![image](https://github.com/joric/nrfmicro/assets/852547/8abe5334-6eb6-4935-bb7f-fa5d8e63260f)

#### DIY HID Relay

This one is pretty cheap, recommended for starters. It uses $2 HC-06 module flashed into RN-42, $2 Arduino Mini and an $5 USB host Arduino shield.

Note you absolutely need an USB-host capable microcontroller such as MAX3421E, Atmega32u4 is USB-client only and can't work as a host.

* DIY HID Relay (Arduino Mini + USB Host Shield, MAX3421E based): https://hackaday.com/2016/09/04/convert-any-usb-keyboard-to-bluetooth/

![hid-relay-novatoucn](https://user-images.githubusercontent.com/852547/179070569-8f7c6fa7-09e7-4fd9-849a-37285ace6008.jpg)

![hid-relay-breadboard](https://user-images.githubusercontent.com/852547/179070352-be90cfa3-c9dd-4fb4-bcde-6c709a6e1c53.jpg)

USB Host Shield in question (costed about $5): https://www.aliexpress.com/item/32942427334.html

![usb-host-shield](https://user-images.githubusercontent.com/852547/168311998-17638e22-6120-48f3-9cb1-4192d5734930.png)

The battery doesn't last long because of RN-42 and 5V booster but you can try optimizing the firmware/using 3V power.

You can also make wired USB to QMK converter out of it:

* https://geekhack.org/index.php?topic=69169.0 (Hasu's USB2USB converter, costs $80)
* https://geekhack.org/index.php?topic=80421.0 (DIY from pro micro and USB host shield)
* https://testchamber.one/posts/qmk-usb-usb-converter (DIY instruction in Russian)

Also see the infamous GH60 thread: https://geekhack.org/index.php?topic=40514

#### Aliexpress adapters

##### Dongle Kit

"USB Keyboard Bluetooth 5.3 Converter Wired Keyboard To Wireless Adaptor Converter Bluetooth Module for DIY Keyboard Adapter"

Relatively cheap ($15), maybe cheaper than MAX3421E host shield and all the parts.

* Keyboard only: https://aliexpress.com/item/1005003539180801.html
* Keyboard+mouse: https://aliexpress.com/item/1005002351838917.html
* Video: https://www.youtube.com/watch?v=NLS1afRVkV8

(The second USB is for the power brick, see video above.)

![aliexpress adapter](https://user-images.githubusercontent.com/852547/190231188-4f8270e5-55d7-4500-8da2-7776be0a2ef9.jpg)

##### Conversion Kit

"2.4G And Bluetooth 5.3 Wireless Converter USB Wired Keyboard To Bluetooth Wireless Adaptor Adapter DIY"

A good conversion kit, from the look of it. Costs about $15 as well.

* https://aliexpress.ru/item/1005003718997070.html

![Seced5e7b4b7c4baa89a35e74ed099942O](https://github.com/user-attachments/assets/c27c9a25-67cf-4cc9-bafe-6f6230a52f0c)

#### WBT2-V4

WBT2-V4 convert wired keyboard to wireless, Mouse and keyboard sharer ([Reddit](https://www.reddit.com/r/MechanicalKeyboards/comments/7t6dix/convert_mechanical_keyboard_to_wireless/nb18eg6/))

* https://www.wscome.com/product/wbt2-v4-convert-wired-keyboard-to-wireless-mouse-and-keyboard-sharer/

![Screenshot 2025-08-28 041756](https://github.com/user-attachments/assets/f92711f4-7ccc-4f68-9c19-91ff21fbfe2a)

### USB-to-USB Adapters

These are NOT WIRELESS. Only listed for reference.

Those pass-through adapters allow to use QMK firmware on any USB keyboard. They usually use a dedicated chip for the USB host, MAX3421e (Atmega 32U4 doesn't have USB host, only USB client). 

#### Hasu USB-USB Converter

Made by Hasu. Uses MAX3421e for the USB host.

* https://deskthority.net/viewtopic.php?t=13976

![Hasu_USB-USB_Converter](https://github.com/joric/nrfmicro/assets/852547/d2499472-dd92-4b74-9d52-905f25a17e96)

#### VIA Software Module

Arrived on Aliepress in Oct 2023. Pretty small size. Costs about $20.

* https://aliexpress.com/item/1005005819074397.html

![photo_2023-10-22_07-25-53](https://github.com/joric/nrfmicro/assets/852547/ae72fe05-1a27-4c7d-b844-87fe6418a212)


## Misc

### STM32WB55

Not a board, but rather an STM32 microcontroller with BLE/ZigBee/Thread/802.15.4 support.

Two cores: Cortex-M4 (64 Mhz) and Cortex-M0+ (radio, 32 Mhz), USB, 1M Flash, 256Kb RAM.

* https://www.st.com/en/microcontrollers-microprocessors/stm32wb-series.html
* https://www.aliexpress.com/item/32989918160.html ($62 for P-NUCLEO-WB55 SDK).

Not widely available but have a higher chance to be merged into QMK (better licence than Nordic). Not QMK firmware tested. (Upd. Nope, not gonna happen, firmware blob license appears to be even funkier than Nordic's).

### CH582

* https://www.reddit.com/r/ErgoMechKeyboards/comments/16ufrsv/what_is_the_cheapest_wirelessbt_build_assuming/
* https://github.com/O-H-M2/qmk_port_ch582

_QMK has a CH582 port! It has BLE and there's a dev board for it on Aliexpress for about 2 bucks. That is, if you're willing to experiment since, as far as I'm aware, no keyboard has been designed with it and there's not a lot of users yet._

Also check out the dev board for this thing, it's Pro Micro sized, has USB-C but costs less than $2.

* https://aliexpress.com/item/1005004784988010.html

ZMK does not support them yet but there's some early Zephyr work for a similar SoC (CH56x):

* https://github.com/zephyrproject-rtos/zephyr/pull/64472

Last I looked, datasheets were basically "sorry, not documented" on the registers for BLE hardware. And 32KB of RAM on the CH582F would definitely be a challenge.

Seems like the WCH Bluetooth stack is supplied as a binary blob

* https://github.com/openwch/ch583/tree/main/EVT/EXAM/BLE/LIB

and various [functions](https://github.com/openwch/ch583/blob/main/EVT/EXAM/BLE/LIB/CH58xBLE_ROM.h#L4213) are just calls to the blob at some [address](https://github.com/openwch/ch583/blob/main/EVT/EXAM/BLE/LIB/CH58xBLE_ROM.h#L2539).

Also check out FAK firmware (reddit):

* https://www.reddit.com/r/ErgoMechKeyboards/comments/18p99d9/fak_firmware_adds_macros_sticky_mods_mouse_keys/

Also there is another firmware for WCH's low cost CH582 (see [#82](https://github.com/joric/nrfmicro/issues/82)):

* https://github.com/rgoulter/smart-keymap/tree/master/firmware/ch58x-ble-hid-keyboard-c
* keyboard using the CH582 (WeAct's core board): https://github.com/rgoulter/keyboard-labs/releases/tag/wabble-60-rev2024.2
* Example keymap (including layering, tap-holds, chords): https://github.com/rgoulter/smart-keymap/blob/master/tests/ncl/keymap-60key-rgoulter/keymap.ncl

### CC254x

You can unofficially (licensing is expensive) code/program a keyboard using CC245x modules (same as used in HM-10/HM-11).

* World's smallest keyboard: https://github.com/joric/cc2540-keyboard

Video:

[![World's smallest keyboard](http://img.youtube.com/vi/zbrPOiaEOTg/0.jpg)](https://www.youtube.com/watch?v=zbrPOiaEOTg)

### HHKB Pro 2

#### HHKB Pro 2 Pro Micro Mod

You can use this pinout to work with any Pro Micro-compatible module (nRFMicro, SuperMini, etc.)

* https://github.com/joric/qmk/wiki/hhkb_ble HHKB Pro 2 wireless mod (Pro-Micro based, so also could be wired)

There's also ZMK version for Nicenano, wiring is a bit different, uses only one side (top 2 pairs are crossed because GND).

* https://github.com/kanru/hhkb-nicenano-zmk

The battery life is decent, maybe 2 weeks on 2500 mAh, more with an optional motion sensor.

![zmk-nicenano-hhkb](https://user-images.githubusercontent.com/852547/179525907-a264173c-3d8a-4136-b62d-0f9a502b0f8a.jpg)


* You can make HHKB Pro 2 wireless with nRFMicro, Supermini or nice!nano https://github.com/kanru/hhkb-zmk
* There's a [[Holyot|Alternatives#holyiot-yj-18010]] based WIP by @4pplet available here https://github.com/4pplet/SHKB/releases/tag/A1_lite_mini_bt
* If you don't like DIY, buy TMK-based YDKB controller but it has issues, see https://github.com/joric/usb-c/wiki#issues
* Also see https://github.com/joric/qmk/wiki/hhkb_ble (My take on HHKB Pro 2 QMK firmware/nRFMicro)
* Also see [[Alternatives#hhkb-classic-wireless-mod]]

@kahru powers the entire HHKB switchboard through a GPIO pin in the high power sourcing mode at 3.3V (due to the fact that VCC cutoff requires a Kconfig change so you cannot control everything in the overlay). HHKB consumes 0.8W (about 1/5 of a laptop), nRF52840 LDO is 25 mA and GPIO is just 15 mA max, so that power configuration probably needs revisiting.

_I got the prototype board from @4pplet and I got it working. I figured out how to make Zephyr out-of-tree modules and define gpio nexus nodes in devicetree. Now the code is pushed to the renamed repo https://github.com/kanru/hhkb-zmk and most of the HHKB Pro2 kscan code is extracted to its own shield that can be reused by any boards easily._ ([discord](https://discord.com/channels/719497620560543766/781271311455748136/1173181698851225601))

![hhkb-board](https://github.com/user-attachments/assets/cc18a6ee-d646-4340-bb1e-b9af0fa66e8e)

#### HHKB Pro 2 Hasu Controller

* https://geekhack.org/index.php?topic=71517.0 
* https://www.reddit.com/r/HHKB/comments/ufikfr/hasu_hhkb_pro2_bt_where_can_i_find_one/

Really obsolete, has 5V DC-DC so it lasts for ~18h on 2500 mAh (YDKB lasts 2 weeks, RF dongle lasts even more).

#### HHKB Pro 2 YDKB Controller

HHKB Pro 2 YDKB controler from Yang/YDKB (I use that with an USB-C adapter). Very nicely done. Features USB-A hub. Doesn't need external leds, there are onboard status leds that shine through USB-A ports.

* https://aliexpress.com/wholesale?SearchText=ydkb+hhkb (search)
* https://github.com/joric/usb-c/wiki/YDKB (DIY USB-C adapter)
* https://imgur.com/a/fY6lVmt (album)
* https://ydkb.io/ (official configurator)
* https://hhkb.io/modding/controllers/ (documentation)

![ydkb-controller](https://github.com/user-attachments/assets/c97fd7da-71bd-44d7-a137-9f15c96e00e0)

![218138291-cf4d6b15-530b-4802-bd1a-2d507ca7336d](https://github.com/user-attachments/assets/98b01eff-befa-4e0c-96b5-c8cb5896a5f8)
![68747470733a2f2f692e696d6775722e636f6d2f685762503465662e6a7067](https://github.com/user-attachments/assets/f5e2c367-0f44-4bbb-84f1-8df9b1aba886)

Also sells as Eevee here:

* https://aliexpress.com/item/1005009579474243.html?sku_id=12000049520858619 _HHKB Pro2/JP Can Use Happy Flying Wireless Bluetooth Dual-mode Static Capacitance Keyboard PCB Costom Suitable for Giving Gifts_

![Screenshot 2025-11-21 185402](https://github.com/user-attachments/assets/9fba4b01-da24-4392-9f43-c5d7473d9296)

#### HHKB Pro 2 Taobao Module

Another module from Taobao:

* https://m.tb.cn/h.5Jzz3QhOqZgitwN?tk=KsUmW86gFm9

Uses nRF52840 and USB-C on board. Unfortunately, there's no USB-hub so you have to use stickers to cover the holes.

![photo_2024-01-28_16-51-26 (3)](https://github.com/joric/nrfmicro/assets/852547/0edf5e01-5df3-45f8-b199-e10ad501efdb)

wireless controller | rear view 
---|---
![photo_2024-01-28_16-51-26](https://github.com/joric/nrfmicro/assets/852547/7fac5bd2-8ea0-42ca-8a7f-969cf3dcff05)|![photo_2024-01-28_16-51-26 (2)](https://github.com/joric/nrfmicro/assets/852547/072cd26a-013e-443e-ac54-25983e8af3b2)

#### HHKB Pro 2 Ziyoulang Mod

* Brand Name ziyoulang
* Interface Type USB, Bluetooth, Bluetooth / USB (tri-mode: wired, BLE and RF Dongle)
* Battery Included (684080, 2800 mAh)

_HHKB wireless Bluetooth static capacitor keyboard three-mode wireless kit wired to Bluetooth 2.4G wireless customization_

* https://aliexpress.com/item/1005009606346026.html
* https://admin.jlc-code.com/pages/review/index?context=bo&traceCode=3mdzyaatx8wy

![0001](https://github.com/user-attachments/assets/f6cc1c07-6326-4dbf-87ff-79a1e8b6801f)

![photo_2025-11-19_14-29-05](https://github.com/user-attachments/assets/8d0a4a4c-7eaa-4167-a00c-26a4932f49f6)

### HHKB BT

#### HHKB BT Ziyoulang Mod

This may sound redundant but there is actually a replacement controller for HHKB BT (2016). It features better battery life, better connection and keymapping support. The firmware is proprietary Chinese, NOT ZMK. Possibly YMDK (Atmega32u4 + nrf51822 + Mass Storage bootloader). **Upd.** it's not YMDK, it's something else, completely different.

* https://aliexpress.com/item/1005009603640078.html
* https://admin.jlc-code.com/pages/review/index?context=bo&traceCode=3sfpw3a5sgm0 (documentation)
* https://hhkb.xorlink.com/how_to_ota (documentation)
* https://t.me/klavaorgwork/856203 (review)
* https://imgur.com/a/YYAOv My HHKB BT teardown

_HHKB Classic Static Capacitor Keyboard Custom Tri-mode Examination Retrofit Kit Bluetooth 2.4G Wireless One To Many Switching_

* https://aliexpress.com/item/1005009398511946.html?sku_id=12000048979950496

![S0f3622c610f54dd4b3ec82f92bfaedd8r jpg_640x640](https://github.com/user-attachments/assets/509b56b5-d31f-4565-856b-a62c185eb8fa)

Sadly it doesn't reuse the battery compartment at all, it uses a small Li-Po battery.
You can either try to add 2 [[14500 Batteries|Batteries#14500]] or remove the battery compartment altogether and cover the hole.

* https://imgur.com/a/YYAOv HHKB BT (2016) Teardown (Warning! Gore!)

They also sell HHKB Professional Classic Mod in the same lot.

### HHKB Classic 

#### HHKB Classic Ziyoulang Mod

* https://aliexpress.com/item/1005009603640078.html _HHKB Pro BT Capacitor Keyboard Kit 2.4G Wireless Tri Mode One-to-Many Switching Modification Accessory For HHKB Pro BT Classic_
* https://aliexpress.ru/item/1005008646459511.html _HHKB Pro BT Capacitor Keyboard Tri Mode Wireless 2.4G One-to-Many Switching Modification Kit Accessory For HHKB Pro BT Classic_

![Scb8609153244448692b6a63d9b52057dp jpg_640x640](https://github.com/user-attachments/assets/4a1f2ebf-7ecb-4a9c-925b-a559e2b674cb)

It's a little bit funny because HHKB Classic PCB has an unpopulated BT-module footprint, but it's apparently borderline impossible to reverse-engineer or replace Classic firmware with the firmare from HHKB Hybrid.

* https://imgur.com/a/hhkb-classic-hack-p9dWvM0 HHKB Classic hack by Hasu

![Screenshot 2025-11-19 133515](https://github.com/user-attachments/assets/3f984f90-21d4-43ff-b726-ef4a330254f8)

* https://shop125030347.world.taobao.com/ (seller)

#### HHKB Classic Taobao Mod

Something obscure from Taobao for HHKB Classic (two batteries, probably because there's no space for a single large battery).

* https://www.zfrontier.com/app/flow/ZlxXqkabX9JA
* https://item.taobao.com/item.htm?spm=a21n57.1.0.0.578f523csL2FmJ&id=715088039960&ns=1&abbucket=9#detail
* https://admin.jlc-code.com/pages/review/index?context=bo&traceCode=2zsi9pk8krgw documentation

board|receiver front|receiver back
---|---|---
![294517086-92d8f751-ff6c-4950-b322-1c81fbd5d079](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/294517262-a01c04d5-c88f-452b-9b73-6a6b80127aff.jpg)|![image](https://github.com/joric/nrfmicro/assets/852547/750c3d75-38b5-4c92-997b-5a8e07f19e69)|![image](https://github.com/joric/nrfmicro/assets/852547/090a1c55-9169-4f4a-a12a-149c3f16b846)

Looks like they never managed to solder BT module to the [existing spot](https://imgur.com/a/1LP15OS) and make it work. Too much reverse engineering.

### Bluetosis

Written by me. Not a hardware but rather nRF51822 firmware that supports both Bluetooth host and RF (Gazell) protocol. True wireless, supports custom RF receiver as well. **You can switch between Bluetooth and RF protocol in real time.** Originally written for Mitosis, hence the name. Left half is RF, right half is BT+RF. Does NOT support 24l01+ (Gazell only supported in nRF5x). Very early, experimental stage. Does not support keyboard matrix, direct pin only.

* https://github.com/joric/bluetosis
* https://github.com/joric/bluetosis/wiki

You can also try to finish my nrf51 QMK fork for nRF51822 MCUs but it never gets into upstream because QMK is shit scared of Nordic licensing terms.

* https://github.com/joric/qmk/wiki/nrf5x

![bluetosis](https://repository-images.githubusercontent.com/144367289/d28ddb00-1761-11ea-96f8-3e8996c8989d)

### RF Receiver

DISCLAIMER: I do not recommend any of that, there's [[ZMK]] dongle setup (nRF52-based) if you want a receiver for some reason.

* The Unifying Receiver uses nRF24LU1+ (single chip solution for compact USB dongles, 8051-based CPU with 16/32 kB FLASH, 512b RAM). It is possible to flash custom firmware on it, rendering it incompatible with Logitech devices.
* It is possible to communicate with nRF24LU1+ via Enhanced ShockBurst (ESB) protocol using nRF52832 chip (e.g. MX Master Mouse): https://devzone.nordicsemi.com/f/nordic-q-a/13878/any-advice-for-nrf52832-to-nrf24l01-communication
* **New!** There's a reverse-engineered Logitech-compatible firmware that works with the unmodified Logitech Unifying receiver: https://github.com/bilogic/logitech-unifying-device (uses ESP8266, NRF24L01+ and a 5v power board)

#### Spindle

A guy named [Spindle](https://www.reddit.com/user/_spindle) managed to flash unifying reciever (nRF24LU1+) with his own [TMK fork](https://github.com/ahtn/tmk_keyboard/tree/wireless/keyboard/split_keyboard). For the keyboard halves he used two 24l01+ and two 328p's as GPIO extenders for the keyboard matrix.

* https://www.reddit.com/r/MechanicalKeyboards/comments/57vf0w/photos_i_got_my_split_wireless_build_to_run_off_a/
* https://www.reddit.com/r/MechanicalKeyboards/comments/4r13ab/modification_my_3way_split_keyboard_setup/
* https://imgur.com/a/obCG2 (more pictures)
* https://github.com/ahtn/tmk_keyboard/tree/wireless/keyboard/split_keyboard

![image](https://external-preview.redd.it/e8GlBaCFuiRSTHX2nTZzSc8Gj6CJJBHda-gshYcPR0A.jpg?width=995&auto=webp&s=99dc55541627699d87bea8561e82d6f19d6c48cd)

#### Unigo66

There also were DIY attempts such as Unigo66. They used two Unifying receivers plugged in something like Hasu usb2usb adapter (Atmega32U4 + MAX3421e + USB hub) for the receiver part and two Logitech k230 (cheapest Unifying keyboards on the market, about $25 each) broken and looted for the transmitter part.

* https://geekhack.org/index.php?topic=97565 [GB] UniGo66 - The Ultimate Wireless Ergo

Unigo66 front view | Unigo66 PCB
---|---
![unigo-66](https://user-images.githubusercontent.com/852547/145695083-8cf41c85-c9a7-4ae6-b4cb-57af4d5703b8.jpg)|![unigo66](https://user-images.githubusercontent.com/852547/175961348-04cb65c0-36d3-40ee-93a8-5b0ec202fa20.jpg)

Since Unigo66 was made/sold in 2018/2019 before the articles about nRF24LE1 firmware dump came out, I tend to believe they resoldered the original chips from the donor Logitech keyboards.

* https://hackaday.com/2021/06/04/an-exercise-in-firmware-dumping-with-the-greatfet (dumping nRF24LE1)
* https://jamchamb.net/2021/05/29/dumping-k360-firmware.html

Video (This wireless split is wireless junk): https://youtu.be/pcNMLgUGfqg

[![](http://img.youtube.com/vi/pcNMLgUGfqg/hqdefault.jpg)](https://youtu.be/pcNMLgUGfqg)

TL;DR: it didn't go well, there were complaints about reception and signal interference. Ergonomics also was questionnable.

<details>
<summary>Unigo66 vs Ergodox (picture)</summary>

![Unigo66-thumbs](https://user-images.githubusercontent.com/852547/175958716-6ab9d136-9dd3-4a20-9eb2-131c705102ab.jpg)

</details>

#### WCorne

WCorne 2.4G spotted on Aliexpress. Uses nRF51822 for the halves but comes with a small receiver dongle, probably nRF24LU1+ based. 

* https://aliexpress.ru/item/1005008130501852.html

_CORNE V4 2.4G Wireless MX Mechanical Keyboard Hot-swappable Split Ergonomic 46 key Layout Support VIAL Software Key Mapping_

Looks like it uses classic Mitosis scheme but with a small receiver. A reddit user found a matching name, there's even a github but it is for the nRF51822-based receiver coupled with STM32, not nRF24LU1+ so the actual firmware is still kind of questionnable. It doesn't seem like hardware is matching (see [#3](https://github.com/KeyClicks/Split-Keyboard/issues/3)). 

* https://www.reddit.com/r/ErgoMechKeyboards/comments/1h6lxl8/corne_v4_24g_wireless_with_vial/mayb4mf/
* https://docs.keyclicks.ca/w-keyboards/w-corne
* https://github.com/KeyClicks/Split-Keyboard

Front | Back
---|---
![front](https://github.com/user-attachments/assets/1b55756a-db3b-4e47-868a-83c702ff9a32) | ![back](https://github.com/user-attachments/assets/26dac7b5-7a69-428a-bcbe-46bff2e1f099)

#### Keychron

Keychron somehow managed to introduce 24G protocol in ZMK but it was not merged into master at the time. It links `lib_nrf_esb_24G.a` apparently as a binary blob ([ESB](https://docs.nordicsemi.com/bundle/ncs-latest/page/nrf/protocols/esb/index.html) is Enhanced ShockBurst, Nordic protocol used by Logitech).

* https://github.com/Keychron/zmk/tree/keychron_bpro/app/src/24G
* https://github.com/Keychron/zmk/blob/keychron_bpro/app/boards/shields/keychron/keychron.zmk.yml

```yml
outputs:
  - usb
  - ble
  - 24G
```

## Dongles

ZMK Supports Dongle scheme for 3 controllers (host + 2 halves). It's a little bit more battery friendly (up to a month on a 100 mAh) than a battery-powered BT host (up to 7 days).

### Prospector

For the dongle you can just use SuperMini with an USB-C pigtail and/or 3D-print a case.

* Firmware: https://github.com/carrefinho/prospector-zmk-module
* Hardware: https://github.com/carrefinho/prospector

_Prospector is a desktop ZMK dongle with full color LCD screen._

* Seeed Studio XIAO nRF52840 (or Nice!nano/SuperMini with a modded case)
* 1.69-inch IPS LCD screen with curved cover glass (Waveshare LCD Display Module with Touch)
* Auto brightness with ambient light sensor (APDS9960)
* 3D-printed case with externally accessible reset button

![prospector_hero2](https://github.com/user-attachments/assets/418e76aa-c979-429c-bbc3-7d4119ebfc66)

There is also a Pro Micro-sized prospector case in case you don't want to buy a XIAO:

* https://github.com/tokyo2006/prospector-zmk-module/blob/support_nicenano/stl/Back.stl

![image](https://github.com/user-attachments/assets/248d60fa-54df-459c-a068-42ab04de535a)

### Cygnus

A case in a shape of a vintage Apple Macintosh.

* https://github.com/rain2813/zmk-cygnus-oled

Hardware:

* 1.3-inch I2C OLED display
* Any small reset button
* nrf52840 nice!nano

![cygnus_dongle](https://github.com/user-attachments/assets/b2b4f4ed-c5ca-485e-9648-35becb88ed25)

### Other Dongles

A bunch of similar-looking dongles with mounting holes and wiring for a reset button, OLED screen and and a 3D printed case.

* [ZMK Dongle Display](https://github.com/englmaxi/zmk-dongle-display) by @englmaxi
* [Dongle ZMK](https://github.com/dohn-joh/dongle-zmk) by @dohn-joh
* [Cyberdeck](https://github.com/rafaelromao/keyboards/tree/main/stls/Dongle) by @rafaelromao
* [Dongle PCB](https://github.com/spe2/zmk_dongle_hardware) by @spe2
* [Redox](https://makerworld.com/en/models/242951) by @rurounikexin
* [sai44 Dongle](https://github.com/leafflat/sai44/tree/main/STL/Dongle) by @leafflat
* [ZMK Display Dongle](https://makerworld.com/en/models/496738) by @yingeling
* [ZMK Nice Nano 128x64 OLED Dongle](https://www.printables.com/model/1207682-zmk-nice-nano-128x64-oled-dongle) by @James_909973

You can also buy a 3d-printed one on Aliexpress (Fallbreeze Store), ready to go:

* https://aliexpress.com/wholesale?SearchText=nrf52840+dongle+oled

![Sbed8deba571647b199ec6205997e4890S](https://github.com/user-attachments/assets/fe9ed1e2-de7c-4b39-b505-fb161a86ddbb)

You can also try looking for other small size nrf52840 adapters on Aliexpress, akin to the official [nRF52840 Dongle](#nrf52840-dongle):

* https://aliexpress.ru/item/1005008309319599.html Dongle-shaped NRF52840 Bluetooth 5.3 adapter
* https://www.aliexpress.com/item/1005004744954818.html
* https://www.aliexpress.com/item/32950640108.html
* https://www.aliexpress.com/item/1005006390144104.html

Front | Back
---|---
![image](https://github.com/user-attachments/assets/a135bb52-501e-4c1f-82c9-b10e02cc4def) | ![image](https://github.com/user-attachments/assets/0ac4cc47-8ac0-4f62-a997-0b913f00feb1)

