Current release is 1.3. Older revisions moved to [[Archive]]. Schematic and gerbers available in the [releases](https://github.com/joric/nrfmicro/releases) section.

## nRFMicro 1.3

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

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pads are through-hole, so you can add solder from the other side.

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

### External Crystal

The 32.768 kHz external crystal (xtal) could improve battery life (just a tad, [about 0.008 mA](https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal)) and help running precompiled 3-rd party firmware. You can solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) or [here](https://i.imgur.com/pX2y39k.jpg) (just two pins - XL1/XL2, no capacitors, and no grounding needed). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). There are also [smaller crystals](https://www.aliexpress.com/item/33012635917.html) in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module.

### Testing

You will need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, copy to the USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

