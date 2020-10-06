Older revisions including well tested and reversible 1.1 moved to [[Archive]].
Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases) section.

### PCBs

* https://pcbs.io/share/rb5Oj ($3.77 for 4 pcs including international shipping from Miami, recommended)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_3.html ($5 + $5 coupon for 10 pcs)
* https://jlcpcb.com (you can order 30 boards here for about $5 but shipping costs another $7)

### Bill of materials

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C356849|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C168688|1|SMD|1.6mm|16-pin Mid-mount USB-C|[$1.17 / 10](https://www.aliexpress.com/item/32998900371.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4   |C22548 |1|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R5   |C98220 |1|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6   |C23252 |1|0603|820K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R7   |C177282|1|0603|2M  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
D2   |C84266 |1|0603|Blue LED| SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C32574 |1|SOT-23-5|TP-4054|Li-Po Charger |[$0.78 / 10](https://www.aliexpress.com/item/32903061307.html)

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pads are through-hole, so you can solder from the other side.

![nRFMicro 1.3 soldering](https://i.imgur.com/Pvq5TO2.jpg)

### Traces

front | back
---|---
![](https://github.com/joric/nrfmicro/raw/master/hardware/plot/nrfmicro-Front.png)|![](https://github.com/joric/nrfmicro/raw/master/hardware/plot/nrfmicro-Back.png)

### Assembled board

![nRFMicro 1.3 view](https://i.imgur.com/98XdcMw.jpg)

### Unshielding the module

Without the shielding the board is about 3.45 mm, almost flush with the midmount USB connector, thinner than the standard 3.75 mm Pro Micro. Shielding adds another 1.15 mm up to 4.6 mm, that's quite a lot (double-sided nRFMicro 1.1 with the top mount USB-C connector is even taller, about 6.35 mm total). 

Shelding is soldered in four points and it's pretty tricky to remove. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench while heating all the solder joints one by one and removing the shielding.

![](https://i.imgur.com/RJkMWJZ.jpg)

### Free pins

There are 7 free pins on the underside. You can also solder to some pins on the top of the module (at least XL1/XL2 are free). So 9 free pins overall, maybe more if you reuse some pins. See [[Pinout]] (there's no lack of free pins on that board).

![](https://i.imgur.com/3Yoh5ml.jpg)

## Control pins

Note that with 1.3 you absolutely HAVE to init POWER_PIN (EXT_VCC pin) explicitly because there's no pull-down and it just floats if uninitialized. Same with the PROG_PIN that controls the charger. Init and set both pins properly. See [[Software]] section for details.

## Misc

### Batteries

See [[Batteries]] article about the batteries, charger modes and the battery life.

### Testing

You will need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, copy to the USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

## Issues

This section is about the 1.3 revision. See [[Status]] article for the recent updates. I like how 1.3 turned out. 

* Really clean and short traces, 0.2 tolerance everywhere
* Large cheap components
* Software controllable charger
* No more high voltage mode (caused a lot of problems)
* Regulated 3.3V output for the VCC pin

### Power mosfet issue

Note power mosfet gate is floating if POWER_PIN is unintialized, so you can get random voltage (e.g 1.7V) on EXT_VCC, that rapidly discharges to zero. You need explicitly set POWER_PIN to 0 or 1 to enable or disable EXT_VCC.

### Diode overheating issue

Schottky diode 1N5819 SOD-323 is rated 350 mA, full LED matrix that can draw up to 900 mA so overheating has been reported. Most SOD-323 seem to have 350 mA continiuous forward current. Maybe try 0.5 mA B0540WS-7 or 3A BAT60A or Also SOD-323F is better for SMD soldering (flatter).

* https://www.aliexpress.com/item/1005001498312983.html BAT60A (SOD-323), rated current is 3A

### Charger control issue

Make sure PROG_PIN is set to LOW by default. Never set PROG_PIN to HIGH, that might probably damage the charger.  Possible states are: output with LOW (10K resistor to GND, enables the charger), input with NOPULL (high-z, disables the charger), input with PULLDOWN (adds internal 13K resistor to the onboard 10K resistor, sets current to about 45 mA).

### Matrix capacitance issue

If you hold a key with tweezers and touch diode pads with bare fingers it presses random keys. Some neighbor keys are pressed simultaneously (e.g. RGB_MOD presses DELBNDS key). I have no idea why it happens. Maybe it's the lack of capacitors on the 1.3 comes into play. All soldered 1.3 modules are affected (PCBWay batch).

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
* Replacing schottky diodes (1N5819) with 1n4148 (but it works fine with Pro Micro on the very same board)

### Lack of capacitors issue

There are no capacitors on the 1.3 board. E73 modules already has a few large 4.7uF inside the module, one is on the VDD pin. So all the regulated stuff on the output is covered with a large 4.7 uF cap.

As for USB input for TP4054 (MCP73831) the reason for the input capacitor is to ensure that the chip is stable and doesn't oscillate. Those issues are commmon with bad switched mode PSUs but USB should be perfectly stable. Also the battery works as a capacitor, doesn't really need one.

### Overlapping courtyards issue

1.3 footprints are kind of messed up for the JLCPCB SMT assembly I guess. Too much overlapping courtyards. Couldn't do it without overlapping. It's probably fixable with 0402 resistors, they have some 0402 parts in the basic catalog. They don't seem to have ANY SOT-23-5 P-MOSFETS in the basic catalog  though (https://jlcpcb.com/parts).

![](https://i.imgur.com/zwncX5b.png)

### LDO leak issue

AP2112K 3.3V LDO leaks around 55uA in work load (0.055mA, 100 mAh in 2.5 months):

![](https://i.imgur.com/s5Yrfge.jpg)

Note the internal 3M pulldown that is responsible for about 1.5 uA of the overall 55uA leak:

![](https://i.imgur.com/al3XEEg.png)

If you're strapped on space/money you can use the xc6220, which pulls around 8uA when output is less than 10mA. Much better than the ~55uA of the ap2112k. xc6220 can also output more amperage.

If you have the space and money, there's a big line of TI Buck and Buck/Boost switching regulators that have very low quiescient power 4-30uA, which means you keep low power use when sleeping, but when running, you get efficiency in the 90%s, which is quite good compared to the ap2112k/xc6220. Check TIs website or look for TPS62/TPS63 lines of products.

XC6220 seems promising. Haven't tried it yet. It's SOT-23-5 with the same pinout.


### Video

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)
