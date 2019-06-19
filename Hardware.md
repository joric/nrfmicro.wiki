## Bill of materials

All components are for the latest version (currently 0.03), unless stated otherwise.

### Download

There's an [LCSC.com](https://lcsc.com/bom.html) compatible BOM in the [releases section](https://github.com/joric/nrfmicro/releases). Mind that if you're ordering at LCSC, you might have to order [E73-2G4M08S1C](https://www.aliexpress.com/item//32906661666.html) modules and [MSK-12C02](https://www.aliexpress.com/item//32856542440.html) switches separately.

* Direct link to LCSC-compatible BOM: [nrfmicro_0_03_BOM.xlsx](https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro_0_03_BOM.xlsx)

I really recommend ordering everything at [Aliexpress](https://vanxy888.aliexpress.com/store/1911309) though (see below), it seems much cheaper.

### SWD Programmer

You will need an SWD programmer to flash new bootloader (see [[Software]]). The best option is to get a Bluepill board (you will also need UART adapter [to program it](https://github.com/joric/bluetosis/wiki/Uploading#blackmagic-preferred), if you don't have one).

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/item/32583160323.html) ($1.77)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item/32650897782.html) ($0.98)

### Modules, connectors and switches

* [CDEBYTE E73-2G4M08S1C-nRF52840 module](https://www.aliexpress.com/item//32944356249.html) (18x13x3mm, [$5.59 - $7.59](https://www.aliexpress.com/item//32906661666.html), [~$6](https://www.aliexpress.com/item//32956825918.html) in bulks)
* [16-pin USB Type-C female connector, top-mount, model MC-372](https://www.aliexpress.com/item//32840308311.html) ($0.19 a piece)
* [Micro USB Type-B female connector, 5-pin, 4 Legs](https://www.aliexpress.com/item/32868434389.html) (optional, $0.4 for 10 pcs)
* [MSK-12C02 SMD micro-switches](https://www.aliexpress.com/item/50Pcs-Mini-7-Pin-On-Off-1P2T-SPDT-MSK-12C02-SMD-Toggle-Slide-Switch-For-MP3/32856542440.html) ($1.39 for 50 pcs)

### Small SMD components

I recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store. Most components sell for about $1, and theres a possibility to ship them all at once with AliExpress Standard Shipping for extra $1.47 (takes about 1-2 weeks).

* [Various SMD resistors (0603 package)](https://www.aliexpress.com/item/100pcs-0603-SMD-1-8W-chip-resistor-resistors-0-ohm-10M-0R-1K-4-7K-4K7/32847135098.html) need 1K, 5.1K, 10K, 100K (4.7K is replaceable with 5.1K)
* [MCP73831 Li-Po charge controller (SOT-23 package)](https://www.aliexpress.com/item/10PCS-MCP73831T-2ACI-OT-SOT23-5-MCP73831T-2ACI-SOT-MCP73831T-MCP73831-SMD-free-shipping/32714249253.html)
* [AO3407 P-Mosfet (SOT-23 package)](https://www.aliexpress.com/item/50pcs-free-shipping-AO3407-3407-SOT23-3-MOSFET-MOSFT-P-Ch-30V-3-6A-64mOhm-new/32491247912.html)
* [1N5819 Schottky diode (SOD-123 package)](https://www.aliexpress.com/item/100pcs-SMD-diode-0805-SOD-123-1N5819-1N4007-1N4148-SOD123-SOD-323-1206-1N4148WS-1N5819WS-B5819WS/32849879904.html) (buy smaller SOD-323 to cover future releases)
* [AP2112K 3.3V voltage regulator (SOT-23 package)](https://www.aliexpress.com/item/10PCS-AP2112K-3-3-SOT23-5-AP2112K-3-3TRG1-3-3V-0-6A-SOT25-2112-AP2112/32884059737.html)
* [10uF ceramic capacitors (0603 package)](https://www.aliexpress.com/item/100pcs-10uF-X5R-Error-20-6-3V-0603-SMD-Thick-Film-Chip-Multilayer-Ceramic-Capacitor/32810080463.html)
* [Various SMD LEDs (0603 package)](https://www.aliexpress.com/item/0603-SMD-LED-Kits-Red-Yellow-Blue-Green-White-5-colors-each-20pcs-electronic-diy-kit/32798686869.html)

See schematic pdf in the [releases section](https://github.com/joric/nrfmicro/releases) for reference. The 32.768 kHz external crystal is optional (QMK firmware does not use it). $10 worth of components would be enough to build 10 boards.

### Table

Name | LCSC PN | Q. | Package | Value | Description | Aliexpress
---|---|---|---|---|---|---
U1      | C331405 | 1 | SMD | 2G4M08S1C | E73-2G4M08S1C |[$5.59](https://www.aliexpress.com/item//32906661666.html), [$7.30](https://www.aliexpress.com/item//32944356249.html)
J2      | C136423 | 1 | SMD | USB-C | USB-C 16 pin      |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R2,R3   | C14675  | 2 | 603 | 100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R8      | C98220  | 1 | 603 | 10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5   | C105580 | 2 | 603 | 5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R1      | C99782  | 1 | 603 | 4.7K | SMD Resistor       |[$0.61 / 100 ](https://www.aliexpress.com/item//32847135098.html)
R6,R7   | C22548  | 2 | 603 | 1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3      | C84263  | 1 | 603 | Red LED | Red LED         |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2      | C84266  | 1 | 603 | Blue LED | Red LED        |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
C1-C3   | C1691   | 3 | 603 | 10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1      | C351408 | 1 | SOT-23-3 | AO3407 | P-MOSFET    |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1      | C82544  | 1 | SOD-123 |1N5819| Schottky Diode |[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3      | C51118  | 1 | SOT-25|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4      | C14879  | 1 | SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1      | C13712  | 1 | 2x6mm | 32.768KHz | Crystal     |[$0.34 / 10](https://www.aliexpress.com/item//33009232571.html)
J1      | C40943  | 1 | 5P | B |MicroUSB 4 legs         |[$0.46 / 10](https://www.aliexpress.com/item/32868434389.html)
SW1     | C16168  | 1 | SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)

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
