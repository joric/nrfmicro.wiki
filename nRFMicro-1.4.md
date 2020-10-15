This article is about the upcoming 1.4 revision by [Ariamelon](https://github.com/Ariamelon). This revision is in testing stage.

* https://github.com/joric/nrfmicro/tree/devel-1.4

PCBS.io:

* https://pcbs.io/share/zk3qx

Gerbers:

* https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/plot/nrfmicro_gerbers_20201012_101356.zip

### Changes

There are a few changes from 1.3:

* USB-C shifted about 1mm forward
* Added USB and SWD headers
* Added pull-down resistor to output MOSFET so the gate is not floating
* Charger PROG hardwired to GND via 10K, so the PROG pin is not floating
* Added charging indicator LED
* Added XTAL footprint for 32768 Hz crystal (1610 package).

All the components are the same as in 1.3 but you can also solder external crystal.

* XC6220B331MR-G (less leakage) can be replaced with a regular TP4054 
* 1N5819 (350 mA) may be replaced with 3A BAT60B: https://www.aliexpress.com/item/1005001498312983.html
* Board supports 32.768K crystal (Y1): https://www.aliexpress.com/item/33012635917.html, 1610 package (1.6x1.0mm) is similar to 0603 (1.55x0.85mm). It also can be handsoldered on top of the module in older revisions.

### Schematic

![](https://i.imgur.com/ehomDg1.jpg)


### PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/plot/nrfmicro-Back.png)

### Pictures

PCB below is 0.8 mm (needs [0.8 mm USB-C connector](https://www.aliexpress.com/item/32998900371.html)) so antenna sits flush with USB-C, but it's a bit less durable than 1.6mm.

![](https://i.imgur.com/Aq4ipJs.jpg)


