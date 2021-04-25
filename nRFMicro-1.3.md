Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) section.

1.3 revision is pretty good. Short and clean traces, 0.2 mm spacing everywhere, very few components, very cheap. No more problematic high voltage mode as in [[nRFMicro 1.2]]. Power pin (P1.09) and charger pin (P0.05) float and must be properly initialized (e.g. set to zero). Charger control can switch to zero, high (100+ mA) or low (40 mA) current (for coin cells).

### PCBs

* https://jlcpcb.com (30 boards for about $5 + $7 for shipping). Gerbers: [nrfmicro-1.3-gerbers.zip](https://github.com/joric/nrfmicro/releases/download/1.3/nrfmicro-1.3-gerbers.zip).
* https://www.pcbway.com/project/shareproject/nRFMicro_1_3.html ($5 + $5 coupon for 10 pcs)
* https://pcbs.io/share/rb5Oj ($3.77 for 4 pcs including shipping from Miami, pretty slow lately)

### Bill of materials

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C356849|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1C)
J2   |C168688|1|SMD|1.6mm|16-pin Mid-mount USB-C|[$1.17 / 10](https://www.aliexpress.com/item/32998900371.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R4   |C22548 |1|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R5   |C98220 |1|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R6   |C23252 |1|0603|820K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
R7   |C177282|1|0603|2M  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item/32847135098.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item/32849879904.html)
D2   |C84266 |1|0603|Blue LED| SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item/32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/32491247912.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item/32884059737.html)
U4   |C32574 |1|SOT-23-5|TP-4054|Li-Po Charger |[$0.78 / 10](https://www.aliexpress.com/item/32903061307.html)

* 100K in the power selector may be replaced with 820K or 2M, also see [[Components]] article for other substitutes.
* 10K prog resistor (100 mA charging current) may be replaced to 2K for 500 mA current (~67 mA in low current mode).

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pads are through-hole, so you can solder from the other side. See the [[Soldering]] article.

![nRFMicro 1.3 soldering](https://i.imgur.com/wL6Qmot.png)

### PCBs

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/1.3/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/1.3/hardware/plot/nrfmicro-Back.png)


### Assembled board

![nRFMicro 1.3 view](https://i.imgur.com/98XdcMw.jpg)

## Control pins

Note that with 1.3 you absolutely HAVE to init POWER_PIN (EXT_VCC pin) explicitly because there's no pull-down and it just floats if uninitialized. Same with the PROG_PIN that controls the charger. Init and set both pins properly. See [[Software]] section for details.

## Misc

### Batteries

See [[Batteries]] article about the batteries, charger modes and the battery life.

## Issues

This section is about the 1.3 revision. See [[Status]] article for the recent updates.

### Power mosfet issue

Note power mosfet gate is floating if POWER_PIN is unintialized, so you can get random voltage (e.g 1.7V) on EXT_VCC, that rapidly discharges to zero. You need explicitly set POWER_PIN to 0 or 1 to enable or disable EXT_VCC.

### Diode overheating issue

See [[RGB]] article.

### Charger control issue

Make sure PROG_PIN is set to LOW by default. Never set PROG_PIN to HIGH, that might probably damage the charger.  Possible states are: output with LOW (10K resistor to GND, enables the charger), input with NOPULL (high-z, disables the charger), input with PULLDOWN (adds internal 13K resistor to the onboard 10K resistor, sets current to about 45 mA).

### False triggering issue

If you hold a key with tweezers and touch diode pads with bare fingers it presses random keys. Some neighbor keys are pressed simultaneously (e.g. RGB_MOD presses DELBNDS key). I have no idea why it happens. Maybe it's the lack of capacitors on the 1.3 comes into play. All soldered 1.3 modules are affected (PCBWay batch). Figures that 1.4 and generally all the boards are affected too so it's a common issue.

* **ONLY bare thingers and tweezers are affected (discovered 2020-08-11)**
* Note the very same keyboard works perfectly fine with regular Pro Micro (Jorne 2.1)
* It is a little bit less severe on battery power than on USB power (why?)
* All firmware is affected (not a QMK issue, Bluemicro too).

Video: https://youtu.be/X0pHlg528f8

[![](http://img.youtube.com/vi/X0pHlg528f8/hqdefault.jpg)](https://youtu.be/X0pHlg528f8)

What I tried to fix this issue (related image https://i.imgur.com/gGsFvIG.jpg):

* Soldered 10uF before AP2112K (filters LDO input, LDO output is already filtered with built in 4.7uF)
* Soldered 10uF between RAW and GND (filters the battery)
* Soldered 2M pull-down resistor for power output mosfet (pulls down floating gate)
* Desoldered TP4054 entirely

That didn't help. I got absolutely no results whatsoever. Not yet tried (in no particular order):

* Add even more caps? 3 caps perhaps, as in 1.1, including VCC cap?
* Checking all the pins for shorts/floating/feedback (maybe same issue as with the floating power mosfet)
* Soldering back the shielding, maybe removing the shield somehow affects continuity of the ground plane
* Desoldering RGB LEDs or trying a new keyboard without RGB (doesn't seem related)
* Replacing all the keyboard matrix diodes from 1N5819 I use to 1n4148 or something (works fine with Pro Micro though)

**Upd. reportedly changing diode direction to col2row fixes the issue. You may change it if you swap col and row pins.**

### Capacitors issue

There are no capacitors on the 1.3 board. E73 modules already has a few large 4.7uF inside the module, one is on the VDD pin. So all the regulated stuff on the output is covered with a large 4.7 uF cap.

As for USB input for TP4054 (MCP73831) the reason for the input capacitor is to ensure that the chip is stable and doesn't oscillate. Those issues are commmon with bad switched mode PSUs but USB should be perfectly stable. Also the battery works as a capacitor, doesn't really need one.

### Overlapping courtyards issue

1.3 footprints are kind of messed up for the JLCPCB SMT assembly I guess. Too much overlapping courtyards. Couldn't do it without overlapping. It's probably fixable with 0402 resistors, they have some 0402 parts in the basic catalog. 

![](https://i.imgur.com/zwncX5b.png)

### LDO leak issue

This is the common problem for all revisions. See [[Batteries]] article.

### Video

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)
