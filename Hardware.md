The latest release is 1.3. Version 1.1 is obsolete and moved to [[Archive]].

* https://pcbs.io/share/rb5Oj ($3.77 for 4 pcs including shipping, ships from Miami, FL)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_3.html (PCBWay)

Components are pretty similar to [1.2](https://github.com/joric/nrfmicro/releases/tag/1.2) except there's no inductor anymore, it was replaced with a voltage regulator. Schottky diode is in sod-323 package. Resistors are 0603. TP4054 can be replaced with MCP73831.

* No more issues with SWD, works without soldering external 3.3V power
* Software controllable charger with the PROG resistor connected to the PROG pin, set to 0 to enable.
* MCP73831 replaced with its exact substitute, TP4054 (it's a little bit cheaper)
* Regulated 3.3V output with AP2112K

* [Midmount USB-C connector for 1.6 mm PCBs](https://www.aliexpress.com/item/32998900371.html)
* [820K and 2M resistors (0603 packages)](https://www.aliexpress.com/item/32847135098.html) for the battery voltage measuring circuit
* [Schottky 1N5819 diode is now SOD-323](https://www.aliexpress.com/item/32849879904.html) (smaller)

![](https://i.imgur.com/98XdcMw.jpg)

## Soldering


(All resistors and LEDs are in 0603 packages, diode is SOD-323, IC's are SOT-23)

![](https://i.imgur.com/Pvq5TO2.jpg)
