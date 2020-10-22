This article is about the 1.4 revision (in collaboration with [Ariamelon](https://github.com/Ariamelon)). Schematic and gerbers in the [releases](https://github.com/joric/nrfmicro/releases/tag/1.4) section.

* PCBs are available on PCBS.io: https://pcbs.io/share/zk3qx ($3.77 for 4 pcs, including shipping from Miami, US)

### Changes

There are a few changes from 1.3:

* USB connector shifted up to allow for another row of 0603 devices.
* Prog pin pulled down to ground again.
* Red charging LED and resistor added again.
* Capacitor between 3v3 regulator and ground added.
* 2M pulldown resistor to ground for VCC transistor added.
* Full SWD and USB breakouts added.
* XTAL footprint for 32768 Hz crystal (1610 package) added.

All the components are about the same as in 1.3 but you can also solder external crystal.

* XC6220B331MR-G (less leakage) can be replaced with a regular TP4054 
* 1N5819 (350 mA) may be replaced with BAT60B (3A): https://www.aliexpress.com/item/1005001498312983.html
* Board supports 32.768K crystal (Y1): https://www.aliexpress.com/item/33012635917.html, 1610 package (1.6x1.0mm) is similar to 0603 (1.55x0.85mm). It also can be handsoldered on top of the module in older revisions.

### Schematic

* Full schematic file: [nrfmicro-1.4-schematic.pdf](https://github.com/joric/nrfmicro/releases/download/1.4/nrfmicro-1.4-schematic.pdf)

![](https://i.imgur.com/ehomDg1.jpg)


### PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Back.png)

### Photos

PCB below is 0.8 mm (needs [0.8 mm USB-C connector](https://www.aliexpress.com/item/32998900371.html)) so antenna sits flush with USB-C, but it's a bit less durable than 1.6mm.

![](https://i.imgur.com/Aq4ipJs.jpg)


