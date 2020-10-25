The 32.768 kHz external crystal (XTAL) could improve battery life (just a tad, [about 0.008 mA](https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal), so it's practically useless). It also can help running precompiled 3-rd party firmware. You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it).

## 1610 Package

Revision 1.4 uses small crystal in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They also can be soldered directly to the module in older revisions.

* https://www.aliexpress.com/item/33012635917.html, 1610 package (1.6x1.0mm) is similar to 0603 (1.55x0.85mm).

## Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no capacitors, and no grounding needed). 

* https://www.aliexpress.com/item/32833684573.html (Cylindrical 2*6 mm 32.768 Khz crystal)

![](https://i.imgur.com/pX2y39k.jpg)

See [Zigbee coordinator production configuration missing or invalid](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061).

![](https://i.imgur.com/YwX41jq.jpg)




