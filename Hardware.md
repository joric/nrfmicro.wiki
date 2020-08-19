The latest release is 1.3. Version 1.1 is obsolete and moved to [[Archive]].

* https://pcbs.io/share/rb5Oj ($3.77 for 4 pcs including shipping, ships from Miami, FL)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_3.html (PCBWay)

Components are pretty similar to [1.2](https://github.com/joric/nrfmicro/releases/tag/1.2) except there's no inductor anymore, it was replaced with a voltage regulator. Schottky diode is in sod-323 package. Resistors are 0603. TP4054 can be replaced with MCP73831.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C168688|1|SMD|Midmount-C| USB-C 16-pin 1.6mm     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4   |C22548 |2|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R5   |C98220 |3|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6   |C23252 |3|0603|820K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R7   |C177282|3|0603|2M  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C32574 |1|SOT-23-5|TP-4054|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item/32903061307.html)

## Soldering

(All resistors and LEDs are in 0603 packages, diode is SOD-323, IC's are SOT-23)

![](https://i.imgur.com/Pvq5TO2.jpg)
