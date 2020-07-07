The latest tested version is 1.1. Schematic and gerbers are available in the [releases](https://github.com/joric/nrfmicro/releases) section.

PCB gerbers for version 1.1 are now published on PCBS.io. I tried OSHPark's "After Dark" option (clear mask, black substrate) but the black mask on PCBS.io seems more practical. Download or order here:

* https://pcbs.io/share/46enW ($3.77 for 4 pcs, including shipping from Miami FL, preferred)
* https://oshpark.com/shared_projects/4ov7EnoB (better quality, $4.70 for 3 pcs with shipping)
* https://jlcpcb.com (you can order 30 boards for about $5 but shipping will cost another $7)

## Bill of materials

You can use either Aliexpress or [LCSC](https://lcsc.com/) (the latter was shipping [JLCPCB](https://jlcpcb.com/) boards in the same box). Mind that LCSC doesn't usually have [E73-2G4M08S1C](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C) modules and [MSK-12C02](https://www.aliexpress.com/wholesale?catId=0&SearchText=MSK%2012C02) switches in stock. Latest LCSC-compatible BOM: [nrfmicro_0_03_BOM.xlsx](https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro_0_03_BOM.xlsx).

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Small components for 10 boards cost about $10, and for extra $2 you can ship them all in a single package with a trackable shipping.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C165948|1|SMD|MC-372| USB-C 16-pin     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R1,R3|C14675 |2|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R8,R9   |C98220 |3|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6,R7|C22548 |2|0603|1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3   |C84263 |1|0603|Red | SMD LED             |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
C1-C3|C1691  |3|0603|10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1   |C351408|1|SOT-23-3 | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |C82544 |1|SOD-123 |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C14879 |1|SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1   |C13712 |1|TH 2*6mm| 32.768KHz | Crystal (opt.)|[$0.87 / 10](https://www.aliexpress.com/item//32833684573.html)
J1   |C40943 |1|5P |5P 4 legs|MicroUSB (opt.)|[$0.46 / 10](https://www.aliexpress.com/item//32868434389.html)
SW1  |C16168 |1|SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)
Q2   |C88051|1|SOT-23-3 | AO3406 | N-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/33020379198.html)

* Blue LED comes with Red LED (5 colors 20 pcs each, you also get other colors)
* The 32.768 kHz external crystal is optional (QMK firmware does not use it)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### Batteries

I'm using 301230 Li-Po batteries, they sit flush and fit snugly between two hotswap headers ([picture](https://i.imgur.com/ZJabnat.jpg)). Battery uses B+ (or RAW) and GND pins (check for 4.2V charging voltage after assembly). 

* https://www.aliexpress.com/item/32831998939.html 301230, 80(110?) mAh, $8.81 for 10 pcs

Avoid reverse polarity! 1N5819 or MCP73831 fry first. Non-chargeable batteries need desoldering the charger PROG resistor.

#### Battery Life

Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life on twitter:

* https://twitter.com/_gonnoc/status/1108306431579553794

_It higly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in stanby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 130 mAh battery in about 130/0.2 = 650 hours (27 days). With 2500 mAh battery that would be about 2500/0.2 = 12500 hours (520 days).

Also check out this video by [jpconstantineau](https://github.com/jpconstantineau) (he counts 1.2-1.5 mA average): https://youtu.be/bMEYIw4oQrw

### SWD Programmer

To flash the bootloader you may need either J-Link or ST-LINK/V2 or the Bluepill board. Original J-Link is pretty expensive, generic ST-LINK/V2 [can't unlock nRF52](https://stackoverflow.com/a/52723152/1191438) so the only option left is Bluepill. Bluepill needs Blackmagic firmware and external UART to program the Blackmagic firmware, but it also provides an additional virtual COM port for debugging.

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/item/32583160323.html) ($1.56)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98, if you don't have an UART adapter)

![](https://i.imgur.com/ds9N8w1.jpg)

To upgrade Bluepill, hook up an UART adapter first (A9 - RX, A10 - TX). Set Bluepill jumpers to bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0). Run STM32 Flash loader demonstrator, flash blackmagic_dfu.bin at offset 0x08000000 with "Erase all" option then flash blackmagic.bin at 0x08002000 with "Erase necessary pages" option. Don't forget to put jumpers back. After flashing unplug UART adapter, set jumpers back, plug in USB and update USB drivers with libusb from [Zadig](https://zadig.akeo.ie/) to get the ID mapped to the USB driver.

* [STM32 Flash loader demonstrator](https://www.st.com/en/development-tools/flasher-stm32.html) (official STM32 firmware flasher)
* [blackmagic_dfu.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic_dfu.bin) (blackmagic bootloader)
* [blackmagic.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic.bin) (stripped down to 57kb as written [here](https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/), only stm32f1 and nrf5x supported)

If it's not upgrading via UART it's probably board revision/resistor issues, fix as here https://github.com/joric/bluetosis/issues/13. Read more about flashing the Bluepill here: https://github.com/joric/bluetosis/wiki/Uploading. Read more about unlocking and flashing the nRFMicro bootloader in the [[Software]] article. 

## Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron.

The soldering scheme for 1.1 is the same as for 1.0. Previous versions moved to [[Archive]].

![](https://i.imgur.com/yiNclo1.jpg)


* The 4.7K resistor sets Li-Po charging current (1000/Rprog, so 1000/4.7 ~= 212 mA). Replaced with 10K for 100 mAh batteries (mA value should not exceed mAh value). You can use 5.1K for large batteries (1000/5.1K ~= 196 mA).

* E73 modules are a little bit too [large](https://i.imgur.com/0ePD3N0.jpg) to fit between two hotswap headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering.

* Pre-tin and flux inner pads (important). Use solder wick to make a thin layer to level the module. After soldering the outer pins, heat the pads from the other side and add more solder, if needed.

* Put some tape over MicroUSB pads before soldering the USB-C connector. It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (version 1.1 already has this bridge).


### Solder Jumpers

Many split keyboards use upside down mounted Pro Micros. You can use solder jumpers to keep the antenna side up. top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

### Indicator LEDs

Onboard Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger). Onboard Blue LED is internally connected to the unused pin (P1.10) and controlled from firmware.

### External Crystal

The 32.768 kHz external crystal (xtal) could improve battery life (just a tad, about 0.008 mA) and help running precompiled 3-rd party firmware. You can solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) (just two pins - XL1/XL2, no capacitors, and no grounding needed). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). There are also [smaller crystals](https://www.aliexpress.com/item/33012635917.html) in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module.

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal

_An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:_

1. _The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA._
2. _The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average_
3. _The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal._

_In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal._



## Testing

Testing firmware for nRFMicro (copy this file to the USB Mass Storage device):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently with LED- via 1K resistor. LED should blink on all GPIO pins. If it doesn't blink, it's mostly bad soldering on the underside pins (maybe you forgot to pre-tin them), add more solder to the pads on the other side and heat them well to fill the gaps.

## Issues

* Double reset doesn't work

There's an issue with Reset because GND is off by default, use tweezers on B- and RST instead of GND and RST to reset the module (double reset to open the USB drive). Software solution would be checking if usb is USB plugged in and enabling the power automatically (fixed in latest firmware). You can also send "dfu" to the serial port. Affected revisions are 1.0 and 1.1.

## Videos

Soldering and flashing nRFMicro 0.03 (https://youtu.be/hTTLyR1nII0):

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

* https://youtu.be/ZUOJoJSWu-E video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau) about E73 soldering
* https://youtu.be/3ojTlSJr4NA another video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau)
* https://youtu.be/7bNX6ZIGcIc assembling nRFMicro 1.1
* https://youtu.be/CsANtp6a3YU assembling a wireless keyboard

Youtube search:  https://www.youtube.com/results?search_query=nrfmicro

### Untested revisions

Version [1.3-pre-release](https://github.com/joric/nrfmicro/releases/tag/1.3) is a little bit thinner, but it's non-reversible and there is no on/off switch on board. If you have parts for 1.1 and want to build 1.3 for testing you just need the midmount connector, 820K/2M resistors (same 0603 packages) and a smaller (SOD-323) diode. [TP4054 charger](https://www.aliexpress.com/item/32903061307.html) is the same as MCP73831, but a little bit cheaper.

TL;DR: 1.1 is reversible and has an on/off switch on board. 1.3 is thinner but its NOT TESTED so it might not work at all i could miss a trace or something.

* https://pcbs.io/share/rb5Oj (1.3 PCBs, $3.77 for 4 pcs including shipping)
* [Midmount USB-C connector for 1.6 mm PCBs](https://www.aliexpress.com/item/32998900371.html)
* [820K and 2M resistors (0603 packages)](https://www.aliexpress.com/item/32847135098.html) for the battery voltage measuring circuit
* [Schottky 1N5819 diode is now SOD-323](https://www.aliexpress.com/item/32849879904.html) (smaller)

It's currently in testing stage. Read more about 1.3 here https://github.com/joric/nrfmicro/wiki/Issues#13

![](https://i.imgur.com/Pvq5TO2.jpg)

