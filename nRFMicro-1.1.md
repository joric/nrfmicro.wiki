### PCBs

PCB gerbers for version 1.1 are now published on PCBS.io. I tried OSHPark's "After Dark" option (clear mask, black substrate) but the black mask on PCBS.io seems more practical. You may download or order it here:

* https://pcbs.io/share/46enW ($3.77 for 4 pcs, free international shipping from Miami FL, preferred)
* https://oshpark.com/shared_projects/4ov7EnoB (better quality, $4.70 for 3 pcs with shipping)

### Bill of materials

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
* The 32.768 kHz external crystal is optional (QMK firmware does not use it), also see [1610 ones](https://www.aliexpress.com/item/33012635917.html)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron.

The soldering scheme for 1.1 is the same as for 1.0. Previous versions moved to [[Archive]].

![](https://i.imgur.com/yiNclo1.jpg)


* The 4.7K resistor sets Li-Po charging current (1000/Rprog, so 1000/4.7 ~= 212 mA). Replaced with 10K so it could charge 100 mA batteries at 1C rate (Icharge = 1000V/Rprog). You can use 5.1K for large batteries (1000/5.1K ~= 196 mA).

* E73 modules are a little bit too [large](https://i.imgur.com/0ePD3N0.jpg) to fit between two hotswap headers when the board is flipped, so you might want to file the sides a little bit (~0.1mm) before soldering.

* Pre-tin and flux inner pads. Use solder wick to level the module. After soldering the outer pads, heat inner pads from the other side. If there's no contact scrape them with a thin wire through the holes and add more solder, if needed.

* Put some tape over MicroUSB pads before soldering the USB-C connector. It works fine without that (there's a small gap) but it's better to make sure that they are insulated.

* Version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2) to read the actual battery voltage (version 1.1 already has this bridge).


### Solder Jumpers

Many split keyboards use upside down mounted Pro Micros. You can use solder jumpers to keep the antenna side up. top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

### Indicator LEDs

Onboard Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger). Onboard Blue LED is internally connected to the unused pin (P1.10) and controlled from firmware.


### External Crystal

The 32.768 kHz external crystal (xtal) could improve battery life (just a tad, [about 0.008 mA](https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal)) and help running precompiled 3-rd party firmware. You can solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) or [here](https://i.imgur.com/pX2y39k.jpg) (just two pins - XL1/XL2, no capacitors, and no grounding needed). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). There are also [smaller crystals](https://www.aliexpress.com/item/33012635917.html) in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module.


### Issues

* Double reset doesn't work

There's an issue with Reset because GND is off by default, use tweezers on B- and RST instead of GND and RST to reset the module (double reset to open the USB drive). Software solution would be checking if usb is USB plugged in and enabling the power automatically (fixed in latest firmware). You can also send "dfu" to the serial port. Affected revisions are 1.0 and 1.1.

### Videos

Soldering and flashing nRFMicro 0.03 (https://youtu.be/hTTLyR1nII0):

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

Making wireless Jorne Classic 2.1 with nRFMicro 1.1:

[![](http://img.youtube.com/vi/CsANtp6a3YU/hqdefault.jpg)](https://youtu.be/CsANtp6a3YU)

* https://youtu.be/ZUOJoJSWu-E video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau) about E73 soldering
* https://youtu.be/3ojTlSJr4NA another video from [jpconstantineau](https://www.reddit.com/user/jpconstantineau)
* https://youtu.be/7bNX6ZIGcIc assembling nRFMicro 1.1
* https://youtu.be/CsANtp6a3YU assembling a wireless keyboard

Youtube search:  https://www.youtube.com/results?search_query=nrfmicro
