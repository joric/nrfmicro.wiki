## nRFMicro Features

* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Same size as Pro Micro (18x33mm), has both MicroUSB and Type-C, Li-Po charger and BT 5.0
* Runs full-featured QMK software ([nrf52 fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)), uses USB Mass Storage for firmware updates
* Supports wired split keyboards via USB-C, MicroUSB and I2C/Serial TRRS extension cables
* Supports fully wireless split keyboards over Bluetooth, does not need dedicated receivers

## Bill of materials

You can use either Aliexpress or [LCSC](https://lcsc.com/) (the latter ships [JLCPCB](https://jlcpcb.com/) boards in the same box). Mind that LCSC doesn't usually have [E73-2G4M08S1C](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C) modules and [MSK-12C02](https://www.aliexpress.com/wholesale?catId=0&SearchText=MSK%2012C02) switches in stock.

The board schematic is available in the [Releases](https://github.com/joric/nrfmicro/releases) section.

### LCSC

There's an [LCSC.com compatible](https://lcsc.com/bom.html) BOM file in the [Releases](https://github.com/joric/nrfmicro/releases) section.

### Aliexpress

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Most components cost about $1, and for **extra $1.47** they ship **all in a single package** with a trackable **Aliexpress Standard Shipping**.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$5-$7 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C165948|1|SMD|MC-372| USB-C 16-pin     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R2,R3|C14675 |2|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R8   |C98220 |1|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R1   |C99782 |1|0603|4.7K | SMD Resistor       |[$0.61 / 100 ](https://www.aliexpress.com/item//32847135098.html)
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

* The 4.7K resistor (Li-Po current) can be replaced with 5.1K if you want to save money
* Blue LED comes with Red LED (5 colors 20 pcs each, you also get other colors)
* The 32.768 kHz external crystal is optional (QMK firmware does not use it)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### SWD Programmer

You will need an SWD programmer to flash new bootloader (see [[Software]]). The best option is to get a Bluepill board (you will also need UART adapter [to program it](https://github.com/joric/bluetosis/wiki/Uploading#blackmagic-preferred), if you don't have one).

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/item//32583160323.html) ($1.77)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98)

### PCB manufacturers

PCBS.io gerbers are now [published on PCBS.io](https://pcbs.io/share/rEVPb), so you don't even need to download anything. Takes about 9 days for the fabrication (black mask), ships with international USPS tracking number and costs $3.77 total, might be the best PCB manufacturer yet (for the small boards).

* https://pcbs.io/share/rEVPb - $3.77 for 4x with shipping (no edge cuts, no slots, but works)
* https://oshpark.com - $4.70 for 3x with shipping (shipping is longer, takes a month)

#### PCBS.io plot options (ONLY if you need to modify and reexport the board!)

Manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer), and use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

### Shipping log

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[SMDs from Vanxy](https://vanxy888.aliexpress.com/store/1911309) | 10 | $11.38 | 2019-04-23 | 2019-04-27 | 2019-05-06 | 13
[PCBS.io PCBs 0.03](https://pcbs.io/share/rEVPb) | 4 | $3.77 | 2019-04-23 | 2019-05-02 | 2019-05-14 | 21
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-04-23 | 2019-05-05 | 2019-05-17 | 24

## Assembly guide (nRFMicro 0.03)

![](https://i.imgur.com/rv2ljz0.jpg)

Li-Po battery uses RAW and GND pins (check for 4.2V charging voltage after assembly).

Avoid reverse polarity! If controller appears dead, replace 1N5819 or MCP73831, they fry first.

## Testing

Testing firmware for nRFMicro 0.03 (upload this file with USB bootloader):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

Connect any LED+ to VCC pin and test all the pins consequently via 1K resistor. LED should blink on all GPIO pins. If it doesn't blink, it's mostly bad soldering on the underside pins (maybe you forgot to pre-tin them), add more solder to the pads on the other side and heat them well to fill the gaps.

Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger).

## Video

[![](http://img.youtube.com/vi/hTTLyR1nII0/0.jpg)](https://youtu.be/hTTLyR1nII0)

## Disclaimer

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. The rest is taken from the [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering E73-2G4M08S1C and MDBT50Q modules have different sets of pins.

## PnP assembly

[Elecrow](https://elecrow.com) provides pick and place PCB assembly services for mass production. I haven't tried it yet, but it could be fun. See the example here (fully prepped Elecrow pcba spec in the repo):
* https://github.com/ai03-2725/Unified-Daughterboard

