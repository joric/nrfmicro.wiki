This article is about the 1.4 revision (in collaboration with [Ariamelon](https://github.com/Ariamelon)). Schematic and gerbers are in the [releases](https://github.com/joric/nrfmicro/releases/tag/1.4) section.

PCBs are also available here:

* https://pcbs.io/share/zk3qx ($3.77 for 4 pcs, including shipping from Miami, US, 1.6 mm PCBs, black mask)
* https://oshpark.com/shared_projects/MsFuBBFT ($4.70 for 3 pcs with shipping, they also make 0.8 mm PCBs)
* https://www.pcbway.com/project/shareproject/nRFMicro_1_4.html (PCBWay, $5 + $5 shipping for 10 pcs)

### Bill of materials

This revision uses BOM from [[nRFMicro 1.3]]. You will also need a red LED, 1K and 2M resistors, and (optionally) a crystal:

* https://www.aliexpress.com/item/33012635917.html 32.768K crystal in 1610 package (see [[Crystal]] article).

If you got 0.8 mm PCBs you need compatible USB-C (0.8 mm PCB makes the board 0.25 mm thinner but it's very fragile):

* https://www.aliexpress.com/item/32998900371.html (you can buy both 0.8 mm and 1.6 mm compatible USB-C there)

You can also order a few substitute parts that fix a couple of minor issues (not important):

* https://www.aliexpress.com/item/4000271612572.html XC6220B331MR-G, AP2112K substitute (8uA vs 55uA leak).
* https://www.aliexpress.com/item/1005001498312983.html BAT60B diode, 1N5819 substitute (3A vs 350mA for RGB).


### Hardware changes

* USB connector shifted up to allow for another row of 0603 devices.
* Prog pin pulled down to ground again.
* Red charging LED and resistor added again.
* 2M pulldown resistor to ground for VCC transistor added.
* Full SWD and USB breakouts added.
* XTAL footprint for 32768 Hz crystal (1610 package) added.

### Firmware changes

Works fine with unmodified 1.3 firmware (note PROG_PIN is unused and POWER_PIN is pulled down by default).

### Soldering

![](https://i.imgur.com/pvCt5GS.jpg)

### PCB

front|back
---|---
![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Front.png) | ![](https://github.com/joric/nrfmicro/raw/1.4/hardware/plot/nrfmicro-Back.png)

### Assembled board

PCB below is 0.8 mm (needs [0.8 mm USB-C connector](https://www.aliexpress.com/item/32998900371.html)) so antenna sits flush with USB-C (1.6 mm PCB version is 0.25 mm taller).

![](https://i.imgur.com/Aq4ipJs.jpg)

### Issues

* Overlapping courtyards issue left from [[nRFMicro 1.3]] (fixable with 0402, see [BlueMicro](https://github.com/jpconstantineau/NRF52-Board) for JLCPCB SMT-compatible board).
