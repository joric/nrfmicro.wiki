## Bill of materials

All components are for the latest version (currently 0.03), unless stated otherwise.

There's an [LCSC.com](https://lcsc.com/bom.html) compatible BOM in the [releases section](https://github.com/joric/nrfmicro/releases). Mind that if you're ordering at LCSC, you might have to order [E73-2G4M08S1C](https://www.aliexpress.com/item//32906661666.html) modules and [MSK-12C02](https://www.aliexpress.com/item//32856542440.html) switches separately.

* Direct link to LCSC-compatible BOM: [nrfmicro_0_03_BOM.xlsx](https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro_0_03_BOM.xlsx)

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Most components sell for about $1, and there's a possibility to ship them all at once with AliExpress Standard Shipping for extra $1.47 (takes about 1-2 weeks). $10 worth of small SMD components would be enough for 10 boards.

Name | LCSC PN | Pcs | Package | Value | Description | Aliexpress
---|---|---|---|---|---|---
U1   |[C331405](https://lcsc.com/search?q=C331405)|1|SMD|2G4M08S1C | E73-2G4M08S1C |[$5.59](https://www.aliexpress.com/item//32906661666.html), [$7.30](https://www.aliexpress.com/item//32944356249.html)
J2   |[C136423](https://lcsc.com/search?q=C136423)|1|SMD|USB-C | USB-C 16 pin      |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R2,R3|[C14675](https://lcsc.com/search?q=C14675) |2|603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R8   |[C98220](https://lcsc.com/search?q=C98220) |1|603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|[C105580](https://lcsc.com/search?q=C105580)|2|603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R1   |[C99782](https://lcsc.com/search?q=C99782) |1|603|4.7K | SMD Resistor       |[$0.61 / 100 ](https://www.aliexpress.com/item//32847135098.html) [1]
R6,R7|[C22548](https://lcsc.com/search?q=C22548) |2|603|1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3   |[C84263](https://lcsc.com/search?q=C84263) |1|603|Red LED | Red LED         |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2   |[C84266](https://lcsc.com/search?q=C84266) |1|603|Blue LED | Blue LED        |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html) [2]
C1-C3|[C1691](https://lcsc.com/search?q=C1691)  |3|603|10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1   |[C351408](https://lcsc.com/search?q=C351408)|1|SOT-23-3 | AO3407 | P-MOSFET    |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |[C82544](https://lcsc.com/search?q=C82544) |1|SOD-123 |1N5819| Schottky Diode |[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |[C51118](https://lcsc.com/search?q=C51118) |1|SOT-25|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |[C14879](https://lcsc.com/search?q=C14879) |1|SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1   |[C13712](https://lcsc.com/search?q=C13712) |1|2x6mm | 32.768KHz | Crystal     |[$0.34 / 10](https://www.aliexpress.com/item//33009232571.html) [3]
J1   |[C40943](https://lcsc.com/search?q=C40943) |1|5P |Micro-B|MicroUSB 4 legs         |[$0.46 / 10](https://www.aliexpress.com/item/32868434389.html) [4]
SW1  |[C16168](https://lcsc.com/search?q=C16168) |1|SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)

* [1] The 4.7K resistor is optional (can be replaced with 5.1K)
* [2] The Blue LED is covered by the previous position
* [3] The 32.768 kHz external crystal is optional (QMK firmware does not use it)
* [4] You don't need to buy Micro USB if you're planning to use USB-C only

### SWD Programmer

You will need an SWD programmer to flash new bootloader (see [[Software]]). The best option is to get a Bluepill board (you will also need UART adapter [to program it](https://github.com/joric/bluetosis/wiki/Uploading#blackmagic-preferred), if you don't have one).

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/item/32583160323.html) ($1.77)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item/32650897782.html) ($0.98)

### PCB manufacturers

PCBS.io gerbers are now [published on PCBS.io](https://pcbs.io/share/rEVPb), so you don't even need to download anything. Takes about 9 days for the fabrication (black mask), ships with international USPS tracking number and costs $3.77 total, might be the best PCB manufacturer yet.

* https://pcbs.io/share/rEVPb - $3.77 for 4x with shipping (no edge cuts, no slots, but works)
* https://oshpark.com - $4.70 for 3x with shipping (shipping is longer, takes a month)

#### PCBS.io plot options

In case you need to modify and plot the board yourself, manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer, KiCad can't convert oval holes automatically), then use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers"
* enable "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

### Shipping log

#### 0.01

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-02-18 | 2019-02-19 | 2019-03-06 | 16
[OSHPark PCBs 0.01](https://oshpark.com) | 3 | $4.70 | 2019-02-23 | 2019-03-06 | 2019-03-23 | 28

#### 0.03

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[SMDs from Vanxy](https://vanxy888.aliexpress.com/store/1911309) | 10 | $11.38 | 2019-04-23 | 2019-04-27 | 2019-05-06 | 13
[PCBS.io PCBs 0.03](https://pcbs.io/share/rEVPb) | 4 | $3.77 | 2019-04-23 | 2019-05-02 | 2019-05-14 | 21
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-04-23 | 2019-05-05 | 2019-05-17 | 24

## nRFMicro pinout

nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro
:----:|:----:|:----:|:----:|:----:|:----:
P0.6  |D3    |PIN1  |PIN24 |RAW   |RAW
P0.8  |D2    |PIN2  |PIN23 |GND   |GND
GND   |GND   |PIN3  |PIN22 |RST   |P0.18
GND   |GND   |PIN4  |PIN21 |VCC   |VCC
P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30
P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31
P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29
P0.13 |C6    |PIN8  |PIN17 |F7    |P0.2
P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13
P0.9  |E6    |PIN10 |PIN15 |B3    |P0.3
P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28
P1.6  |B5    |PIN12 |PIN13 |B6    |P1.11

### nRFMicro service pins

* P0.18 - RESET
* P0.26 - BT_MODE
* P1.00 - SWO
* P1.02 - DFU
* P1.10 - BLUE_LED

## Assembly guide (nRFMicro 0.03)

![](https://i.imgur.com/7GCRMsv.jpg)

Li-Po battery uses RAW and GND pins (check for 4.2V charging voltage after assembly).

## Video

[![](http://img.youtube.com/vi/hTTLyR1nII0/0.jpg)](https://youtu.be/hTTLyR1nII0)
