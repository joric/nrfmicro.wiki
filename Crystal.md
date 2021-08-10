There could be two crystals. The 32M crystal is mandatory (it runs MCU), the 32K external crystal is optional.

The 32K (32.768 kHz) external crystal (XTAL) can help running precompiled 3-rd party firmware and improve battery life (not much, the difference is just about 0.008 mA, so it's practically useless in that sense). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it).

An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:

* The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA.
* The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average
* The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal.

In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal.


## 1610 Package

You can use small crystals in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They can be soldered directly to the top of the Bluetooth module (polarity doesn't matter). Later revisions have dedicated footprint.

* https://www.aliexpress.com/item/33012635917.html (32.768 Khz crystal in 1610 package)

![](https://i.imgur.com/v0GoK7S.jpg)

## 3215 package

It's possible to replace 1610 package with 3215 package on nRFMicro 1.4. It barely fits but it works.

![image](https://user-images.githubusercontent.com/852547/128633097-edb88261-ef26-4398-8a16-1a0545501daf.png)

Got this crystal on JLCPCB, see [[PCBA]] article, part number https://jlcpcb.com/parts/componentSearch?searchTxt=C32346

![image](https://user-images.githubusercontent.com/852547/128638801-2910426c-f97d-453d-b49f-a204780e0419.png)

## Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no polarity, no capacitors, and no grounding needed). 

* https://www.aliexpress.com/item/32833684573.html (32.768 Khz crystal in cylindrical 2*6 mm package)

![](https://i.imgur.com/YwX41jq.jpg)


## References

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal
* https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061

