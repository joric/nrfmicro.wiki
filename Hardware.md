Current release is 1.3. Older revisions moved to [[Archive]]. Schematic and gerbers are available in the [releases](https://github.com/joric/nrfmicro/releases) section.

## nRFMicro 1.3 hardware

### PCBs

* https://pcbs.io/share/rb5Oj ($3.77 for 4 pcs including shipping, ships from Miami, FL)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_3.html (PCBWay)

### Bill of materials

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C168688|1|SMD|USB-C| USB-C 16-pin 1.6mm |[$1.17 / 10](https://www.aliexpress.com/item/32998900371.html)
R1   |C14675 |1|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2,R3|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4   |C22548 |1|0603|1K   | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R5   |C98220 |1|0603|10K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R6   |C23252 |1|0603|820K  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R7   |C177282|1|0603|2M  | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D1   |C489147|1|SOD-323   |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
Q1,Q2|C351408|2|SOT-23-3  | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C32574 |1|SOT-23-5|TP-4054|Li-Po Charger |[$0.78 / 10](https://www.aliexpress.com/item/32903061307.html)

### Soldering

This board does not need a hot air station, and can be done entirely with a soldering iron. Inner module pins are through-hole, so you can add solder from the other side.

![nRFMicro 1.3 soldering](https://i.imgur.com/Pvq5TO2.jpg)

### Unshielding the module

**Unshielding only makes sense for 1.2+ revisions, because topmount USB-C on 1.1 is about 0.3mm taller than the module.**

1.2+ revisions are supposed to be unshielded. Shelding is soldered in 4 places and pretty hard to remove. You can try sticking tweezers into a corner and slightly pry the case open on one side so you could use tweezers as a tension wrench, then heat all the solder joints one by one and remove the shielding.

Without the shielding the MCU is about flush with the midmount USB connector (3.2 mm). Ceramic antenna is a little bit higher (3.5 mm). Shielding adds up to 4.5 mm total, that's quite a lot.

![](https://i.imgur.com/RJkMWJZ.jpg)

### Free pins

There are 7 free pins on the underside. You can also solder to some pins on the top of the module (at least XL1/XL2 are free). So 9 free pins overall, maybe more if you reuse some pins. See [[Pinout]] (there's no lack of free pins on that board).

![](https://i.imgur.com/3Yoh5ml.jpg)

### Traces

front | back
---|---
![](https://github.com/joric/nrfmicro/raw/master/hardware/plot/nrfmicro-Front.png)|![](https://github.com/joric/nrfmicro/raw/master/hardware/plot/nrfmicro-Back.png)


### Assembled board

![nRFMicro 1.3 view](https://i.imgur.com/98XdcMw.jpg)

### Video

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)

## Misc

### Batteries

See [[Batteries]] article about the batteries and the battery life.

### Testing

You will need to flash the bootloader first, see [[Software]] article. Testing firmware for nRFMicro (copy to USB drive):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently with LED- via 1K resistor. LED should blink on all GPIO pins. If it doesn't blink, it's mostly bad soldering on the underside pins (maybe you forgot to pre-tin them), add more solder to the pads on the other side and heat them well to fill the gaps.
