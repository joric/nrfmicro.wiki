Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) section. 

This article is about the 1.4 revision (in collaboration with [Ariamelon](https://github.com/Ariamelon)). It is compatible with [[nRFMicro 1.3]] firmware, but both the charger pin and the power pin are pulled down to avoid floating. Charging red LED is back but there's no charger control as in 1.3 version so there is no risk of messing up the charger (if you want this, I encourage you to order [1.3](https://github.com/joric/nrfmicro/wiki/nRFMicro-1.3)). Also USB/SWD pinout.

## PCBs

* https://pcbs.io/share/zk3qx (4 pcs, 1.6 mm, black mask PCBs, free international shipping from Miami, $3.77 total)
* https://oshpark.com/shared_projects/nhKgl5ud ($4.70 for 3 pcs with shipping, they also make 0.8 mm PCBs)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_4.html (PCBWay, $5 + $5 shipping for 10 pcs)

## Bill of materials

This revision essentially uses [[nRFMicro 1.3]] components plus a red LED for the charger and an optional crystal.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C356849|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J1   |C168688|1|SMD|1.6mm|16-pin Mid-mount USB-C|[$1.17 / 10](https://www.aliexpress.com/item/32998900371.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R4,R8|C22548 |2|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R5   |C98220 |1|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R6   |C23252 |1|0603|820K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R7,R9|C177282|2|0603|2M   | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item/32849879904.html)
D2   |C84266 |1|0603|Blue LED  | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item/32798686869.html)
D3   |C84263 |1|0603|Red LED  | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item/32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  |AO3407| P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/32491247912.html)
U2   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item/32884059737.html)
U3   |C32574 |1|SOT-23-5|TP4054|Li-Po Charger |[$0.60 / 20](https://www.aliexpress.com/item/32714940184.html)
X1   |C93230|1|1610|32.768 kHz|Crystal (opt.)|[$3.37 / 10](https://www.aliexpress.com/item/33012635917.html)

* Note the 0.8 mm PCB option (requires 0.8 mm USB-C) makes the board 0.25 mm thinner but more fragile.
* You may improve the board replacing 1N5819 with BAT60B and AP2112 with XC6220. See [[Components]] article.

## Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pads are through-hole, so you can solder from the other side. Read the [[Soldering]] article about assembly, testing and unshielding the module.

![](https://i.imgur.com/ZDrD2An.png)

## PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Back.png)

## Assembled board

PCB below is 0.8 mm (needs [0.8 mm USB-C connector](https://www.aliexpress.com/item/32998900371.html)) so antenna sits flush with USB-C (1.6 mm PCB version is 0.25 mm taller).

![](https://i.imgur.com/Aq4ipJs.jpg)


