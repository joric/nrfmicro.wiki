Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) section. 

This is first release version featuring onboard On/Off switch, voltage divider for measuring battery voltage and reversability. There are almost no issues except battery gauge is kind of leaky (10K/13K divider leaks about 4.2V / 23K = 0.18 mA) but the 13K is the internal pull-down resistor so you can turn it off in software by setting it to float (input with no-pull).

### PCBs

PCB gerbers for version 1.1 are also published on PCBS.io. I tried OSHPark's "After Dark" option (clear mask, black substrate) but the black mask on PCBS.io seems more practical. You may download or order it here:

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

## Solder Jumpers 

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