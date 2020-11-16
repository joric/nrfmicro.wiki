This article is about the 1.4 revision (in collaboration with [Ariamelon](https://github.com/Ariamelon)). Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases/tag/1.4) section.

PCBs are also available here:

* https://pcbs.io/share/zk3qx ($3.77 for 4 pcs, including shipping from Miami, US, 1.6 mm PCBs, black mask)
* https://oshpark.com/shared_projects/MsFuBBFT ($4.70 for 3 pcs with shipping, they also make 0.8 mm PCBs)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_4.html (PCBWay, $5 + $5 shipping for 10 pcs)

### Bill of materials

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C356849|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J1   |C168688|1|SMD|1.6mm|16-pin Mid-mount USB-C|[$1.17 / 10](https://www.aliexpress.com/item/32998900371.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R4,R8|C22548 |1|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R5   |C98220 |1|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R6   |C23252 |1|0603|820K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R7,R9|C177282|1|0603|2M   | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item/32849879904.html)
D2   |C84266 |1|0603|Blue LED  | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item/32798686869.html)
D3   |C84263 |1|0603|Red LED  | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item/32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/32491247912.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item/32884059737.html)
U4   |C32574 |1|SOT-23-5|TP-4054|Li-Po Charger |[$0.78 / 10](https://www.aliexpress.com/item/32903061307.html)
X1   |C93230|1|1610|32.768 kHz|Crystal|[$3.37 / 10](https://www.aliexpress.com/item/33012635917.html)

If you want 0.8 mm PCBs you need 0.8 mm USB-C (0.8 mm PCB makes the board 0.25 mm thinner but it's very fragile).

You can also order a few substitute parts that fix a couple of minor issues (not important):

* https://www.aliexpress.com/item/4000271612572.html XC6220B331MR-G, AP2112K substitute (8uA vs 55uA leak).
* https://www.aliexpress.com/item/1005001498312983.html BAT60B diode, 1N5819 substitute (3A vs 350mA for RGB).

I'm not putting them in the BOM to make clear that you can reuse all the parts from 1.3.

### Hardware changes

* USB connector shifted up to allow for another row of 0603 devices.
* Prog pin pulled down to ground again.
* Red charging LED and resistor added again.
* 2M pulldown resistor to ground for VCC transistor added.
* Full SWD and USB breakouts added.
* XTAL footprint for 32768 Hz crystal (1610 package) added.

### Firmware changes

Works fine with unmodified 1.3 firmware (note PROG_PIN is unused and POWER_PIN is pulled down by default).

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pads are through-hole, so you can solder from the other side. See the [[Soldering]] article.

![](https://i.imgur.com/pvCt5GS.jpg)

### PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Back.png)

### Assembled board

PCB below is 0.8 mm (needs [0.8 mm USB-C connector](https://www.aliexpress.com/item/32998900371.html)) so antenna sits flush with USB-C (1.6 mm PCB version is 0.25 mm taller).

![](https://i.imgur.com/Aq4ipJs.jpg)

### Issues

* Overlapping courtyards issue left from [[nRFMicro 1.3]] (fixable with 0402, see [BlueMicro](https://github.com/jpconstantineau/NRF52-Board) for JLCPCB SMT-compatible board).
