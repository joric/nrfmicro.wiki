This article is about the upcoming 1.4 revision by [Ariamelon](https://github.com/Ariamelon). This revision is untested.

* https://github.com/joric/nrfmicro/tree/devel-1.4

Direct link to gerbers:

* https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/nRFMicro1.4-Gerbers/nRFMicro1.4-Gerbers.rar

### Changes

There are a few changes from 1.3:

* USB-C shifted about 1mm forward
* Added USB and SWD headers
* Added pull-down resistor to output MOSFET so the gate is not floating
* Charger PROG hardwired to GND via 10K, so the PROG pin is not floating
* Added charging indicator LED
* Added XTAL footprint for 32768 Hz crystal (1610 package).

All the components are the same as in 1.3 but you can also solder external crystal.

* TP4054 can be replaced with XC6220B331MR-G (less leakage)
* 1N5819 (350 mA) may be replaced with 3A BAT60A: https://www.aliexpress.com/item/1005001498312983.html
* Added crystal in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm): https://www.aliexpress.com/item/33012635917.html there is a dedicated footprint now (Y1). They're pretty small and can be soldered directly to the module in the older revisions.

### Schematic

![](https://i.imgur.com/ehomDg1.jpg)

### PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/devel-1.4/hardware/plot/nrfmicro-Back.png)



