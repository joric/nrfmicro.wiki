## Pro Micro Compatible

### SuperMini NRF52840

* **This is the best nRFMicro replacement, has ESD decoupling, and costs only $3. I strongly recommend buying it.**
* **New!** There's a reverse-engineered open-source version here: https://github.com/sasodoma/nrf52840-promicro (via [#80](https://github.com/joric/nrfmicro/issues/80))
* You may prefer [[nice!nano v2|Alternatives#nicenano-v2]] (similar schematics), but it's not cheap ($25): https://nicekeyboards.com/nice-nano

<details>
<summary>This is the best value, but may have reliability issues (click to expand)</summary>

<hr>

**Reliability Issues**

_I've purchased plenty of [Supermini boards](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) that I use for development but I would never trust them for use on a real keyboard. The working theory is that they're so cheap because they're using salvaged parts. You're essentially playing Russian roulette with whether they'll be functional on arrival, and whether they'll fail unexpectedly in the future. I ordered a couple last week and they came with chips that were manufactured in 2018 (evident by the 18XXXX on the third line of the chip)._

_On this particular unit, the current leak has been fixed. Another unit from a few weeks ago still had the same leak problem. Generally you don't know which batch your order is coming from._

_Many people have also observed issues with the 32.768kHz crystal. If you recognize that the crystal is problematic, it's easy to fix with a [small firmware change](https://zmk.dev/docs/troubleshooting/connection-issues#mitigating-a-faulty-oscillator). However the issue there is that when it's not working, there aren't obvious signs that it's the crystal aside from being told by someone here on Discord._

-- [@xudongz](https://discord.com/channels/719497620560543766/763848253996793856/1288510756249407564)

<hr>
</details>

AKA "ProMicro NRF52840" ([since 28 Sep 2023](https://www.nologo.tech/product/otherboard/NRF52840.html)). Uses ceramic antenna. Features ESD protection chip, battery charger (LTH7R or TP4054 in SOT-23-6), external 3.3V LDO with EN pin ([ME6217C33M5G](https://www.reddit.com/r/ErgoMechKeyboards/comments/16q5b2c/supermini_nrf52840_a_6_nicenano_20_compatible_mcu/k3pj764), marked J2WD). Works in ZMK as nice_nano_v2.

* Wiki: http://wiki.icbbuy.com/doku.php?id=developmentboard:nrf52840
* Also from this manufacturer: [[SuperMini NRF52840 Zero|Alternatives#supermini-nrf52840-zero]], [[nRF52840 Core Board|Alternatives#nrf52840-core-board]]
* Stores: [Taobao](https://item.taobao.com/item.htm?spm=a21dvs.23580594.0.0.1d293d0dUkJbBi&ft=t&id=729260528560) |  [Aliexpress (official)](https://www.aliexpress.us/item/1005006035267231.html?gatewayAdapt=glo2usa) | [Aliexpress (TENSTAR) (red boards recommended)](https://aliexpress.com/wholesale?SearchText=tenstar+nrf52840) | [Aliexpress (search)](https://aliexpress.com/wholesale?SearchText=supermini+nrf52840)
* Blacklisted stores: [WCMCU](https://aliexpress.ru/item/1005006343285322.html) and [A+A+A](https://aliexpress.ru/item/1005007383270623.html) - sell wrong (1.2mm PCB) connectors - [[1](https://t.me/klavaorgwork/716705)] (30 pcs batch), [[2](https://t.me/klavaorgwork/712443)], [[3](https://discord.com/channels/719497620560543766/1157825408130101349/1344675564857983090)].

**Issues**

* LED colors are swapped, RED is Bluetooth (user LED), BLUE is charger, should be vice-versa. Still an issue in March 2025.
* Voltage divider ([P0.24](https://github.com/joric/nrfmicro/issues/80#issuecomment-3123396908)) is unpopulated. VDDH switches to 5V so there's no way to measure battery on charging (see [#80](https://github.com/joric/nrfmicro/issues/80)).
* ~~Higher leak than nin/nrfmicro, 700uA with VCC off vs 20uA. (wrong pull-up resistor, see [reddit](https://www.reddit.com/r/crkbd/comments/16teax1/supermini_nrf52840_development_board_compatible/))~~ ([factory-fixed in Apr 2024](https://discord.com/channels/719497620560543766/1157825408130101349/1228533671972311060)).
* Some late batches use regular silicon diodes instead of schottky diodes (60 uA leak instead of 4 uA), see [#85](https://github.com/joric/nrfmicro/issues/85).

**Pictures**

![SuperMini-top-view](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/295010223-f64d5df7-c4ed-48b8-a9a8-abf54e014791.jpg)

![supermini-pin-diagram](https://github.com/user-attachments/assets/8fc50cbb-536a-4185-a960-727f5324044a)

_There's also [pinout](https://github.com/user-attachments/assets/4567656d-e718-477b-ab04-8e05fe615093) by [@pdcook](https://github.com/pdcook), see https://github.com/pdcook/nRFMicro-Arduino-Core, also see [#77](https://github.com/joric/nrfmicro/issues/77) - pin naming issue_

#### SuperMini Features

* Supports charger boost jumper (100mA to 300mA) on the back side (0R resistor, 0402 footprint).
* Supports [Japanese con-through spring pins](https://github.com/joric/nrfmicro/wiki/Sockets#spring-pin-headers) and they hold pretty well. ([photo](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/275974277-5cc21074-9c02-4236-a2ba-24789eba6d81.jpg)) ([video](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/276197738-43bc9e0d-7ce6-426c-8fa6-b85e37c6c367.mp4))
* Supports VCC cutoff control (set P0.13 to low to turn VCC off).

#### SuperMini Schematics

Official schematics (2024-09-29, from https://chat.nologo.tech/d/80/14):

![O1CN01dX5XEt1lwSylaBst7_!!3009214883](https://github.com/user-attachments/assets/d7677766-b7f8-4553-a797-351a2c46f49b)

#### SuperMini Issue Fixes

Earlier batches had 5.6K pull-up resistor. Setting the power pin to GND resulted in 700 uA leak (n!n schematics for reference):

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/275300159-61df41cd-d453-45be-ab43-694896cd5dce.png)

Why the resistor leaks? Because (and only) when VCC-cutoff is enabled (POWER_PIN is set to GND), it shorts VDDH and GND.

You can desolder resistor on the picture AND/OR replace it with 10M. It works fine without the resistor (it's there to pull VCC control pin up when it is uninitialized, so it mostly matters during boot time). Desoldering or replacing the resistor brings quiescent current from over 700uA to under 20uA. Later (post-April-2024) batches already have it replaced with 10M. 

<details>
<summary>Seller's description and pictures (click to expand)</summary>

![Sbd991c4c0fa24292818ae72e4d1f8cb6g](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/295010700-fceee5d3-37af-42c8-9759-53afc24bb667.jpg)

High resolution photos of the board:

* https://imgur.com/a/WVsA1NP
* https://imgur.com/a/s3ZNuny

</details>

<details>
<summary>Non-essential issues and updates (click to expand)</summary>

* August 2024 revision has a new LDO. It's either RT9013-33GB or TP2028-3.3YN5G.

1|2|3
---|---|---
![photo_2024-08-30_02-22-27](https://github.com/user-attachments/assets/565312c2-2e82-47ea-9d84-0697b55f38a4)|![-2147483648_-213062](https://github.com/user-attachments/assets/41629ddb-07e7-40d5-962f-004e80d23a8b)|![photo_2024-08-30_02-25-08](https://github.com/user-attachments/assets/405f3af7-8ce2-4953-b4ee-e36011abca44)

* April 2024 revision has 10M pull-up resistor, no leak issues anymore (see [ZMK discord](https://discord.com/channels/719497620560543766/1157825408130101349/1228533671972311060))

It's possible to reduce leak by replacing the pull-up resistor. Old revision reused 5.6K CC resistors to save on parts, see https://t.me/devAlphaSierra/460 (also see ZMK discord [here](https://discord.com/channels/719497620560543766/1157825408130101349/1168742350680494101)). 

It is about 3.6V/5.6K ~ 0.650 mA just from this resistor alone. 10M resistor works too (lower current, same voltage) it only affects gate saturation time (t=R*C), which is negligent (picoseconds), leak will be 3.6V/10M ~ 0.36 uA.

Piece of the original schematics ([discord](https://discord.com/channels/719497620560543766/1157825408130101349/1175776962644557864), [forum](https://chat.nologo.tech/d/80/5)), it's the original resolution:

![image](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/284975845-05560237-1097-4598-8443-7dacbcd23dd2.png)

The pinout is the same as Nice!nano V2, but with a different (LTH7R) Li-Po charger. Nice!nano uses BQ24072 and when it charges, VDDH is battery voltage +0.2V so it raises as battery charges, Supermini voltage may differ.


Got my 2 boards November 30, 2023 ([image](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/286828912-f2f975de-7e36-4639-a282-04576a979515.jpg)). Shipping took 19 days. Link is dead by now, use Aliexpress search. _"ProMicro" and "NRF52840" silk on the back. Bootloader shows NICENANO label on double reset, looks like stock nicenano bootloader. LEDs are swapped (Red is bluetooth, Blue is charging). 5.6K pull-up resistor between power pin and VDDH._

Also colors are messed up. Rapid blinking is charger LED (supposed to be red), slow blinking is user LED (supposed to be blue [video](https://github.com/joric/nrfmicro/assets/852547/4e38f0fe-e59a-4019-854e-fe07597272c2)). You could swap the LEDs using a hotplate or a soldering iron, preserving the polarity.

</details>

<details>
<summary>You can try reballing and re-soldering dead MCUs with 0.2 mm balls and a soldering fan (click to expand)</summary>

<hr>

![photo_2025-07-16_23-23-17 (2)](https://github.com/user-attachments/assets/f0018bfa-7cf3-4b0a-86de-aa67d7dd9d87)

_If you happen to get defective Chainnano chips and you have enough free time or just want the challenge, you can revive them by replacing the controller._

_These didn’t die from detachment or a dead bootloader — the chips themselves failed._

_The controller itself costs around 70 rubles, not including shipping. It’s soldered with 0.2 mm balls. You flash the NiceNano bootloader onto it, and off you go._

_It takes about 30 minutes per chip if you’re casually working on it while listening to a podcast or something. I used leftover balls from a Lancet for the center._

_Ideally, if you’re doing this more than once, it makes sense to order a stencil from JLCPCB or similar — the package is unique, and you won’t find such a stencil readily available._

-- [Telegram](https://t.me/klavaorgwork/796569)

* Cheap nRF52840 MCUs to replace: https://aliexpress.com/item/1005008659267040.html

<hr>

</details>

#### SuperMini nRF52840 Red

2024-09-24 Red Superminis spotted in the wild.

_Last two Superminis I bought from Tenstar had the 10M resistors (battery performance while in deep sleep was ok, I didn’t measure resistance though), so I think the chances are pretty high._ ([Discord](https://discord.com/channels/719497620560543766/1157825408130101349/1289856727759716363))

* https://aliexpress.ru/item/1005007738886550.html
* https://aliexpress.ru/item/1005008099333183.html

Ships in bulks, 2 pcs for $5.34, 4 pcs for $10.68 (~$2.67 a piece). Shipping may vary.

Features the same schematics and the same SMD antenna as on the old model it's just red on red.

Red Superminis also feature updated LDO regulators marked S2LC (possibly ME6211) [[1](https://discord.com/channels/719497620560543766/763848253996793856/1357218949229449236)], [[2](https://www.reddit.com/r/esp32/comments/1j8cbjv/esp32_super_mini_board_series_what_low_dropout/)].

![IMG_4988](https://github.com/user-attachments/assets/7d8bface-6e23-4683-b79e-dbee0c45aacf)

Black TENSTAR boards feature 600K resistors. LED's are still swapped though ([Telegram](https://t.me/klavaorgwork/719376)). No TENSTAR branding.

Front | Back
------|-----
![front](https://github.com/user-attachments/assets/4bc130af-d80e-4d19-9b74-c8f837900877)|![back](https://github.com/user-attachments/assets/464b85df-043e-4e6a-a533-05788d415119)

* 2025-03-02: Black/Red TENSTAR boards have 500k+ resistors so there is almost no leak (3.3V/500k = ~6uA) ([discord](https://discord.com/channels/719497620560543766/1157825408130101349/1345797649361535067)).
* 2025-07-14: 6 out of 18 black TENSTAR boards ought to be faulty, so beware ([Telegram](https://t.me/klavaorgwork/795351)). Red all good.

### 52840nano

#### 52840nano V1

<details>
<summary>Archived (click to expand)</summary>

Sometimes erroneously referred as SuperMini V2, but it's a totally different board from a different manufacturer. Has LPS BMCU3 (LP4057 Battery Management Chip in SOT23-6), a 6-pin ESD protection chip and no external LDO (routes VDDH voltage directly to EXT_VCC). Works with nice_nano_v2 board definition.

* https://aliexpress.com/item/1005006112197135.html (New!)
* https://item.taobao.com/item.htm?spm=a230r.1.14.34.70a713ce8xCC6X&id=714225655665&ns=1&abbucket=9#detail/

As explained in the Taobao lot, there are two batches, one with a refirbished/relabeled MCU (cheaper).

![nrf52840nano](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/275374730-115b3e15-d356-4666-9223-c8a2d93a2486.jpg)

Issues:

* Revision 3.2 has two blue LEDs instead of red/blue ([video](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/277726747-6ce3a881-7674-4542-a687-b8e0d0fd4a27.mp4)).
* There's no EXT_VCC control and no pull-up resistor, so it leaks less if there's no peripheral. However it will leak IMMENSELY with RGB/OLED on the power bus, e.g. 28 LEDs (even turned off) leak 28 mA and kill 100 mAh battery in 3 hours.
* VCC output is unregulated (no external LDO), so we get 4.5V from VUSB after the diode, and up to 4.2V from the battery ([image](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/276870936-bc4711b2-a260-475f-a6f0-7f24b5b9008d.jpg)). It WILL burn your peripherals if they are not 5V tolerant (don't hook expensive Nice!view displays to it).
* Uses voltage divider instead of sensing on VDDH, you need to use ZMK software patch, or the level would be off:

```
If you want the power detection to be more accurate, add a line of code for power detection in the device tree.
vbatt:vbatt {compatible = "zmk, battery-voltage-divider";label = "BATTERY";
io-channels = <&adc 2>;
output-ohms =<2000000>:
full-ohms = <(2000000 +806000)>;pintopin compatible promicro
```

front | back
---|---
![photo_2023-07-27_15-52-33](https://github.com/joric/nrfmicro/assets/852547/db0f3f7e-7e11-4edf-8acc-4cdc738eb0c3)|![photo_2023-07-27_16-59-44](https://github.com/joric/nrfmicro/assets/852547/791a9018-bc59-43b4-8581-0e667dbda448)

More pictures: [52840nano](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/288345020-547a4f99-bb3e-4e50-b397-ee9d7c01785b.jpg)

</details>

#### 52840nano V2

This board is pretty good, it's on par with SuperMini with even more GPIO pins.

52840nano edition with voltage regulator on board (there's a nice!nano v2 compatible VCC on/off function with active pin high on P0.13), and 3.3V on VCC pin. Check pictures before buying (note an extra SOT23-5 package). It also provides more GPIO pins than SuperMini. First noticed 2024-07-10 ([discord](https://discord.com/channels/719497620560543766/1260555272414298293/1260555273970389094)).

Aliexpress US sells basic version for $3.90, IPEX antenna version for $5.63. Though prices start from ~$11 after logging in.

* https://www.aliexpress.us/item/3256805975015643.html (us)
* https://www.aliexpress.us/item/3256806028890415.html (us sold out)
* https://aliexpress.ru/item/1005006161330395.html (~$9 + $3 shipping)
* https://aliexpress.ru/item/1005006652844693.html (~$6, IPEX antenna only)

The marking says Vebo (or Veto?). P-FET is NCE3407, charger is LPS BMEm1 (LP4057), 3.3V LDO is VAXC (AP2122).
LEDs are blue and green, with the blue slowly "breathing" and the green flashing a couple of times a second. Must be user and charging LEDs accordingly.

Front | Back
---|--
![vebo_front](https://github.com/joric/nrfmicro/assets/852547/c114712b-92fc-4471-ac33-60b79ea608f7) | ![vebo_back](https://github.com/joric/nrfmicro/assets/852547/f3be892f-cc3b-4e38-b0a4-6aadf981d6cc)

SMA (IPEX) connector version, no ceramic antenna on board:

![vebo_sma](https://github.com/joric/nrfmicro/assets/852547/e47b3899-5721-4b98-b987-112f94124abb)


### Nice!nano

Pro-Micro compatible. Uses midmount USB-C connector. Has nRF52840 soldered on board. Built in Li-Po charger (MCP73831-based in V1). Has 3+ extra GPIO pins. Has external XTAL. Runs ZMK firmware. Closed source hardware (based on the reference nRF52840 QIAA layout with the PCB antenna). The board height is about 3.2 mm (0.55mm thinner than Pro Micro).

* https://www.reddit.com/r/MechanicalKeyboards/comments/fzlfy8/fully_wireless_lily58_pro/
* https://imgur.com/a/OWH4Cym (images)
* https://discord.gg/CHd6hUy (discord)
* https://redd.it/gsszq7 (the final IC posted on r/mk, 29 May 2020)
* https://redd.it/gst1n6 (IC posted on r/mm)
* https://nicekeyboards.com (shop)
* https://docs.nicekeyboards.com (documentation)

#### Nice!nano V1

<details>
<summary>Archived (click to expand)</summary>

Build log:

* [2020-04-12](https://discord.gg/CHd6hUy), _I just ordered v0.2 with a fixed power system from my PCB maker. I expect to get them in a month... Maybe. I'm currently using two of these to type on a split Lily58 Pro wirelessly-sort of. The firmware I'm using is a modified version of QMK that has a lot of shortfalls. If v0.2 turns out good, and I have a base level firmware working, I will start a group buy._
* 2020-04-23, Nice!nano 0.2 is finished (features external 3.3V AP2112 LDO).
* 2020-04-25, Nice!nano 1.0 design exposes 21 pins via thru hole and 2 extra pad pins on the back for a total of 23 pins (changed the pin layout of 009, 010, 106, and 104).
* 2020-05-29, the final, more public IC posted to r/mk and r/mm.
* 2020-06-20, GB started and finished. 1000 boards sold in about 2 hours.

![](https://i.imgur.com/zwSb4ak.jpg)

![](https://i.imgur.com/rox9dad.png)

![](https://i.imgur.com/YtlqYUY.png)

* Schottky diode: PMEG4010ESBYL in DSN1006-2 package (up to 1A)
* Charger: LN2054Y42AMR (code 2YL6, up to 500 mA charging current)
* Regulator: AP2112K (code G3P, up to 600 mA, leaks 55uA), you can replace it with XC6220 (up to 1A, leaks 8uA)
* P-MOSFET: DMP2088LCP3-7 in X2-DSN1006-3 package

</details>

#### Nice!nano V2

* https://discord.com/channels/675924128108118016/698923975002292245/862840289835614268
* No battery voltage divider, but BQ24072 provides battery voltage on VDDH pin (adds 0.2V while charging).

Schematics has BQ24075 (shows 5V while charging) but it always been BQ24072 since the second batch ([@Nicell](https://discord.com/channels/719497620560543766/1157825408130101349/1368310352852422786)).

Nice!nano v2 schematics and pinout: https://nicekeyboards.com/docs/nice-nano/pinout-schematic

![pinout-v2](https://github.com/joric/nrfmicro/assets/852547/90c4191b-288d-408e-807a-1830091e33ce)

![image](https://user-images.githubusercontent.com/852547/126173110-567e52e8-c17b-4cf4-972f-d72eefa814dd.png)

### Puchi-BLE

Officialy endorsed preassembled nRFMicros (version 1.4+ with a built in hardware switch).

* https://keycapsss.com/keyboard-parts/mcu-controller/202/puchi-ble-wireless-microcontroller-pro-micro-replacement

![puchi](https://github.com/joric/nrfmicro/assets/852547/8c67d6ae-08ff-42c7-ad39-172c28953114)

### BLE-Micro-Pro

A board that started it all. Runs QMK firmware (open source [nrf52 branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)). Pro-Micro compatible. Uses [Lairdtech BL654](#lairdtech-bl654) module, assembled board sells for about $36. Schematic is open, but no PCB gerbers available for this board. Very hard to assemble at home, the module has a lot of small underside pins. A single 32Mhz 4-pin oscillator on the module, no external XTAL. Does NOT have a battery charger.

* https://nogikes.booth.pm (Online shop, sells for 4000 JPY, about $36)
* https://yushakobo.jp/shop/ble-micro-pro (online shop, sells for 4000 JPY)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/blob/master/schematic.pdf
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52
* https://discord.gg/MqufYtS (Ble-Micro-Pro Discord channel, ask @_gonnoc)

Currently ships with midmount USB-C and a preinstalled bootloader (BLE-Micro-Pro Default Firmware, see [[QMK#BMPAPI]]) that allows editing keyboard layouts and keyboard options via text files on the internal USB drive.

![](https://i.imgur.com/NcWXZKb.jpg)

### BlueMicro

Forked from nRFMicro design by [jpconstantineau](https://www.reddit.com/user/jpconstantineau) (formerly nrfMicro v2). Adds a separate battery measuring circuit. Same set of pins. Same voltage regulator (no high voltage mode). Has 32kHz crystal on board. Non-reversible.

![](https://i.imgur.com/LsdHpVc.jpg)

* https://store.jpconstantineau.com **you can buy preassembled boards here** (new!!!) 
* https://github.com/jpconstantineau/NRF52-Board (open source for now, follow the updates)
* [Live Build: a nRF52840 with the form factor of a Pro Micro!](https://www.youtube.com/watch?v=ZUOJoJSWu-E) (Youtube)

_I took Joric's first design of the nrfMicro and made my own adjustments to include the features of the BlueMicro.  I used 0402 components and a super tiny mosfet. It includes an on-board LiPo charger.  This is a simple two-sided board.  My next iteration for this board will replace the mosfet by a slightly larger one and all 0603 components and will probably use a 4 layer board._

_I tested it with Adafruit's Arduino library and bootloader and it works.  Flashing to it once a program has been uploaded it tricky and best done by re-flashing the bootloader._

* Voltage regulator: AP2112K-3.3V (SOT-23-5)
* Power source selector mosfet: LP0404N3T5G (SOT-883)
* Power source selector diode: B140WS-7 (SOD-323)
* Battery management IC: TP4054ST (SOT-23-5)
* Battery voltage divider: 800K/2M (0402)

<details>
<summary>Media (click to expand)</summary>

![](https://i.imgur.com/Z1mztTU.jpg)

![](https://i.imgur.com/iKchMsk.jpg)

![](https://i.imgur.com/W4JH1WF.jpg)

Video about assembling those boards:

[![](http://img.youtube.com/vi/ZUOJoJSWu-E/maxresdefault.jpg)](https://youtu.be/ZUOJoJSWu-E)

Recent video about wireless Corne using those boards:

[![](http://img.youtube.com/vi/CpmQc1aTDpA/maxresdefault.jpg)](https://youtu.be/CpmQc1aTDpA)

</details>

Also check out recent videos: 

* https://www.youtube.com/channel/UCFpGp4hHe03nvF9c8_gF_jA

There are also old Bluemicros that do NOT support wired connection (uses nRF52832-based E73-2G4M04S1B module, so no hardware USB on the board), but have Li-Po charger on board (USB is used only for charging). Runs its own firmware but it's possible to run full QMK (nrf52 branch) on it, see [jian_bm](https://github.com/joric/qmk_firmware/wiki/jian_bm). The board is much longer than a regular Pro Micro so it's not really suited for the small keyboards such as Corne and Jian (Iris is fine). No indicator LEDs.

* https://github.com/jpconstantineau/NRF52-Board (hardware)
* https://github.com/jpconstantineau/BlueMicro_BLE (firmware)
* https://github.com/joric/BlueMicro_BLE/tree/joric-nyquist (my branch for Nyquist)
* https://github.com/joric/qmk_firmware/wiki/jian_bm (alternative firmware)

There also new BlueNano boards in the repository but they still don't support USB connectivity (nRF52832-based).

![](https://i.imgur.com/rNmEYr4.jpg)

### Bluephage

Announced 20 Dec 2020 by https://www.reddit.com/user/SouthPawEngineer. Longer than Pro Micro (extra 2 rows of pins at the bottom) so it might not fit Corne. Uses mid-mount USB-C connector. Has battery gauge (probably LC709203 because it's the only one I found supported by CircuitPython). Has 2Mb SPI flash on board. Has regulated 3V with power switch on VCC pin and unregulated 5V/4.2V output on a RAW (?) pin. Not sure what does SW pin do. 

* https://www.reddit.com/r/olkb/comments/kh5g9n/meet_the_bluephage_express_a_bluetooth_keyboard/
* https://www.reddit.com/r/MechanicalKeyboards/comments/kh58vn/meet_the_bluephage_express_a_bluetooth_keyboard/

![](https://i.imgur.com/7hOzJg4.jpg)

### Mikoto

Mikoto is a new ready to manufacture open-source PCBA alternative to nice!nano.

* https://github.com/zhiayang/mikoto

You can't really buy Mikoto at the moment, only assemble by hand. There are no production/placement files in the latest revision.

* 2021-06-08 zhiayang @ discord: [most things seem to work, including bluetooth but looks like the antenna needs tuning](https://discord.com/channels/675924128108118016/718847575234445453/851478675811205150).

It's a 4-layer 1.6mm board with ENIG plating (JLCPCB has a bunch of weird restrictions - no 0.8mm for 4L, and no ENIG for 2L 0.8mm) following reference config 4 with the high voltage mode. All elements are 0402 or bigger (though JLCPCB has a bunch of [0201](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=c270781) elements now). Costed about $80 for 2 pcs. The name is みこと in Hiragana, (Mikoto, it's a character from [Railgun](https://en.wikipedia.org/wiki/A_Certain_Scientific_Railgun)).

Midmount connector was soldered at home because JLCPCB didn't have those connectors (now they do, search for [C168688](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=C168688) or [C168689](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=C168689) for 1.6 and 1.0 mm accordingly). 

**Upd:** It's open source now: https://github.com/zhiayang/mikoto looks like antenna is okay.

More pictures: [front](https://i.imgur.com/s041084.jpg), [back](https://i.imgur.com/DnyNBaR.jpg), [panel](https://i.imgur.com/pKoHsUx.jpg).

![image](https://user-images.githubusercontent.com/852547/121774374-a98ea780-cb9b-11eb-96a9-cf69da9a0604.png)

The panel looks like this:

![image](https://i.imgur.com/pKoHsUx.png)

**Upd.** version 5.1 uses nicenano 2.0 schematic. This one is assembled at home (issues with pin 1.11, [discord](https://discord.com/channels/675924128108118016/718847575234445453/877085971781406720)):

![unknown](https://user-images.githubusercontent.com/852547/129694613-58f0f746-6a64-4bea-babc-1ed0bc399bfb.png)

It still uses 0402 components, there are no 0201 parts, which is good. It's still 4-layer which is bad.

**Upd.** 2021-08-18 figures 1.11 was missing because of that (fixed now): 

![image](https://user-images.githubusercontent.com/852547/129979398-bf742383-a50c-4e24-a8f2-bb14777c01d9.png)

Sadly 5.x stopped provide production files for JLCPCB so you can revert to 4.7, or (better) add BOM to 5.x.

![image](https://user-images.githubusercontent.com/852547/129980210-589f7739-a8ba-45ba-b4a8-a1ecc502316f.png)

It uses the same battery management IC as nicenano 2.0, bq24075 (JLCPCB has it in the extended parts, it costs about $1/pcs):
https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=bq24075

Mikoto soldering video:

[![](http://img.youtube.com/vi/7LHZUMWAWVo/hqdefault.jpg)](https://youtu.be/7LHZUMWAWVo)

There’s no official ZMK support, and the charger is software controlled. Won’t charge if you don’t pull down at least one of the control lines.

### IFNano

Another open source board, 2-layer

* https://github.com/joric/if-nano

![](https://github.com/joric/if-nano/raw/main/img/top.png)

### Atlas Micro BLE

* https://www.tindie.com/products/yhkeyboards/atlas-micro-ble/
* https://github.com/ianchen06/atlas_micro_ble
* https://d3s5r33r268y59.cloudfront.net/datasheets/25156/2021-10-17-08-25-31/atlas_micro_ble_ms88sf3_schematic.pdf

```
What is it?
Pro Micro pin compatible Bluetooth Low Energy(BLE) module
Can be used as a drop-in replacement for Pro Micro in custom keyboards.
This module is pin compatible with Nice!Nano, so it is compatible with ZMK/Bluemicro firmware.
Why did you make it?
I wanted to have a Pro Micro compatible BLE module that complies with FCC regulations.
What makes it special?
Uses FCC certified and Nordic semiconductor certified module partner's module.
```

I have to note though, that contrary to a popular belief, putting FCC certified module on the board doesn't make the whole product FCC certified.

![atlas](https://user-images.githubusercontent.com/852547/137966080-15f1eff1-2da1-4ed2-a89c-bd3430cc2829.jpg)

## Wired commercial boards

This section is for reference

### Pro Micro

Non-wireless, single-sided, Atmega32u4 based. Uses Micro USB connector. Usually cheap replicas of the original Sparkfun Pro Micro.
MicroUSB connector is surface mounted and prone to breaking off.

![](https://github.com/user-attachments/assets/5cbefb2c-3df3-45be-87d6-d8eb564b78f1)

* https://www.sparkfun.com/products/12640

![](https://wiki.keyestudio.com/images/thumb/c/ce/Ks0249_size.jpg/500px-Ks0249_size.jpg)

Black ones have tougher connector, you can buy them here: https://www.aliexpress.com/item/32849563958.html 

![](https://i.imgur.com/OKET3Tf.png)

There are also USB-C boards, fully compatible with black Pro Micros but with top-mount USB-C (makes it ~ 1 mm taller than MicroUSB versions, about 1.6+3.2=4.8 mm overall, connector takes 3.2 mm so you can't use it with the Japanese 2.5mm con-through headers). Only comes in blue color up to date. The board is also ~ 2 mm longer to account for the USB-C connector.

* https://www.aliexpress.com/item/1005003227933812.html

![Pro Micro with USB-C](https://ae01.alicdn.com/kf/Hd75c5c1f93e94ae290af2e35cca3fcb6J/MICRO-MINI-TYPE-C-USB-ATMEGA32U4-Module-5V-16MHz-Board-For-Arduino-ATMEGA32U4-AU-MU-Controller.jpg)

Note that Purple Pro Micros with USB-C (Blue probably too) are incompatible with Japanese Con-Through (spring) pins, see
[[Sockets#spring-pin-headers]].

Larger USB-C boards don't have 5.1K pull-downs so they don't support C-C cables, see https://github.com/joric/jorne/issues/19

* https://www.aliexpress.com/item/32840365436.html

![](https://user-images.githubusercontent.com/852547/273964723-6b5bf727-3921-4935-80b6-061aff83c186.png)

There is also a double sided version (it's about 1 mm thicker). Doesn't have CC pull-downs so no C-C cables support.

* https://aliexpress.com/item/1005004242820623.html

![pro-micro-double-sided](https://github.com/joric/nrfmicro/assets/852547/120d07b7-e518-418f-93ad-95829e142524)

### Elite-C

Non-wireless, Atmega32u4 based. V4 version introduces midmount connector to make board thinner.

* https://www.hidtech.ca/?product=elite-c
* https://deskthority.net/wiki/Elite-C
* https://keeb.io/products/elite-c-usb-c-pro-micro-replacement-arduino-compatible-atmega32u4

![elite-c](https://i.imgur.com/owyUKDQ.png)

### Proton-C

Non-wireless, STM32-based. Official QMK hardware (split keyboard support has been recently pushed to upstream)

* https://qmk.fm/proton-c/

![](https://i.imgur.com/Gv56HCC.jpg)

### Puchi-C

Custom, closed source (apparently) Pro Micro with USB-C board branded by https://keycapsss.com. Sells for 16.40 EUR a piece. Very few mentions. Puchi means "small" in Japanese (プチ). It also supports the spring header.

* https://keycapsss.com/media/pdf/78/e9/b9/puchi-c-pinout.pdf (Pinout)
* https://keycapsss.com/keyboard-parts/parts/141/puchi-c-pro-micro-replacement-with-usb-c-and-atmega32u4
* https://twitter.com/keycapsss/status/1356603549430472705

![](https://keycapsss.com/media/image/67/a7/2d/puchi-c-pro-micro-atmega32u4-1.jpg)

![](https://keycapsss.com/media/image/0f/7e/0f/puchi-c-pinout-front.png)

### RP2040 Pro Micro

AKA Raspberry pi PICO RP2040. Pro Micro-compatible pinout. Works with QMK.

* https://aliexpress.com/item/1005006097129434.html
* https://aliexpress.com/item/1005005881019149.html

![pi_pico](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/291559371-c5fc7f75-1697-468c-84a6-b928f7cb51d3.jpg)

There are two versions, this one is bad, and fails a lot:

![photo_2024-09-27_01-27-38](https://github.com/user-attachments/assets/cfb56e4a-1491-45e2-ad51-e0db908c4ee0)

The "correct" version has smaller components and they are spaced more evenly:

![photo_2024-09-27_01-28-53](https://github.com/user-attachments/assets/2fbfaf3b-29ee-4b68-8faf-fe3e65b3f0a2)


### RP2040-Zero

Non Pro Micro-compatible. Very cheap (about $1). Works with QMK.

* https://www.waveshare.com/rp2040-zero.htm
* https://aliexpress.com/item/1005004967926448.html

![RP2040-Zero-details-7](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/291580647-bb3d6f4e-ad19-442f-a99c-7d3dd26da96b.jpg)

### Sea-Picro

Open-source version of RP2040 Pro Micro. Untested. The extra pin is a reset pin, also there's a version with a reset button.

* https://github.com/joshajohnson/sea-picro/
* https://customkbd.com

Sea-Picro EXT | Sea-Picro RST
---|---
![ext-top](https://github.com/user-attachments/assets/731653b6-7c99-4c8e-a816-e4bb70f82804)| ![rst-top](https://github.com/user-attachments/assets/e0131899-0e23-43bd-8839-ce3de4a20750)

There is also a commercial pre-built version here:

* https://shop.beekeeb.com/product/sea-picro/

![Screenshot 2025-05-25 055003](https://github.com/user-attachments/assets/b4d10db4-ad08-4933-a51f-b557057cbed1)

## Wired DIY boards

### Goldfish

Non-wireless, Atmega32u4-based, uses midmount USB-C connector.

* https://geekhack.org/index.php?topic=93571.0
* https://github.com/Dr-Derivative/Goldfish

Front | Back
--|--
![](https://i.imgur.com/NThQN4L.png) | ![](https://i.imgur.com/WIE2VP1.png)

### ShiroMicro

Non-wireless, Atmega32u4 based. Also known as AoMicro but in blue (Ao in Japanese).

* https://github.com/elfmimi/MMCProMicro
* https://www.reddit.com/r/crkbd/comments/gsomak/ao_blue_crkbd_with_aomicros/

![](https://i.redd.it/j62m322cun151.jpg)

### ShiroMicroFish

Non-wireless, Atmega32u4 based. Forked from ShirtMicro by Ariamelon. Features USB-C and extra pins.

* https://github.com/Ariamelon/MMCProMicro

![ariamelon-shiromicrofish](https://user-images.githubusercontent.com/852547/146676669-d931c685-6f6f-4b10-b371-1ebfe30d9f97.jpg)

### Alvaro

Non-wireless, Atmega32u4 based. Heavily-modified Goldfish Rev. C. by Ariamelon.

* https://github.com/Ariamelon/Alvaro

![alvaro](https://github.com/Ariamelon/Alvaro/raw/master/Images/Photo.jpg)

![alvaro-krikun](https://user-images.githubusercontent.com/852547/146676797-bf358fa1-1d56-4214-be13-3206efb6ca78.jpg)

![](https://preview.redd.it/4blu42yq28w61.jpg?width=4000&format=pjpg&auto=webp&s=b2afd2cae5443d1e2c3cec0aaeae2d72f6273030)

### Splinky

* https://github.com/plut0nium/0xB2

Pro-Micro/Elite-C replacement with USB-C and RP2040. 

* Pro-micro / Sparkfun RP2040 compatible footprint, with 5 extra pins at bottom (Elite-C style)
* Raspberry Pi RP2040 MCU
* Up to 16MB flash memory (depending on component selection and availability)
* User LED & USB VBUS detect
* Low profile USB-C mid-mount connector
* Designed to be manufactured and assembled by all common PCBA services (including JLCPCB)

![splinky_v1_photo](https://user-images.githubusercontent.com/852547/180704365-58ff6f5b-2bcb-4fb7-8ac7-713272c6ba97.jpg)

### Nuvoton-based

[Nicell](https://github.com/Nicell) announced Nuvoton m4521-based board (@a_p_u_r_o from Japanese discord was the one who discovered those Nuvoton MCU's) that has a few SMD components and it's cheap to produce. It is NOT wireless. The board is intended to be opensource.

* https://www.nuvoton.com/products/microcontrollers/arm-cortex-m4-mcus/m4521-usb-series
* ARM® Cortex®-M4 with DSP and FPU
* Max frequency of 72 MHz
* 128 KB of Flash Memory
* 32 KB of SRAM
* 2-bit ADC ( up to 16 channels )
* 16-bit PWM ( up to 12 channels )
* 4 sets of 32-bit timers
* RTC
* USB 2.0 FS Host/Device
* USB 2.0 FS Crystal-less at Device mode
* Up to 4 UART s
* Up to 2 SPI s ( 1x SPI + 1xQ SPI )
* Up to 2 I²C s ( up to 1 MHz )
* Smart card interfaces
* 22.1184 MHz internal RC oscillator
* 10 kHz internal RC oscillator

_[2020-11-12](https://discord.com/channels/719497620560543766/763848253996793856/776196609369047071) Disclaimer: I have no clue if this works. It's called an m4521 from Nuvoton. Not a lot of software support, but I'm hoping to at least get Zephyr support for it.
They're extremely cheap to produce. Let me see how much it's cost me to produce 5... One sec.
$6 a piece including shipping/fees from 3 different vendors. Not bad._

![](https://i.imgur.com/733E2yO.jpg)

You could also try [STM32F030F4P6](https://www.aliexpress.com/item/1005001394707028.html), [CKS32F030F4P6](https://www.aliexpress.com/item/4001111127571.html), [CS32F103RBT6](https://www.aliexpress.com/item/32995168104.html) and related MCUs, they cost about $0.4 a pcs.

## Partially Pro-Micro Compatible

### BlueDuino Rev2

Looks like Pro Micro, slightly larger but fits Corne, except TX/RX pins used for TRRS and LEDs are occupied by the [ILT254](https://fccid.io/2AAXH-ILT254/User-Manual/User-manual-2126527) BLE module. Does not have HID capabilities per se but probably can be flashed with CC254x HID firmware to be fully compatible with the current QMK codebase (atmega32u4 + HID via AT commands, though it wasn't tested). Does not have Li-Po charger on board. Virtually impossible to buy now.

* https://wiki.aprbrother.com/en/BlueDuino_rev2.html
* https://github.com/AprilBrother/BlueDuino/raw/master/docs/schematic/blueduino-r2.pdf
* https://www.aliexpress.com/i/32382255292.html
* https://www.seeedstudio.com/Blueduino-Rev2-Arduino-compatible-pius-BLE-CC2540-p-2550.html ($14)
* https://github.com/rampadc/cc254x-hidKbdM (experimental HID firmware for CC254x)

![](https://i.imgur.com/YvAHaor.jpg)

### Micro with 2.4G

* https://www.aliexpress.com/item/32849563958.html
* https://www.aliexpress.com/item/4000457007865.html
* https://www.aliexpress.com/item/4000467394501.html

No specs and not QMK firmware tested. Looks like a regular Pro Micro with 2.4G NRF24L01 (non-bluetooth) radio on board. 
The board is also way too long to fit on Corne. I'm not 100% sure about schematic but looks like 24L01 is hooked to pins 7 and 8 (pin 7 is used as ROW3 on Corne), those pins are used for 24L01 very often as so:

```cpp
#include <RF24.h>
RF24 radio(7, 8); // CE, CSN
```

It's also uses global 3.3V power and apparently overclocked at 16 MHz because NRF24L01 wants 3.3V and there's only one LDO on the board. From its [Aliexpress customer reviews](https://www.aliexpress.com/item/4000457007865.html): _The ATmega32U4 runs at 3.3V and 16MHz - that is like an overclocked 3V/8MHz pro micro, but its working perfectly fine so far._

![](https://i.imgur.com/sM4uK9D.jpg)

![](https://ae01.alicdn.com/kf/Hea2053ebe0b2458fa1c792e625c9964ej/TENSTAR-ROBOT-Pro-Micro-With-the-bootloader-Black-Blue-ATmega32U4-5V-16MHz-Module-controller-Mega32U4-leonardo.jpg_640x640.jpg)

## Non Pro Micro Compatible

### XIAO

There are 3 versions: Wired, BLE, BLE Sense. They are really nice, and highly recommended for small split keyboards.

Example keyboards:

* https://github.com/lehmanju/corne-xiao
* https://github.com/PJE66/hummingbird
* https://github.com/ergonautkb/one

#### Seeduino XIAO BLE (Sense)

nRF52840-based with onboard Li-Po charger. 11 GPIO pins plus 2 NFC pins on the back side, so 13 GPIO pins total. 11 pins give us 6x5 = 30 key matrix, should be enough for a split keyboard (maybe we can have OLED screen hooked up on NFC pins).

* Onboard PDM microphone MSM261D3526H1CPM (only in XIAO BLE Sense)
* Onboard 6-axis Gyroscope LSM6DS3TR-C IMU (only in XIAO BLE Sense)
* Powerful wireless capabilities: Bluetooth 5.0 with onboard antenna
* Powerful CPU: Nordic nRF52840, ARM® Cortex®-M4 32-bit processor with FPU, 64 MHz
* Ultra-Low Power: Standby power consumption is less than 5 uA
* Battery charging chip: Supports lithium battery charge and discharge management
* Onboard 2 MB flash
* Ultra Small Size: 20 x 17.5mm, XIAO series classic form-factor for wearable devices
* Rich interfaces: 1xUART, 1xI2C, 1xSPI, 1xNFC, 1xSWD, 11xGPIO(PWM), 6xADC
* Single-sided components, surface mounting design

Schematic is open: https://files.seeedstudio.com/wiki/XIAO-BLE/Seeed-XIAO-nRF52840-v1.0-SCH.zip

* MCU: nRF52840 (BLE) or ATSAMD21G18A-MU (wired)
* Battery charger: BQ25100, uses battery divider 1M/510K (pins 0.31/AIN7, 0.14/pulldown)
* Red charging LED (pin 0.16), common anode RGB LED (pins 0.26, 0.30, 0.06)
* Switchable power source, uses P-MOS (1x0.35mm) and Schottky diode.
* Low leak 3.3V regulator (XC6206P332MR)
* QSPI flash (2MB)

You can buy it here:

* https://www.seeedstudio.com/Seeed-XIAO-BLE-nRF52840-p-5201.html ($10 for BLE, $16 for BLE sense with a mic)
* https://wiki.seeedstudio.com/XIAO-BLE-Sense-Getting-Started/
* https://www.aliexpress.com/item/1005004021078832.html ($23.52)
* https://www.aliexpress.com/item/1005003993016972.html ($17.55)
* https://www.aliexpress.com/popular/seeeduino-xiao-ble.html (search)

![](https://files.seeedstudio.com/wiki/XIAO-BLE/102010469_Front-14.jpg)
![](https://files.seeedstudio.com/wiki/XIAO-BLE/front-pinout-4.jpg)
![](https://files.seeedstudio.com/wiki/XIAO-BLE/pinout2.png)
![](https://files.seeedstudio.com/wiki/XIAO-BLE/back-pinout-5.jpg)

#### Seeduino XIAO (Wired)

Miniature Pro Micro clone with USB-C connector.
Non-wireless Used in [Zaphod Lite](https://twitter.com/petejohanson/status/1454596075235459079) keyboard along with a GPIO expander
(there are just too few GPIO pins for a keyboard). See https://wiki.seeedstudio.com/Seeeduino-XIAO/

* Powerful CPU: ARM® Cortex®-M0+ 32bit 48MHz microcontroller(SAMD21G18) with 256KB Flash,32KB SRAM.
* Flexible compatibility: Compatible with Arduino IDE.
* Easy project operation: Breadboard-friendly.
* Small size: As small as a thumb(20x17.5mm) for wearable devices and small projects.
* Multiple development interfaces: 11 digital/analog pins, 10 PWM Pins, 1 DAC output, 1 SWD Bonding pad interface, 1 I2C interface, 1 UART interface, 1 SPI interface.

![xiao](https://files.seeedstudio.com/wiki/Seeeduino-XIAO/img/Seeeduino-XIAO-preview-1.jpg)

#### ProXiao 

Seeduino XIAO BLE Shield

* GitHub: https://github.com/aroum/proXiao (may be a dead link)
* Where to buy: search https://www.reddit.com/r/ru_mechmarket/

It messes up some pins because the layout is so different, but still works pretty well.

The XIAO board is much smaller than Pro Micro, pins don't match either. XIAO to Pro micro overlay for comparison:

![photo_2022-09-21_23-19-07](https://user-images.githubusercontent.com/852547/191581182-1a5bbad6-e280-443d-a2c7-1f3781c53f90.jpg)
![photo_2022-09-21_23-13-13](https://user-images.githubusercontent.com/852547/191581196-df1eb8a4-d4ba-4e40-9104-1113387b5204.jpg)

Pro-Xiao is based on the schematic above. The hardware is closed source.

Supports a lot of keyboards:

![image](https://user-images.githubusercontent.com/852547/230464871-6215037c-5f12-4827-a656-f032cb5658a5.png)

More photos:

![1](https://user-images.githubusercontent.com/852547/218299375-90a05cd4-8082-4028-9c3b-710ecc6b027f.jpg)
![2](https://user-images.githubusercontent.com/852547/218299378-3239bdf3-3aee-437b-929e-883616d842c2.jpg)
![photo_2023-03-08_14-32-09](https://user-images.githubusercontent.com/852547/225121227-d9716e74-edd4-402f-9d7a-490231bc1f3c.jpg)
![photo_2023-03-08_14-32-10 (2)](https://user-images.githubusercontent.com/852547/225121231-fd648f5e-b006-44cf-8d73-9dd6ae3fd9ac.jpg)
![photo_2023-03-08_14-32-10](https://user-images.githubusercontent.com/852547/225121239-b73ef374-222b-4268-90de-8dfc3d009d11.jpg)
![photo_2023-03-10_18-03-33](https://user-images.githubusercontent.com/852547/225121240-03015b38-d5fe-4abe-bcf2-0660927d2f40.jpg)
![prociao](https://github.com/joric/nrfmicro/assets/852547/cbde1de4-d031-4d9f-a74b-a277d7dc9bfa)

#### XiaoPro

There's an open-source XIAO to Pro Micro adapter shield, called Xiao-Pro (SMD only):

* https://www.reddit.com/r/olkb/comments/1dq730z/xiao_to_pro_micro_conversion_board_open_source
* https://github.com/gargum/Xiao-Pro

Front | Back
---|---
![front](https://github.com/joric/nrfmicro/assets/852547/1de46570-3c62-4506-bc7e-a00d951ec7da)|![back](https://github.com/joric/nrfmicro/assets/852547/7e0f5a64-0973-46bc-9b75-f84230e69775)

#### MINI nRF52840

A cheap XIAO clone by [UICPAL](https://aliexpress.com/store/1102351032). Costs $7.5. Spotted in the wild 2025-03-04.

* https://aliexpress.com/item/1005008563470913.html _MINI NRF52840 Development Board BT5.0 Bluetooth Module MCU Main Control Board 18*21MM QSPIFlash TYPE-C_

Looks like SuperMini NRF52840 Zero but the pinout is from XIAO. Features QSPI flash.

**WARNING!** Battery polarity silk doesn't match XIAO. Either a misprint or an issue. **Upd.** later batches (Sep. 2025) are [fixed](https://t.me/klavaorgwork/860678) (top pad is B-), earlier batches (spring 2025) are [wrong](https://t.me/klavaorgwork/860687) (top pad is B+).

![mini-nrf52840](https://github.com/user-attachments/assets/aafc4d0e-abed-41e9-9851-dc4857aadd26)
<br>_earlier batches (spring 2025)_

![photo_2025-12-01_23-03-02](https://github.com/user-attachments/assets/2e6a481b-4ddf-42e7-b85a-64ff3c2d6e75)
<br>_later batches (September 2025)_


### SuperMini NRF52840 Zero

I don't quite know how to call it (name pending) it's also called SuperMini NRF52840 but in [[RP2040-Zero|Alternatives#rp2040-zero]] form factor. Costs about the same as a Pro Micro-sized SuperMini. It's NOT compatible with XIAO BLE layout. Untested.


* https://aliexpress.com/item/1005006064293401.html

![Screenshot 2023-11-13 213508](https://github.com/joric/nrfmicro/assets/852547/ce8e1e0a-0850-4f26-85ee-3f1c4244b3f6)

![S45d49603df694fcdbb6da829e60e1c13j](https://github.com/joric/nrfmicro/assets/852547/aff60d45-6c29-40dc-9d7a-35b80324fccb)
![S82aa3c8d07784c10b9c2ef50d044606dv](https://github.com/joric/nrfmicro/assets/852547/0292a34c-c31a-450a-9a93-490e727d07d4)

#### Super-nRF52840

Same as MINI nRF52840 above but with its own github (added 2025-01-12).

A DIY board made in XIAO form factor ([ZMK Discord](https://discord.com/channels/719497620560543766/1157825408130101349/1393555559520800768)).

* https://github.com/NologoTech/Super-nRF52840
* https://github.com/WMnologo/Super-nRF52840/blob/main/README_CN.md
* https://github.com/NologoTech/Super-nRF52840/issues/4
* https://www.aliexpress.com/item/1005008563470913.html

Super nRF52840 is a replacement for the Xiao nRF52840, and they share the same pinout. Super52840 uses the Xiao bootloader, and compared to the Xiao nRF52840, it provides 7 additional I/O pins located on the back of the board (P0.31, P0.15, P0.19, P1.01, P1.03, P1.07, P1.05).

The Super nRF52840 features the powerful Nordic nRF52840 MCU, integrated with Bluetooth 5.0 connectivity, and comes in a compact and sleek form factor, making it ideal for wearable devices and IoT projects. The single-sided PCB design and onboard Bluetooth antenna greatly facilitate the rapid deployment of IoT projects.

Super52840 integrates a charging indicator LED and a tri-color LED. It offers 11 digital I/O pins that can be used as PWM pins, and 6 analog I/O pins that can serve as ADC inputs. It supports three common serial interfaces: UART, I2C, and SPI. The board also includes 2MB onboard memory, and can be programmed using Arduino, MicroPython, CircuitPython, or other programming languages.

* Processor: Nordic nRF52840, ARM® Cortex®-M4 32-bit processor with FPU, 64 MHz
* Wireless: Bluetooth 5.0/BLE/NFC
* Memory: 256KB RAM, 1MB Flash, 2MB onboard memory
* Interfaces: 1x I2C, 1x UART, 1x SPI
* PWM/Analog pins: 11/6
* Onboard Buttons: Reset button
* Onboard LEDs: Charging indicator LED, tri-color LED
* Programming Languages: Arduino, MicroPython, CircuitPython

Pictures:


![1](https://github.com/user-attachments/assets/3367a4a0-399c-4f59-8c38-89a9aac5314d)
![2](https://github.com/user-attachments/assets/69704d49-9b23-4087-8a54-c1efb0bf150f)
![3](https://github.com/user-attachments/assets/ebed533e-36fc-41a8-8e6e-7593c07a45d9)
![4](https://github.com/user-attachments/assets/782c6d8e-281e-4fd5-af0c-9c76d85d3757)

### Adafruit ItsyBitsy nRF52840 Express

* https://www.adafruit.com/product/4481
* https://learn.adafruit.com/adafruit-itsybitsy-nrf52840-express
* https://cdn-learn.adafruit.com/downloads/pdf/adafruit-itsybitsy-nrf52840-express.pdf

Sells for $17.95. Uses [MDBT50Q module](https://github.com/joric/nrfmicro/wiki/Alternatives#raytac-mdbt50q). The pinout is NOT Pro Micro compatible. Does NOT have Li-Po charger on board (needs a [Li-Po charger backpack](https://www.adafruit.com/product/2124) which is sold separately for $4.95). The board size is 36x18mm, 3mm longer than Pro Micro (14 pins in a row instead of 12-13) and a little bit taller (SMD components on both sides). Has 6 power pins, 21 digital GPIO pins (6 of which can be analog in). Uses MicroUSB connector. [Confirmed](https://www.reddit.com/r/MechanicalKeyboards/comments/f3uod6/made_a_bluetoothwired_split_ergo_keyboard/fhlc0km/) to work with QMK (nRF52 branch).

![](https://cdn-learn.adafruit.com/assets/assets/000/086/932/medium800/adafruit_products_ItsynRF_Top.jpg?1579130852)
![](https://cdn-learn.adafruit.com/assets/assets/000/086/933/medium800/adafruit_products_ItsynRF_Back.jpg?1579130863)
![](https://cdn-shop.adafruit.com/1200x900/2124-03.jpg)
![](https://cdn-learn.adafruit.com/assets/assets/000/019/683/original/adafruit_products_main.jpg)
![](https://cdn-learn.adafruit.com/assets/assets/000/019/689/original/adafruit_products_switch.jpg)

### Adafruit Feather nRF52840 Express

NOT Pro-Micro compatible. Uses [MDBT50Q module](https://github.com/joric/nrfmicro/wiki/Alternatives#raytac-mdbt50q). Schematic and PCB are open source. Sells for $24.95. Not QMK firmware tested.

* https://www.adafruit.com/product/4062
* https://github.com/adafruit/Adafruit-nRF52-Bluefruit-Feather-PCB
* [Adafruit Feather nRF52840 Express Downloads](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* [Adafruit Feather nRF52840 Express Schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png)
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)


![](https://cdn-learn.adafruit.com/guides/cropped_images/000/002/343/medium640/thumb.jpg?1546469094)

### Particle.io Xenon

NOT Pro-Micro compatible. Open source, nRF52840-based, assembled board sells for about $15. No module is used, nRF52840 soldered on board. Meets the Adafruit Feather [specification](https://learn.adafruit.com/adafruit-feather/feather-specification) in dimensions and pinout. Not QMK firmware tested.

* https://docs.particle.io/xenon
* https://store.particle.io/products/xenon
* https://docs.particle.io/datasheets/mesh/xenon-datasheet
* https://github.com/particle-iot/xenon

![](https://docs.particle.io/assets/images/xenon-breadboard-05.png)

### Arduino Nano 33 BLE

NOT Pro-Micro compatible (rather, Nano-compatible), does NOT have a Li-Po charger on board. Sells for [$19 on arduino.cc](https://store.arduino.cc/usa/nano-33-ble). Uses [NINA B306](https://www.u-blox.com/sites/default/files/NINA-B3_DataSheet_%28UBX-17052099%29.pdf) module (nRF52840-based). It's much longer than Pro Micro and power pins are on the other edge of the board from the MicroUSB connector, also power pins are a little bit scrambled, note RST, GND and VCC locations. Not QMK firmware tested.

* https://store.arduino.cc/usa/nano-33-ble
* https://www.u-blox.com/sites/default/files/NINA-B3_DataSheet_%28UBX-17052099%29.pdf

![](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/b/abx00030-front.jpg)
![](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/b/abx00030-back.jpg)

### BLE-Nano

* https://www.aliexpress.com/item/33006686263.html

CC-2540 and Atmega32u4-based Nano-sized board. Probably eligible for QMK if you flash CC2540 with RN-42 like HID firmware.

* https://github.com/joric/cc2540-keyboard
* https://github.com/rampadc/cc254x-hidKbdM (experimental HID firmware for CC254x)
* https://imgur.com/a/KWmz6 (Turning HM-10, HM-11 into Bluetooth HID modules)

side|pins
---|---
![image](https://user-images.githubusercontent.com/852547/132113354-d7f146ca-dd81-4246-925b-b4226ce87056.png) | ![image](https://user-images.githubusercontent.com/852547/132113357-306163b2-79df-4b7e-b172-b43b151c710a.png)


### nRF52840 Dongle

Original nRF52840-based USB donlge from Nordic. Does NOT have a Li-Po charger on board. USB-A PCB connector. Schematic is open. 2-layer PCB with a PCB antenna. Sells for about $18. You can use it as nRF52840 module replacement or as an USB dongle, you decide. Should work with QMK/ZMK though I didn't really check that. Also see [USB-A](#usb-a).

* https://www.nordicsemi.com/Products/Development-hardware/nRF52840-Dongle
* https://www.aliexpress.com/item/32913393879.html

![image](https://user-images.githubusercontent.com/852547/130370837-91997525-089a-464b-b5db-4cafa327b33e.png)

### nRF52840 Micro Dev Kit USB Dongle

Reduced size, unoriginal nRF52840-based USB Dongle. Does NOT have a Li-Po charger on board. USB-A PCB connector. About the same as Nordic dongle but uses a small chip antenna. 

* https://www.aliexpress.com/item/4000246750580.html

![image](https://user-images.githubusercontent.com/852547/130370644-7e6b5f21-fb21-41f0-af1c-10a0c9b4e6b1.png)

### SparkFun MicroMod nRF52840 Processor (M2)

A module that reuses M2-connectors. Not compatible with an actual M2 as it doesn't have PCI or SATA bus, but it routes out up to 74 pins, may be useful. Used on some DIY Korean or Chinese keyboards.

* https://learn.sparkfun.com/tutorials/micromod-nrf52840-processor-hookup-guide
* https://www.reddit.com/r/MechanicalKeyboards/comments/la327q/hardware_idea_keyboard_pcb_accepting_sparkfun/
* https://github.com/tzarc/ghoul

![image](https://github.com/joric/nrfmicro/assets/852547/d2838a4a-0902-434c-a7df-b9e64b8b4d0c)

![image](https://github.com/joric/nrfmicro/assets/852547/f516d37b-f1a9-46e1-b18b-4b27d360fd81)


## Modules

### nRF52840 Core Board

Something obscure from the seller of Supermini ICBuy. Costs the same as Supermini nRF52840. Claims to support ZMK (NRF52840 Core, Bluetooth module with ZMK support Tool IO Full Lead Out). Untested.

* https://aliexpress.com/item/1005006208113251.html 

![nRF52840 Core Board](https://github.com/joric/nrfmicro/assets/852547/07433f05-5788-4d1a-8ed6-2a2e57a55c14)

### E73
#### E73-2G4M08S1C

Used in nRFMicro, nRF52840-based, 13x18mm (13mm is a maximal possible width for Pro Micro), sells for $5-$7 (sometimes can be found for $3.50 and $3.20 even). 30 free GPIOs including XL1/XL2.

* https://aliexpress.com/wholesale?SearchText=e73

![](https://ae01.alicdn.com/kf/H09583c8474e54e959f09f212612c8b7aa.jpg)

![](https://i.imgur.com/sP3oQI6.png)

![E73-2G4M08S1C Pinout](https://i.imgur.com/E21XkfW.jpg)

#### E73-2G4M08S1CX

E73-2G4M08S1CX schematic (with the IPEX antenna) is IDENTICAL. Does not need an extra XTAL or anything.

* https://www.ebyte.com/downpdf.aspx?id=1320


![image](https://ae01.alicdn.com/kf/H73ff409da4ef4fea98f6712694ec5557B/nRF52840-Bluetooth-Module-2-4GHz-8-dBm-E73-2G4M08S1CX-Ebyte-SMD-RF-Modules.jpg)

#### E73-2G4M08S1E

nRF52833-based (half the Flash, so no Python). Lacks pin 1.11 so it's not 100% compatible. Also no DCCH so no HV mode. Other changes for nRF52833 module is that 1.10 is now 0.25 (blue led) and 1.13 is now 1.05 (standard gpio).

* https://www.ebyte.com/en/downpdf.aspx?id=1035

### Raytac MDBT50Q

Used in Adafruit Feather nRF52840 Express, nRF52840-based, 10.5x15.5mm, sells for $8.89

* https://www.ebay.com/itm//173373877282
* https://www.raytac.com/upload/download_files/1bca545683ea4caf48e1ec796c09b9d9.pdf

![](https://i.ebayimg.com/images/g/X1MAAOSwgb1cGkPu/s-l1600.jpg)
![](https://i.imgur.com/545gZUj.png)

### Lairdtech BL654

Used in [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro), nRF52840-based, 10x15mm, sells for $15.97. There also BL651 modules without SMA socket.

* https://fccid.io/SQGBL654/User-Manual/Users-Manual-3905952.pdf
* https://www.lairdconnect.com/bl654-ble-modules-and-development-kits
* https://www.mouser.com/datasheet/2/223/BL654_Datasheet_v1_2-1479813.pdf
* https://www.mouser.com/Search/Refine?Keyword=bl654

![](https://connectivity-staging.s3.us-east-2.amazonaws.com/s3fs-public/2018-10/BL654SC.png)

![](https://i.imgur.com/IB5wYVI.jpg)

### Holyiot YJ-18010

nRF52840-based, 18x13.5x1.6mm, sells for $10.11 ($5 on alibaba). Very interesting module! Has xtal on board. Theoretically fits Pro-Micro with a little bit of filing. Not too many underside pins. Used in [Corne-ish Zen](https://lowprokb.ca).

* Aliexpress: https://www.aliexpress.com/item/32868365660.html ($10.11 for 1 pcs, ~$7 in bulks)
* Shielded version: https://www.aliexpress.com/item/32868002366.html
* Alibaba: https://holyiot.en.alibaba.com/
* Schematic: http://www.holyiot.com/tp/2019042311405478395.zip


![](https://ae01.alicdn.com/kf/HTB1t7QKXOfrK1RjSspbq6A4pFXa6/NRF52840-Bluetooth-5-0-4-2-Module-MESH-Networking-BLE-Smart-Small-Volume-Low-Power-Project.jpg)
![](https://i.imgur.com/UtDb5IB.jpg)

![](https://i.imgur.com/LXunUEr.jpg)

Note that Holyot already has the DC-DC inductivity soldered in so you don't need 3V LDO to run MCU from internal DC-DC. If you want to run off a raw module, don't buy E73, buy Holyot (it also has an external crystal, XTAL).

![image](https://user-images.githubusercontent.com/852547/175941650-385f4d05-44d4-4e5c-af34-02b7c1d4c98c.png)

### SKYLAB SKB501

nRF52840-based, 13.7x14.7mm, sells for $8.53 ($6 in bulks)

* https://www.aliexpress.com/item/32984570877.html ($8.53)
* https://www.aliexpress.com/item/32982453902.html ($59.27 for 10 pcs)

**Please note that there is NO USB on this SKYLAB SKB501 module, and no USB pins in the pinout albeit it's nRF52840, so I would very much NOT recommend it for anything.**

Mind that anything that's wider than about 14mm won't fit on a Pro Micro footprint. This one ought to be 13.7x17.4mm and it fits just fine, and it's about the cheapest on Aliexpress ($8.53 total) but there's **NO USB**.

![](https://i.imgur.com/stSzbJL.jpg)

![](https://i.imgur.com/Z9lMZPe.jpg)

### NINA-B3

nRF52840-based, either 10.0 x 11.6 mm for B3x1 10.0 x 15.0 mm for B3x2 (either way, it's not larger than 10 mm on the narrower side). Lots of underside pins. Used in Arduino Nano-33 BLE.

* https://store.arduino.cc/usa/nano-33-ble
* https://www.u-blox.com/sites/default/files/NINA-B3_DataSheet_%28UBX-17052099%29.pdf

![](https://i.imgur.com/8cWgtxR.jpg)

### MS88SF2

nRF52840-based, costs $3-$4. Too large for the Pro Micro footprint (17.4mm wide, need 13mm).

* https://www.aliexpress.com/item/4000101935456.html
* https://www.minew.com/download/nRF52840%20Module%20MS88SF2%20Datasheet.pdf

![](https://i.imgur.com/a18a35S.png)
![](https://ae01.alicdn.com/kf/Hf4608dfee1464fb0a14ef910bf637c57U.png)

### MS88SF3

There are also MS88SF3 modules, they are smaller but but they're impossible to solder with an iron.

![MS88SF3](https://github.com/joric/nrfmicro/assets/852547/57d7a162-5e66-4d86-84f9-180d3bbe6e85)

### PTR9618

nRF52822-based (BT 5.2 SoC, same as nRF52840 but half the ram, half the flash and with BT 5.1 direction finding). Seems too large for the Pro Micro footprint (685 mil = 17.3 mm, need 13mm).

* https://www.aliexpress.com/item/33011597378.html ($8.48 for 2 pcs)

![](https://i.imgur.com/A72SvLh.jpg)

![](https://ae01.alicdn.com/kf/Hd90111d7389346149aa2c9197d6894660.jpg)

![PTR9618-pinout](https://github.com/joric/nrfmicro/assets/852547/9652d9e9-52eb-4f51-81d0-de205c146956)

### PTR9813

nRF52822-based, no shielding. Too large for the Pro Micro footprint (size 24.3 x 17.5 x 1.8mm with Antenna, width 17.5mm, need 13mm).

* https://www.aliexpress.com/item/4000712170592.html ($11.23 for 2 pcs)

![](https://i.imgur.com/NSQgCma.jpg)

### SparkFun Artemis Module

An interesting module by SparkFun (NOT nRF52840-based, just Cortex-M4F with BLE 5.0). No hardware USB so it kind of sucks a little bit. All breakout boards are UART/CH340-only.

_We did it, everyone! SparkFun’s Artemis Module has earned approval from the Federal Communications Commission (FCC) and Industry Canada (IC), making it the first open-source, US-manufactured, FCC/IC-certified BLE module on the market._

* https://www.sparkfun.com/news/3082
* https://github.com/sparkfun/SparkFun_Artemis
* https://cdn.sparkfun.com/assets/5/c/b/3/c/SparkFun_Artemis.pdf
* https://learn.sparkfun.com/tutorials/designing-with-the-sparkfun-artemis/all

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/9/0/9/Artemis-Footprint.jpg)

### Comparison table

A brief comparison of nRF52840 modules from Alibaba sorted by the width of their smallest module with antenna and certs (smw), ssmw is the same but with side pins (taken from [here](https://discord.com/channels/719497620560543766/763848253996793856/778238401324908574)).

company	| volume_usd | volume_count | ratings | rating | response_rate | smw | ssmw
---|---|---|---|---|---|---|---
Holyiot|5000	|34	|7	|5	|95.2	|13.5	|13.5
Skylab	|270000	|74	|0	|0	|90	|13.7	|13.7
Minew	|110000	|172	|48	|4.8	|93.9	|17	|17
Thingo	|50000	|89	|21	|5	|86.9	|12	|12
Feasycom|120000	|74	|0	|0	|90	|10	|10
Ebyte	|410000	|247	|40	|4.8	|94.4	|13	|13
RF-star	|4000	|35	|4	|5	|100	|15	|15
Dingcheng|50000	|96	|39	|4.9	|96.5	|13	|13
Raytac	|-	|-	|-	|-	|-	|10.5	|-
ShenzhenWireless-Tag|3000|9|2|5|96.2	        |18.4   |18.4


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

## References

* https://www.nordicsemi.com/Software-and-tools/3rd-Party/3rd-party-modules