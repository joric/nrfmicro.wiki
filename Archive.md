This is the archived versions. Newer versions are in the [[Releases]] article.

## nRFMicro 1.2

![nRFMicro-1.2 with shield removed](https://user-images.githubusercontent.com/852547/136052828-7e8c5e5a-bf60-4805-b5f9-ffaaf6725221.jpg)
_[nRFMicro-1.2](https://github.com/joric/nrfmicro/wiki/Archive#nrfmicro-12) (internal LDO version) with shield removed. The latest release is [[nRFMicro-1.4|Releases]]._

Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) file section.

This is the only board that uses internal nRF5x voltage regulator (VDDH mode). There's one kind of major issue - you can't flash bootloader via Bluepill without soldering power directly to 3.3V (it runs at 1.8V core voltage by default), there's no 3.3V testpoint so you have to solder directly to the top pad on the Bluetooth module. J-LINK programmers apparently don't have this issue.

### Partlist update for 1.2

* [Midmount USB-C connector for 1.6 mm PCBs](https://www.aliexpress.com/item/32998900371.html)
* [10 uH inductor (0603 package)](https://www.aliexpress.com/item/32954292248.html)
* [MCP73811](https://www.aliexpress.com/item/32977687533.html) (should also work with an old MCP73821, with software PROG pulldown for 100 mA)
* [Schottky 1N5819 diode is now SOD-323](https://www.aliexpress.com/item/32849879904.html) (smaller)
* [820K and 2M resistors (0603 packages)](https://www.aliexpress.com/item/32847135098.html) for the battery voltage measuring circuit

![](https://i.imgur.com/sA6qckh.jpg)

### Schematic

![](https://i.imgur.com/ANtTj1o.jpg)

Note CHG_EN (the proper name would be STAT_PIN) does NOT enable or disable the TP4054 or MCP73831/2 charger, it only matters for MCP73811 (rare digital charger). You can forget about this pin if you're using TP4054, the only charger pin that matters is CHG_PROG aka PROG_PIN (same method as in 1.3, except there's no pulldown resistor, so it's either float or pull-down with internal 13K, never zero).

### Related topics

* https://devzone.nordicsemi.com/f/nordic-q-a/19527/shall-i-leave-the-lc-filter-attached-to-dcch-pin-alone - 
The nRF52840 has two voltage regulators, one for high voltage (2.5-5.5V) and one for low voltage (1.7-3.6V). These two regulators have two operation modes: LDO or DCDC. With the DCDC mode you need to add an external inductor (between DCCH and VDD). If your input voltage is lower than 3.6V you can skip regulator 0 and connect VDDH and VDD together (see figure 2). The reference layouts will also show you the different configurations. We strongly recommend that you follow the reference layout as much as possible.

*  https://devzone.nordicsemi.com/f/nordic-q-a/35178/dc-dc-converter-on-nrf52840 - 
The only requirement is that you also populate a 10µH and a 15nH inductor between DCC and DEC4 pins (single 10µH for REG0 DC/DC). See the DC/DC option in the reference layout. Once populated the DC/DC converter is then enabled either by writing to NRF_POWER->DCDCEN if you are not using our Softdevice, or by calling sd_power_dcdc_mode_set() if you are using the Softdevice. Once enabled, the power management unit will lautomatically configure the power system for operation mode that is most efficient for the current load and active components.

### Reference layouts

* http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip
### Issues

#### Bootloader flashing issues

To flash the board you have to power it from VCC/GND pins directly, it won't flash in 1.8V mode. This is very annoying, considering there's no VCC testpoint on 1.2 so you have to solder 3.3V from the programmer directly to the VCC pin of the module.

#### Onboard LED issues

Due to the low 1.8V core voltage we can't use regular onboard LED, voltage drop is too high. Blue LEDs don't work, green LEDs are super-dim, the best brightness you get with the red onboard LED.

![](https://lednique.com/wp/wp-content/uploads/2016/09/IV-curves-all-colours.png)

* https://www.circuitbread.com/ee-faq/the-forward-voltages-of-different-leds
* https://www.petervis.com/electronics/led/led-resistor-calculator.html

**Upd. 0603 blue LED consumes 0.694 mA via 1K resistor with 3.3V core voltage, green LED consumes 0.910 mA.**

#### Internal LDO issues

nRFMicro schematics supposed to work in High Voltage Mode (there's 10 uH inductor), but internal DC-DC is not enabled since BOARD_ENABLE_DCDC_HV is not enabled in firmware so it uses internal LDO instead of DC-DC.

There's no regulator on the board, meaning VCC output is unregulated 3-5V from the battery/USB selector.

The internal regulator (usually set to 1.8V core) power is up to 25 mA. If you use it as VCC for RGB keyboards (up to 500mA) it will probably burn. One could just pass through the lipo to the keyboard LEDs and OLED screens. 3-5V range should be fine.

* https://devzone.nordicsemi.com/f/nordic-q-a/44051/nrf52840-internal-regulated-power-supply

Also see [[Pinout#power-pins]] for details.

#### Power Switch issues

Power MOSFET can't close 5V output at 1.8V core (-3.2V base). Works with 3.3V core/3.8V battery.

* Revision 1.1 with EXT_GND doesn't have this problem at all.
* Revision 1.2 is affected, partial fix with a 3.3V core voltage
* Revision 1.3 with 3.3V core and 3.3V input/output should be fine.

Tried setting 3.3V core voltage. Status LED is now much brighter, mosfet still doesn't close from USB.

```c
  if (NRF_UICR->REGOUT0 != UICR_REGOUT0_VOUT_3V3) {
    NRF_NVMC->CONFIG = NVMC_CONFIG_WEN_Wen << NVMC_CONFIG_WEN_Pos;
    NRF_UICR->REGOUT0 = UICR_REGOUT0_VOUT_3V3;
    NRF_NVMC->CONFIG = NVMC_CONFIG_WEN_Ren << NVMC_CONFIG_WEN_Pos;
  }
```

It only closes at about 3.8V on the battery and 3.3V core voltage. Video:

[![](http://img.youtube.com/vi/_Vfgp7auMtI/maxresdefault.jpg)](https://youtu.be/_Vfgp7auMtI)

#### Unregulated output issues

* Some keyboards (e.g. HHKB Pro 2, see [hhkb_ble](https://github.com/joric/qmk/wiki/hhkb_ble)) want regulated 3.3V for the peripherals to work reliably. That would need an LDO voltage regulator on the board. The advantage of LDO is that there's EN pin so you could get rid of the power mosfet, the disadvantage is that LDO doesn't work in reverse so you would need to add another schottky diode for the TRRS input.

* Mind that LDO can't boost voltage up, it only pushes voltage down. So you can't get 5V from a 3.7V Li-Po battery without a step-up or boost converter. Those things usually include a coil inductor that's way too large for the Pro Micro-sized board and not very energy efficient.

#### Charger issues

Charger can be briefly switched off to read and display the Li-Po's actual value while charging. 

Current 1.2 schematic uses MCP73811 charger by default - it has a separate EN pin and its PROG pin sets the charging current, 0 - 85 mA, 1 - 450 mA. You can also use MCP73831, which is disabled by setting PROG input to float (high-z) and 13K software pull-down on PROG sets ~77 mA current.

#### MCP73811 issues

MCP78311 charger (marked KSB7) doesn't work as expected (see [jorne_ble.c](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/jorne_ble.c#L87)). Logical 1 on the PROG pin doesn't enable 450 mA charging current, but sets output to 0V, logical 0 sets output to 4.2V (tested without the battery). STAT pin (EN pin) doesn't seem to affect anything at all. Looks like it works similar to MCP3831 or TP4056 chargers (maybe part mismatch), so shorting PROG to ground might be bad (internal pulldown works fine, but I'm not sure about the charging current). Maybe fake part.

#### Voltage drop issues

This it the case when you use a wired configuration and power the other half via TRRS (basically via the EXT_VCC pin). There's a P-MOSFET body diode on the way. Voltage drop is about the same 0.7-1V as on regular diodes (it is also fairly slow). Dedicated 1N5819 (if any) would be about 0.6V. Probably doesn't worth a dedicated diode.

* Simulation: http://tinyurl.com/y8qwgr9a

[![](https://i.imgur.com/XKAoMSX.png)](http://tinyurl.com/y8qwgr9a)

Note that P-FET needs active pin high to disable EXT_VCC (opposite to N-FET and EXT_GND). MCU retains GPIO states in off mode, so it should be fine. Will also try internal pull-up/pull-down modes.

#### Soldering issues

Aside from super-tight tolerances in 1.2 that need a fine soldering tip and soldering external 3.3V for flashing the bootloader, I somehow managed to fry the nRF52840 while testing the board (VCC is now shorted to GND). I blame High Voltage mode (maybe accidently shorted 5V to something). Large caps seem okay. Some of the smaller capacitors are shorted, not sure if it's caps or MCU, checking 0201 caps could be problematic because they're just so small. Second board worked okay though. Related issue:

* https://devzone.nordicsemi.com/f/nordic-q-a/8520/nrf51822-showing-short-in-power-after-it-is-first-powered-on-a-custom-board

#### Diode overheating issue

**Upd.** Apparently diode is not responsible that much, see [even I connect 1N5819W(SOD123) directly to these two pad, the board still hot while I turn on the RGB](https://discord.com/channels/675924128108118016/718844332760760422/896350518853664788).

Schottky diode in the power selector circuit (1N5819 in SOD-323 package) is rated 350 mA, full LED matrix that can draw up to 900 mA (60 LEDs at 15 mA each) so it can lead to overheating of the diode (only when powered from USB). Most SOD-323 diodes seem to have 350 mA continiuous forward current. There are rare power diodes such as 0.5 mA B0540WS-7 or 3A BAT60B. Note that SOD-323F package is slighly better for SMD soldering (flatter) but it's hard to find.

* https://www.aliexpress.com/item/1005001498312983.html BAT60B diode, 1N5819 substitute (3A vs 350mA for RGB).

Note that in reality current may exceed 1A (USB 2.0 should be capped to 500 mA but really you can draw much more than that).

Even with 3A BAT60B you won't get rid of the overheating issue (checked with nRFMicro 1.4 and 28 LEDs, it's heating up pretty substantially). 
It's caused by the Schottky's voltage drop multiplied by the overall current consumed the by LEDs (with 8-10 LEDs it's barely noticeable). You may check for "ideal" (zero drop) diodes or try larger diodes with a better heat dissipation.

* https://www.analog.com/en/technical-articles/ideal-diode-controller-eliminates-energy-wasting-diodes-in-power-or-ing-applications.html
* https://www.ti.com/product/TPS2116#product-details

Increasing the copper area also could help significantly (SOD-323 pads are super-tiny so heat just cannot dissipate properly).

Here's how diode pads look in nRFMicro 1.4 (middle of the picture, pads 1 and 2). The size of those tiny pads actually made the layout possible becase I needed data vias around there.
Resistors are so tightly packed you can't even put a trace between them.

![image](https://user-images.githubusercontent.com/852547/120915543-a8520c00-c6bd-11eb-9ba1-e583ee036a64.png)

All the traces in nRFMicro are 0.2 mm. If you go sub 0.2 this calculator might help:

* https://www.omnicalculator.com/other/pcb-trace-current

![image](https://user-images.githubusercontent.com/852547/120915589-e3ecd600-c6bd-11eb-8f5a-a46c8e4a597b.png)

Also see related issue here:

* https://github.com/joric/nrfmicro/issues/38

Also read the story about the old Elite-C thing, bad diode choice (good read):

* https://medium.com/@keebio/the-case-of-the-wayward-elite-c-73f0fd691f88


## nRFMicro 1.1

Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) section. 

This is first release version featuring reversability, onboard On/Off switch and a voltage divider for measuring battery charge. There are almost no issues except battery gauge is kind of leaky (10K/13K divider leaks about 4.2V / 23K = 0.18 mA) but the 13K is the internal pull-down pin so you can turn it off in software by setting it to float (input with no-pull).

### PCBs

PCB gerbers for version 1.1 are also published on PCBS.io. I tried OSHPark's "After Dark" option (clear mask, black substrate) but the black mask on PCBS.io seems more practical. You may download or order it here:

* https://pcbs.io/share/46enW ($3.77 for 4 pcs, free international shipping from Miami FL, preferred)
* https://oshpark.com/shared_projects/4ov7EnoB (better quality, $4.70 for 3 pcs with shipping)

### Bill of materials

You can use either Aliexpress or [LCSC](https://lcsc.com/) (the latter was shipping [JLCPCB](https://jlcpcb.com/) boards in the same box). Mind that LCSC doesn't usually have [E73-2G4M08S1C](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C) modules and [MSK-12C02](https://www.aliexpress.com/wholesale?catId=0&SearchText=MSK%2012C02) switches in stock. Latest LCSC-compatible BOM: [nrfmicro_0_03_BOM.xlsx](https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro_0_03_BOM.xlsx).

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Small components for 10 boards cost about $10, and for extra $2 you can ship them all in a single package with a trackable shipping.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1C)
J2   |C165948|1|SMD|MC-372| USB-C 16-pin     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R1,R3|C14675 |2|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R8,R9   |C98220 |3|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6,R7|C22548 |2|0603|1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3   |C84263 |1|0603|Red | SMD LED             |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
C1,C2,C3|C1691  |3|0603|10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1   |C351408|1|SOT-23-3 | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |C82544 |1|SOD-123 |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C14879 |1|SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1   |C13712 |1|TH 2*6mm| 32.768KHz | Crystal (opt.)|[$0.87 / 10](https://www.aliexpress.com/item//32833684573.html)
J1   |C40943 |1|5P |5P 4 legs|MicroUSB (opt.)|[$0.46 / 10](https://www.aliexpress.com/item//32868434389.html)
SW1  |C16168 |1|SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)
Q2   |C88051|1|SOT-23-3 | AO3406 | N-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/33020379198.html)

* Blue LED comes with Red LED (5 colors 20 pcs each, you also get other colors)
* The 32.768 kHz external crystal is optional (QMK firmware does not use it), also see [1610 ones](https://www.aliexpress.com/item/33012635917.html)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### Board

#### Revision 1.1

![](https://camo.githubusercontent.com/b1a0917eefd68e4c39a7a39e212043a3a8d40bb4/68747470733a2f2f692e696d6775722e636f6d2f6b385647354f542e6a7067)

Revision 1.1 is precisely the same as 1.0 but 0.26 is internally connected to 0.04 (analog pin) to read battery voltage.

#### Revision 1.0

![](https://i.imgur.com/yiNclo1.jpg)

### Soldering

Put some kapton tape over MicroUSB pads before soldering top-mount USB-C (revisions 0.01 to 1.1). It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

### Solder Jumpers 

Revisions 0.03 to 1.1 use 16 solder jumpers to keep the antenna side up. This is used to maximize drop-in compatibility (many split keyboards use upside down mounted Pro Micros) especially if hotswap headers are already pre-soldered.

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

Top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

Newer revisions don't have those jumpers and supposed to be installed antenna side down.

Pin legends match pins only on the side where you have those solder jumpers soldered.

### Indicator LEDs

Onboard Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger). Onboard Blue LED is internally connected to the unused pin (P1.10) and controlled from firmware.

### Issues

#### Double reset doesn't work

There's an issue with Reset because GND is off by default, use tweezers on B- and RST instead of GND and RST to reset the module (double reset to open the USB drive). Software solution would be checking if usb is USB plugged in and enabling the power automatically (fixed in latest firmware). You can also send "dfu" to the serial port. Affected revisions are 1.0 and 1.1.

#### TRRS cable messes up the Switch pin on nRFMicro 1.1

nRFMicro powered directly from VCC pin (from TRRS) affects switch pin status.
I have no idea why. Something to do with the software pulldown on 0.26 or the ADC PWM on 0.04, I guess.
Kind of a serious issue, because switch pin is responsible for switching between USB/BT modes. Possible solution would be reading analog ADC data from pin 0.04 (check if it's more than 1V). Video: https://youtu.be/RLjTftCp_GA

![](https://i.imgur.com/nXk1p7F.png)

The way it works now is there's always a wireless connection between the slave and the master even if the master is in USB mode and both batteries are off. I just can't determine if battery is off because switch pin (aka battery presence pin) on the slave half is always 1. I'll fix that in the upcoming 1.2.

Regarding TRRS vs TRS - not sure if 3-wire cable transport actually works now, the firmware seems to have 4-wire I2C-transport only, no serial duplex (I don't have an I2C-compatible keyboard at the moment). But it's a VCC-only issue so transport doesn't really matter.

### Videos

Making wireless Jorne Classic 2.1 with nRFMicro 1.1:

[![](http://img.youtube.com/vi/CsANtp6a3YU/hqdefault.jpg)](https://youtu.be/CsANtp6a3YU)


* https://youtu.be/ZUOJoJSWu-E video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau) about E73 soldering
* https://youtu.be/3ojTlSJr4NA another video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau)
* https://youtu.be/7bNX6ZIGcIc assembling nRFMicro 1.1
* https://youtu.be/CsANtp6a3YU assembling a wireless keyboard

Youtube search:  https://www.youtube.com/results?search_query=nrfmicro

## nRFMicro 1.0

* https://oshpark.com/shared_projects/qKXfBu0d
* Added power mosfet
* Added battery pins
* Bridge pin 0.26 to pin 0.04/AIN2 using a piece of wire to read the battery voltage from the analog pin (affected versions 0.03 and 1.0, fixed in the upcoming 1.1.)

## nRFMicro 0.03

* https://pcbs.io/share/rEVPb
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-oshpark.zip
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-pcbs-io.zip
* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Convenient status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

### Shipping log for 0.03

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[SMDs from Vanxy](https://vanxy888.aliexpress.com/store/1911309) | 1 | $11.38 | 2019-04-23 | 2019-04-27 | 2019-05-06 | 13
[PCBS.io PCBs 0.03](https://pcbs.io/share/rEVPb) | 4 | $3.77 | 2019-04-23 | 2019-05-02 | 2019-05-14 | 21
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-04-23 | 2019-05-05 | 2019-05-17 | 24

### Soldering

* PCBs are published on PCBS.io: https://pcbs.io/share/rEVPb ($3.77 for 4 pcs with shipping, total)

![](https://i.imgur.com/rv2ljz0.jpg)

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (versions 1.1+ already use 0.04).
* See [[Soldering]] article about solder jumpers.

## nRFMicro 0.02

https://github.com/joric/nrfmicro/releases/tag/0.02

* Fixed 0.01 USB-C issues (the board is still double sided though)
* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

## nRFMicro 0.01

https://github.com/joric/nrfmicro/releases/tag/0.01

* https://oshpark.com/shared_projects/Oe5Xs77v
* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)

### Shipping log for 0.01

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-02-18 | 2019-02-19 | 2019-03-06 | 16
[OSHPark PCBs 0.01](https://oshpark.com) | 3 | $4.70 | 2019-02-23 | 2019-03-06 | 2019-03-23 | 28

![nRFMicro-0.01](https://github.com/user-attachments/assets/c441a0ab-21d2-487f-8771-9be6eedbd3c1)

![nRFMicro-0.01-battery-holder](https://github.com/user-attachments/assets/4a772fba-4ea5-4d3c-a523-2517dc66fb2c)

## TODO

* Move battery signal from 0.26 to analog pins (0.02-0.05 or 0.28-0.31) to actually read voltage (you can probably bridge 0.26 to the analog pin 0.04/AIN2 on the backside). See details [here](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52).

### Long term future plans (no TBD)

* Use [Goldfish](https://github.com/Dr-Derivative/Goldfish)-style Type-C midmount for the next generation, e.g. from [Aliexpress, $1.15 for 10 pcs](https://www.aliexpress.com/item/32998900371.html) (USB-C is way taller than everything else on the board, even the shielded module).
* Add power control mosfet to disconnect power-hungry switchboards such as HHKB Pro 2
* PCBA setup, see [[PCBA]] article
* High voltage supply option for nRF52840 (needs an inductor between VCC and DCCH and enabled DCDCEN0 register to activate the internal DC/DC converter, default is DCDCEN1).
* Maybe remap pins the way it would not need to solder underside pins at all? There would be 18 GPIOs on the outer edge if we reuse XL1/XL2 and P0.18 (RESET) pins (see [[Pinout]]). Reusing RESET might be impossible though.



## Misc

### PCBS.io plot options

**ONLY if you need to modify and reexport the board!** Manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer), and use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

**Note: PCBS.io doesn't support plated oval slots, use series of round drills instead.**

As of 2020-02-27 PCBS.io supports edge cuts but I'm still not getting proper oval slots, they must be properly pre-drilled.

### Videos

Soldering and flashing nRFMicro 0.03 (https://youtu.be/hTTLyR1nII0):

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

## Issues

### Power mosfet issue

Note power mosfet gate is floating if POWER_PIN is unintialized, so you can get random voltage (e.g 1.7V) on EXT_VCC, that rapidly discharges to zero. You need explicitly set POWER_PIN to 0 or 1 to enable or disable EXT_VCC.

### Charger control issue

With nRFMicro 1.3 make sure PROG_PIN is set to LOW by default. Never set PROG_PIN to HIGH, that may damage the charger.  Possible states are: output with LOW (10K resistor to GND, enables the charger), input with NOPULL (high-z, disables the charger), input with PULLDOWN (adds internal 13K resistor to the onboard 10K resistor, sets current to about 45 mA).

### False triggering issue

If you hold a key with tweezers and touch diode pads with bare fingers it presses random keys. Some neighbor keys are pressed simultaneously (e.g. RGB_MOD presses DELBNDS key). I have no idea why it happens. Maybe it's the lack of capacitors on the 1.3 comes into play. All soldered 1.3 modules are affected (PCBWay batch). Figures that 1.4 and generally all the boards are affected too so it's a common issue.

* **ONLY bare thingers and tweezers are affected (discovered 2020-08-11)**
* Note the very same keyboard works perfectly fine with regular Pro Micro (Jorne 2.1)
* It is a little bit less severe on battery power than on USB power (why?)
* All firmware is affected (not a QMK issue, Bluemicro too).

Video: https://youtu.be/X0pHlg528f8

[![](http://img.youtube.com/vi/X0pHlg528f8/hqdefault.jpg)](https://youtu.be/X0pHlg528f8)

What I tried to fix this issue (related image https://i.imgur.com/gGsFvIG.jpg):

* Soldered 10uF before AP2112K (filters LDO input, LDO output is already filtered with built in 4.7uF)
* Soldered 10uF between RAW and GND (filters the battery)
* Soldered 2M pull-down resistor for power output mosfet (pulls down floating gate)
* Desoldered TP4054 entirely

That didn't help. I got absolutely no results whatsoever. Not yet tried (in no particular order):

* Add even more caps? 3 caps perhaps, as in 1.1, including VCC cap?
* Checking all the pins for shorts/floating/feedback (maybe same issue as with the floating power mosfet)
* Soldering back the shielding, maybe removing the shield somehow affects continuity of the ground plane
* Desoldering RGB LEDs or trying a new keyboard without RGB (doesn't seem related)
* Replacing all the keyboard matrix diodes from 1N5819 I use to 1n4148 or something (works fine with Pro Micro though)

**Upd. reportedly changing diode direction in software to col2row fixes the issue. Then swap col and row pins.**

### Capacitors issue

There are no capacitors on the 1.3 board. E73 modules already has a few large 4.7uF inside the module, one is on the VDD pin. So all the regulated stuff on the output is covered with a large 4.7 uF cap.

As for USB input for TP4054 (MCP73831) the reason for the input capacitor is to ensure that the chip is stable and doesn't oscillate. Those issues are commmon with bad switched mode PSUs but USB should be perfectly stable. Also the battery works as a capacitor, doesn't really need one.

### Overlapping courtyards issue

1.3 footprints are kind of messed up for the JLCPCB SMT assembly I guess. Too much overlapping courtyards. Couldn't do it without overlapping. It's probably fixable with 0402 resistors, they have some 0402 parts in the basic catalog. 

![](https://i.imgur.com/zwncX5b.png)

## Design ideas

The design was mostly about easy soldering and cheap components. Moving towards PCBA could change a few things.

A few ideas (in no particular order, no ETA):

* Use a combined (anode anode cathode) schottky diode such as [BAT54C](https://www.vishay.com/docs/85508/bat54.pdf) to do usb/battery switching rather than the schottky/mosfet/pull resistor combination favored by adafruit/nicenano. Leaks more than the mosfet switch though.

## Status

* 2021-05-09 - [1.4t](https://github.com/joric/nrfmicro/tree/devel-1.4-topmount) branch tested (not me). Pictures: [jorne v3](https://cdn.discordapp.com/attachments/718844332760760422/840812704225558528/IMG_20210509_122218__01.jpg), [2.1](https://cdn.discordapp.com/attachments/718844332760760422/840812575142051850/IMG_20210509_092833__01.jpg), [PCBs](https://cdn.discordapp.com/attachments/718844332760760422/840761547734253608/20210509_092457.jpg). Moved SW1 0.4 mm up.
* 2021-02-02 - Soldered/tested 6 nRFMicro 1.4. FML. https://i.imgur.com/OZ6HEce.jpg https://i.imgur.com/T6hbzya.jpg
* 2021-01-29 - nRFNano 1.0 picked up. Everything works except radio (VSS_PA?): https://youtu.be/xmzxtMZCiEU
* 2021-01-11 - nRFNano 1.0 shipped ($41.16 total, $34.39 for parts and $6.77 shipping), see [picture](https://i.imgur.com/iTKEVBh.png)
* 2021-01-04 - nRFNano 1.0 ([[PCBA]] version with PCB USB-C connector and nRF52840 in AQFN-73) ordered on JLCPCB
* 2020-12-22 - Added new board BluePhage by /u/southpawengineer to the [[Alternatives]] section, check it out.
* 2020-12-18 - Got 0.8mm 1.4 PCBs from PCBWay, took 50 days. Drills are fine, good silk resolution. [my picture](https://i.imgur.com/8fIbN9M.jpg)
* 2020-12-05 - JLCPCB got nRF52840 https://jlcpcb.com/parts/componentSearch?searchTxt=nrf52840. See [[PCBA]].
* 2020-11-28 - Another failed PCB from OSHPark (old batch, fixed now). Not my picture: https://i.imgur.com/99t82Xc.jpg
* 2020-11-20 - Updated nRFMicro 1.4 OSHPark and gerbers because JLCPCB cuts through drills (-0.15mm) ([not my picture](https://i.imgur.com/QrqCVrc.png)).
* 2020-11-07 - Updated nRFMicro 1.4 OSHPark and gerbers because OSHPark messes up multiple drills ([not my picture](https://i.imgur.com/oxkVnTr.jpg)).
* 2020-10-29 - 1.4 PCBs ordered from PCBWay, https://www.pcbway.com/project/shareproject/nRFMicro_1_4.html
* 2020-10-15 - Looks like nRFMicro 1.4 is fully operational, pushed to master (I haven't tested them personally).
* 2020-10-14 - First nRFMicro 1.4 soldered and checked by [Ariamelon](https://github.com/Ariamelon), seems to work fine, now in testing stage.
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
* 2019-07-11 - soldered 2 more boards ([pic](https://i.imgur.com/tvgS765.jpg)), added testing guide to the Hardware section.
* 2019-07-08 - Built [Jorne Keyboard](https://github.com/joric/jorne/wiki
), uploaded a video (https://youtu.be/MHdYclGr3EE).
* 2019-05-20 - PCB 0.03 built and tested, everything works fine. [Video](https://youtu.be/ivS6rnsvafo).
* 2019-05-17 - Got [2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) from mail.
* 2019-05-15 - Got [PCBs 0.03](https://pcbs.io/share/rEVPb) from the manufacturer, USB footprints are OK, maybe fix plastic stems. Silk is mostly fine, needs adjusting. Plated slots look fine (maybe add a common shielding net). [Video](https://youtu.be/zy3RVpzz0n8).
* 2019-05-11 - Tried to [implement HHKB Pro 2 controller](https://geekhack.org/index.php?topic=57008.msg2464033#msg2464033) and realized I need a mosfet to switch off VCC line.
* 2019-05-10 - Added shipping estimate table to the Hardware page, check it out!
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

## Components

This article is NOT about Bill of Materials, it's about component substitutes. See [[Releases]] article for BOM. Also see [[Soldering]].

![welcome](https://user-images.githubusercontent.com/852547/183291284-29a564aa-333b-44a5-8adb-f0035c38dde9.png)
<br/>_Welcome to electronics! (1-wire SOT23 EEPROM actually exists, e.g. [AT21CS01](https://eu.mouser.com/datasheet/2/268/AT21CS01_AT21CS11_Serial_EEPROM_Unique_ID_Data_DS2-3048656.pdf))_

### Codes

This table helps to check part codes and spot a substitute part. Make sure that both package and description match.

Datasheet | Code | Package | Description | Comment | Aliexpress | nRFMicro
---|---|---|---|---|---|---
[2G4M08S1C](http://www.ebyte.com/en/downpdf.aspx?id=445) | S1C | SMD | nRF52840| 1M Flash / 256K RAM | [$3-$5 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1C)| All
[2G4M08S1CX](https://www.ebyte.com/downpdf.aspx?id=1320) | S1CX | SMD + IPEX | nRF52840 | 1M Flash / 256K RAM | [$6-$9 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1CX)| All
[2G4M08S1E](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1E | SMD | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| All
[2G4M08S1EX](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1EX | SMD + IPEX | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| All
[1N5819](https://www.diodes.com/assets/Datasheets/ds23001.pdf) |  S4 |SOD-323 | Schottky diode | 20V, 350 mA | [$0.84 / 100](https://www.aliexpress.com/item/32849879904.html) | >=1.2
[BAT60B](https://www.infineon.com/dgdl/Infineon-BAT60BSERIES-DS-v01_01-en.pdf?fileId=db3a304314dca3890115195908c50f0b) |  SL | SOD-323 | Schottky diode | 10V, 3A | [$0.94 / 20](https://www.aliexpress.com/item/1005001498312983.html) | >=1.2
[B0540WS-7](https://www.diodes.com/assets/Datasheets/B0540WS.pdf) | SF | SOD-323 | Schottky diode | 40V, 500 mA | [$2.00 / 10](https://www.aliexpress.com/item/4000546274459.html) | >=1.2
[MBR0540WS](https://www.y-ic.com/pdf/10c5681458/MBR0540-NL.pdf) | B4 | SOD-323 | Schottky diode | 40V, 500 mA | [$0.85 / 100](https://www.aliexpress.com/item/4000917132519.html) | >=1.2
[AO3406](http://www.aosmd.com/pdfs/datasheet/AO3406.pdf) | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/33020379198.html) |  <=1.1
[2n7002e](https://www.vishay.com/docs/70860/70860.pdf) | 7ERBC | SOT-23-3 | N-MOSFET | 60V, 240 mA | [$6.32 / 50](https://www.aliexpress.com/item/32908683685.html) | <=1.1
[Si2302](https://www.vishay.com/docs/70628/70628.pdf) | A7SHB | SOT-23-3 | N-MOSFET | 20V, 2.8A | [$0.95 / 50](https://www.aliexpress.com/item/33014985354.html) | <=1.1
[Si2301](https://www.vishay.com/docs/70627/70627.pdf)| A1SHB |SOT-23-3|P-MOSFET|20V, 2.3A | [$0.75 / 50](https://www.aliexpress.com/item/33014985354.html) | All
[Si2305](https://www.vishay.com/docs/70833/70833.pdf)| A5SHB |SOT-23-3|P-MOSFET|20V, 3.5A | [$1.50 / 50](https://www.aliexpress.com/item/33014985354.html) | All
[AO3407](http://www.aosmd.com/pdfs/datasheet/AO3407.pdf) | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/32491247912.html) | All
[TP4054](http://images.100y.com.tw/pdf_file/38-TP-TP4054x.pdf) | 54b6 | SOT-23-5 | Charger IC | up to 800 mA | [$0.78 / 10](https://www.aliexpress.com/item/32903061307.html) | All
[LTC4054](http://www.kontest.ru/datasheet/liner/ltc405442.pdf) | LTH7 | SOT-23-5 | Charger IC | up to 600 mA | [$0.60 / 20](https://www.aliexpress.com/item/32714940184.html) | All
[MCP73831](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KD** | SOT-23-5 | Charger IC | up to 500 mA | [$1.02 / 10](https://www.aliexpress.com/item//32714249253.html) | All
[MCP73832](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KR** | SOT-23-5 | Charger IC | up to 500 mA ([High-Z](#Chargers))| [$1.99 / 10](https://aliexpress.ru/item/33016908513.html) | All
[LN2054](https://datasheet.lcsc.com/szlcsc/NATLINEAR-LN2054Y42AMR_C141406.pdf) | 2YL6 | SOT-23-5 | Charger IC | up to 500 mA | [$0.99 / 10](https://www.aliexpress.com/item/32834325642.html) | All
[MCP73811](http://ww1.microchip.com/downloads/en/devicedoc/22036b.pdf) | KSB7 | SOT-23-5 | Charger IC (digital) | Switchable 85/450 mA | [$10.34 / 20](https://www.aliexpress.com/item/32977687533.html) | 1.2 only
[AP2112K-3.3](https://www.diodes.com/assets/Datasheets/AP2112.pdf) | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA, QC 55 uA | [$0.92 / 10](https://www.aliexpress.com/item/32884059737.html) | All
[LD3985](https://www.st.com/resource/en/datasheet/ld3985.pdf) | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA, QC 70 uA | [$0.82 / 10](https://www.aliexpress.com/item/4000046333275.html) | All
[XC6220](https://www.torexsemi.com/file/xc6220/XC6220.pdf) | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, QC 8 uA | [$4.00 / 30](https://www.aliexpress.com/item/4000271612572.html) | All
[MIC5216](https://www.mouser.com/datasheet/2/268/mic5216-1082365.pdf) | LH33 | SOT-23-5 | LDO Regulator | 3.3V 500 mA, QC 3-8 uA | [$6.54 / 20](https://aliexpress.com/item/32603509778.html) | All
[FC1610AN](https://www5.epsondevice.com/en/products/crystal_unit/fc1610an.html)|A***L|1610|32.768 kHz Crystal|1.65x1.05mm|[$3.37 / 10](https://www.aliexpress.com/item/33012635917.html) | 1.4
[FC-12M](https://datasheet.lcsc.com/lcsc/1810251322_KDS-Daishinku-1TJG125DR1A0019_C93231.pdf)|DA***|2012|32.768 kHz Crystal|2.0x1.2mm|[$2.67 / 10](https://www.aliexpress.com/item/32991925425.html) | 1.4
[FC-135](https://jlcpcb.com/parts/componentSearch?searchTxt=C32346)|A****|3215|32.768 kHz Crystal|3.2x1.5mm|[$1.90 / 10](https://www.aliexpress.com/item/1005003008025686.html) | 1.4

* Aliexpress is mostly Vanxy store because of combined shipping (beware, he often ships LTC4054 as TP4054).

### Substitutes

Choose components with the largest forward current and smallest QC (leak), e.g. XC6220 is better than AP2112.

* AP2112 LDO regulator (600 mA with 55 uA leak) is replaceable with a much better XC6220 (1A with 8 uA leak).
* 1N5819 Schottky diode (350 mA) is replaceable with 3A BAT60B (still heats up pretty substantially with 10+ RGB LEDs).
* LTC4054 charger (600 mA) is replaceable with more reliable 500 mA MCP73831 (noname China vs USA Microchip).

#### Chargers

Note that on charge complete the STAT pin on MCP73831 goes HIGH where as on MCP73832 it becomes High-Z (high impedance, i.e. it becomes disconnected). Hasu uses MCP73832 in his [HHKB controller](https://github.com/tmk/HHKB_controller) to avoid leaking back to VUSB but it doesn't really seem to matter here, I used both MCP73831 and MCP73832 (should be better) without any issues. There's no essential difference if there's HIGH on both ends or one end is floating, both turn LEDs off when charging is done.

#### Looting

You can salvage a few parts from the old computer motherboards (they are mostly unrelated to nRFMicro):

* Resistors (very few useful ones, mostly 22 Ohm and/or resistor arrays).
* A few 10 uF or 15 uF ceramic capacitors under the CPU, mostly 0.1 uF elsewhere.
* Many 2n7002 N-MOSFETS marked 7Ex or 702x, a few or no P-MOSFETS marked TR7x, lots of useless transistors.
* Shottky diodes marked SL or S4 (mostly useless Schottky diode pairs in SOT-23 - KJE or 65s).
* 32.768 kHz crystal in a cylindrical package, 25 MHz chip crystal in SMD package.

#### Alternative modules

There's currently shortage of E73 2G4M08S1C so there are alternative modules arrived lately:

* [2G4M08S1CX](https://aliexpress.com/wholesale?SearchText=2G4M08S1CX) - needs external antenna with IPEX connector.
* [2G4M08S1E](https://aliexpress.com/wholesale?SearchText=2G4M08S1E) - nRF52833-based (half Flash, no Python). Lacks 1.11 (D0), needs wire jumper. Also it might not run full ZMK with OLED/RGB support because it's larger than 512K. **Upd.** nRF52833 are now supported by ZMK https://github.com/zmkfirmware/zmk/pull/912

See pinout here https://github.com/joric/nrfmicro/wiki/Pinout#e73-2g4m08s1cx

##### Antennas

You can buy E73-compatible IPEX-I antennas here:

* https://www.aliexpress.com/item/4001282492257.html (1 pcs)
* https://www.aliexpress.com/item/4000141195687.html (5 pcs)

![](https://ae01.alicdn.com/kf/He3616026ea6241a98047560798700566E/5PCS-Lot-TX2400-FPC-5015-2-4GHz-FPC-Wifi-Antenna-3-0dBi-Omnidirectional-4g-FM-Antennas.jpg)

Looks like it's also possible to solder ceramic antenna in place of connector ([source](https://discord.com/channels/675924128108118016/718844332760760422/898944813251051561)):

![IMG_20211016_224230__01](https://user-images.githubusercontent.com/852547/137601389-7f112970-4f43-40f9-984e-b9fe560ef50e.jpg)

#### Resistors

* 100K in the power selector may be replaced with 820K or 2M, it only affects opening time (t = 3nC/5V*2M = ~1200uS)
* 10K in the charger (100 mA current) may be replaced to 2K (max) if you have > 500 mAh batteries (1C rate is 1000/R)

#### LED Polarity

LED polarity: **align square bracket on the PCB and the side of the LED painted green**.

![polarity](https://user-images.githubusercontent.com/852547/213743414-1289320e-da65-451b-a440-3047a316a011.jpg)

The negative electrode of the LED is marked by the green color on the front. The negative electrode of the PCB pad is marked by a silk screen 匚 frame. You do not really need to look at the diode back, ever. It's the standard SMD LED footprint, nobody changes that (see [#17](https://github.com/joric/nrfmicro/issues/17), [#39](https://github.com/joric/nrfmicro/issues/39)).

#### LDO

##### AP2112K

AP2112K 3.3V LDO leaks around 55uA in work load (0.055mA, 100 mAh in 2.5 months):

![](https://i.imgur.com/s5Yrfge.jpg)

Note the internal 3M pulldown that is responsible for about 1.5 uA of the overall 55uA leak:

![](https://i.imgur.com/al3XEEg.png)

If you're strapped on space/money you can use the xc6220, which pulls around 8uA in PS (Power Saving) mode. Much better than the ~55uA of the ap2112k. xc6220 can also output more amperage.

If you have the space and money, there's a big line of TI Buck and Buck/Boost switching regulators that have very low quiescient power 4-30uA, which means you keep low power use when sleeping, but when running, you get efficiency in the 90%s, which is quite good compared to the ap2112k/xc6220. Check TIs website or look for TPS62/TPS63 lines of products.

##### XC6220

XC6220 is better than AP2112K. It's SOT-23-5 with the same pinout. It supports HS (High Speed) and PS (Power Saving, ~1-10mA range) modes.
Bluetooth transmission is about 1.2-1.6 mA peak so we're mostly going to be in the PS mode.

* https://www.torexsemi.com/file/xc6220/XC6220.pdf

![image](https://user-images.githubusercontent.com/852547/122690340-617a1f80-d242-11eb-98cf-1aceec55da8c.png)

![](https://i.imgur.com/DCtBgaC.png)

* https://www.aliexpress.com/item/4000271612572.html XC6220B331MR-G, AP2112K-3.3 substitute (8uA vs 55uA leak).

##### TPS7A2633

Alternative to the XC6220, seems cheaper with 1/4th the quiescent. TPS7A2633 is the specific chip with 3.3 output

* https://www.ti.com/lit/ds/symlink/tps7a26.pdf

Only concerning piece is it looks like the quiescent spikes when you're within 1V of the output

![image](https://github.com/joric/nrfmicro/assets/852547/0f49eb74-c88e-469b-9b4e-5fe3628c4026)

I wonder if this is the same for the 3.3V one, batteries really live in that 1V difference.

Another interesting alternative: https://www.st.com/resource/en/datasheet/ld39130s.pdf

Probably the winner: https://www.richtek.com/assets/product_file/RT9080/DS9080-07.pdf

##### Misc

Looking at the graphs makes the xc6504 even more interesting though, seems like for 1-2 mA Bluetooth transmissions it could actually be as low as 1 uA working current, and the xc6504 is quite cheap on lcsc.

#### Crystal

There are two types of crystals on the board. The 32M crystal is mandatory (it runs MCU), the 32K external crystal is optional.

The 32K (32.768 kHz) external crystal (XTAL) can help running precompiled 3-rd party firmware and improve battery life (not much, the difference is just about 0.008 mA, so it's practically useless). Neither [[ZMK]] nor [[QMK]] use it by default. You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h`.

An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:

* The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA.
* The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average
* The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal.

In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal.


##### 1610 Package

You can use small crystals in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They can be soldered directly to the top of the Bluetooth module (polarity doesn't matter). Later revisions have dedicated footprint.

* https://www.aliexpress.com/item/33012635917.html (32.768 Khz crystal in 1610 package)

![crystal-inline](https://user-images.githubusercontent.com/852547/134743508-0c06049e-c1bd-49f3-bf06-f3230dc19d48.jpg)


##### 3215 package

It's possible to replace 1610 package with 3215 package on nRFMicro 1.4. It barely fits but it works.

![crystal-14](https://user-images.githubusercontent.com/852547/134743497-b9783663-207c-4a2a-a178-1a42fb44b8f2.jpg)

Got this crystal on JLCPCB, see [[PCBA]] article, part number https://jlcpcb.com/parts/componentSearch?searchTxt=C32346

![crystal-14-2](https://user-images.githubusercontent.com/852547/134743504-059d1844-075b-406f-a0e0-b41b6c2aa933.jpg)

##### Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no polarity, no capacitors, and no grounding needed). 

* https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061
* https://www.aliexpress.com/item/32833684573.html (32.768 Khz crystal in cylindrical 2*6 mm package)

![crystal-barrel](https://user-images.githubusercontent.com/852547/134743507-b926fc2f-4d73-4602-95e9-75cca30a6fb6.jpg)


##### Links

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal

### RGB

RGB is fully supported by [[ZMK]] now. Video:

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

You may use any addressable RGB leds, if you enable VCC control in firmware. There was an RGB leak issue in the earlier versions. Now all the latest nRFMicro releases have the output switch that cuts off external VCC so there's no leak anymore.

**nRFMicro doesn't have the RGB leak issue anymore (software controlled EXT_GND since 1.0, EXT_VCC since 1.2).**

The problem is that addressable RGB LEDs draw up to 1 mA each when off.

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf (see "Static power consumption")
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use

Possible solutions would be desoldering ALL LEDs or cutting VCC line on the Corne/Helidox boards or/and adding a software-controllable
switch to the power bus. The only source of power on the keyboard is the keyboard controller so if we disconnect VCC or GND pins internally, we completely prevent the battery leak. Historically there were two methods:

* ЕXT_VCC - software-controlled VCC output from the controller
* EXT_GND - software-controlled GND output from the controller

It's either EXT_VCC or EXT_GND, not both. Note keyswitch matrix works no matter what, because it's wired directly to gpio pins.

#### P-MOSFET-based switch for EXT_VCC

Some nRFMicros disable external VCC bus with a P-MOSFET. The 2M pull-down resistor keeps the switch open by default. There's a tradeoff in battery leak (I = 3.3V/2M = ~1.65 uA) vs mosfet opening time (t = 3nC/3.3V*2M = ~1800uS) for the 2M resistor.

You can keep LEDs turned off indefinitely and the keyboard matrix still works (it's connected to its own bus through the MCU). The GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the High state on the power pin even during a deep sleep, preserving the battery.

TL;DR: this switch works in reverse, high level on the POWER_PIN sets low level on EXT_VCC.

![](https://i.imgur.com/x4iiw9G.jpg)

#### N-MOSFET-based switch for EXT_GND

nRFMicro boards prior to 1.2 were cutting off external GND (not VCC). The schematic (taken from Hasu Alt controller) is somewhat flawed, it leaks current if the pin is not in the Hi-Z state (set the pin to input to save power). You can significantly reduce battery leak with 100K, 1M or even 2M resistor.

```
<Joric> hasuTMK, can you please elaborate about power control from Alt controller?
apparently when power pin is GND it leaks about 0.5 mA straight to the ground. or not?
how to make it battery friendly?
<Joric> people say 100K or even 1M will do, mosfet doesn't need much current
<Joric> i'm just wondering what were you thinking
<hasuTMK> It is just for sake of my assembly process. I also think you can use those values.
```

You can replace R = 10K with R = 2M (gate charge q = 3nС max, at Vgs = 4.5V). After that we get only 1.65uA leakage current (I = 3.3V/2M) with ~ 450uS mosfet opening time (t = q/I = 3nC/1.65uA).

![](https://i.imgur.com/iUnn78r.jpg)


#### LDO-based switch (EN pin)

Another possible solution is to use a single 3.3V or 5V LDO (Low Dropout Regulator) to control VCC output. There's EN pin on the regulator that enables output voltage at a logical High, so you get both regulated output and a trigger without pull-up resistors. The problem is to use it you would need a second LDO (or use an internal LDO if any) to power MCU separately.

You can use AP2112K-3.3-TRG1 in SOT-23-5 package, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3, $6 for 100 pcs, marked 4A2D, probably XC6204)

#### Other methods

You can also try adding power switching circuit to the keyboard. It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch. You can cut off the OLED screen as well.

Circuitjs simulation for the power switch: https://tinyurl.com/t9ayker

[![](https://i.imgur.com/eMkYgma.jpg)](https://tinyurl.com/t9ayker)

The "Hasu scheme" (see [HHKB_controller_revG.pdf](https://github.com/tmk/HHKB_controller/blob/master/schematic/HHKB_controller_revG.pdf)) sets power pin (PORTD) to low to disable switchboard ("input with pull-up" is not related to the power switch, it's another circuit, matrix output, PORTB). See [hhkb_avr.h](https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hhkb/hhkb_avr.h#L51). For the power switch we just set mosfet pin to High for ON and set it Low for OFF.

```cpp
static inline void KEY_POWER_OFF(void) {
    /* input with pull-up consumes less than without it when pin is open. */
    DDRB = 0x00; PORTB = 0xFF;          // change pins input with pull-up
    DDRD |= (1<<4); PORTD &= ~(1<<4);   // MOS FET switch off
}
```

So the options are:

1. Single N-MOSFET (Si2036) disconnects GND, usually there's no room for the second GND net.
2. Single P-MOSFET (AO3047) disconnects VCC at 1, interferes with deep sleep on some MCUs
3. Two mosfets and a resitor to model high-side switch with active-high enable pin.
4. Solid state relay (also high-side switch with active-high enable pin).
5. Voltage regulator and the EN pin (also high-side switch with active-high enable pin).

Possible 2 mosfet solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Possible solid state relay solution in SOT-23-5: [G5243A](https://www.aliexpress.com/item/32906275427.html) ([Vanxy store](https://vanxy888.aliexpress.com/store/1911309)).

![](http://images.vfl.ru/ii/1513688180/e318d121/19850638_m.png)

Wire POWER_PIN to EN, GND to GND, VCC to IN, LVCC to OUT. Capacitors are not necessary.

* G5243A substitutes (high-side switch with active-high enable pin): AP2821, RT9724.
* Other possible substitutes (different pinout):
RT9711
NCP380
FP6861
RT9706
AAT4612
AAT4250
AAT4610
AAT4618
NCT3521U
MIC5214
RT9702
PI5PD2051B, 41B
PI5PD2061, 65
R5524N
LN9701
AOZ1310
YF9001
SiP4610
AAT4614
R5523N
SC1301A/B.

Possible LDO solution in SOT-23-5: AP2112K-3.3-TRG1, XC6220B331MR-G, generally all the LDO regulators with the EN pin.

### References

* http://www.smdmark.com (probably the best SMD codes lookup site, in Chinese, understands ABx notation)
* http://caxapa.ru/codebook another SMD codes search
* [Methods preventing reverse current in LDOs](https://e2e.ti.com/blogs_/b/powerhouse/archive/2018/07/25/ldo-basics-preventing-reverse-current-in-ldos)
* https://connectorbook.com/identification.html Connector identification chart

