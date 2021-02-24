This article is NOT about a particular nRFMicro version, it's about substitutes. See [releases](https://github.com/joric/nrfmicro/releases) section for BOM. Also see [[Soldering]].

## Codes

This table helps to check part codes and spot a substitute part. Make sure that both package and description match.

Name | Code | Package | Description | Comment | Aliexpress | nRFMicro
---|---|---|---|---|---|---
[1N5819](https://www.diodes.com/assets/Datasheets/ds23001.pdf) |  S4 |SOD-323 | Schottky diode | 20V, 350 mA | [$0.84 / 100](https://www.aliexpress.com/item/32849879904.html) | 1.2+
[BAT60B](https://www.infineon.com/dgdl/Infineon-BAT60BSERIES-DS-v01_01-en.pdf?fileId=db3a304314dca3890115195908c50f0b) |  SL | SOD-323 | Schottky diode | 10V, 3A | [$0.94 / 20](https://www.aliexpress.com/item/1005001498312983.html) | 1.2+
[B0540WS-7](https://www.diodes.com/assets/Datasheets/B0540WS.pdf) | SF | SOD-323 | Schottky diode | 40V, 500 mA | [$2.00 / 10](https://www.aliexpress.com/item/4000546274459.html) | 1.2+
[MBR0540WS](https://www.y-ic.com/pdf/10c5681458/MBR0540-NL.pdf) | B4 | SOD-323 | Schottky diode | 40V, 500 mA | [$0.85 / 100](https://www.aliexpress.com/item/4000917132519.html) | 1.2+
[AO3406](http://www.aosmd.com/pdfs/datasheet/AO3406.pdf) | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/33020379198.html) |  <=1.1
[2n7002e](https://www.vishay.com/docs/70860/70860.pdf) | 7ERBC | SOT-23-3 | N-MOSFET | 60V, 240 mA | [$6.32 / 50](https://www.aliexpress.com/item/32908683685.html) | <=1.1
[Si2302](https://www.vishay.com/docs/70628/70628.pdf) | A7SHB | SOT-23-3 | N-MOSFET | 20V, 2.8A | [$0.95 / 50](https://www.aliexpress.com/item/33014985354.html) | <=1.1
[Si2301](https://www.vishay.com/docs/70627/70627.pdf)| A1SHB |SOT-23-3|P-MOSFET|20V, 2.3A | [$0.75 / 50](https://www.aliexpress.com/item/33014985354.html) | All versions
[AO3407](http://www.aosmd.com/pdfs/datasheet/AO3407.pdf) | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/32491247912.html) | All versions
[TP4054](http://images.100y.com.tw/pdf_file/38-TP-TP4054x.pdf) | 54b6 | SOT-23-5 | Charger IC | up to 800 mA | [$0.78 / 10](https://www.aliexpress.com/item/32903061307.html) | All versions
[LTC4054](http://www.kontest.ru/datasheet/liner/ltc405442.pdf) | LTH7 | SOT-23-5 | Charger IC | up to 600 mA | [$0.60 / 20](https://www.aliexpress.com/item/32714940184.html) | All versions
[MCP73831](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KD25 | SOT-23-5 | Charger IC | up to 500 mA| [$1.02 / 10](https://www.aliexpress.com/item//32714249253.html) | All versions
[MCP73811](http://ww1.microchip.com/downloads/en/devicedoc/22036b.pdf) | KSB7 | SOT-23-5 | Charger IC (digital) | Switchable 85/450 mA | [$10.34 / 20](https://www.aliexpress.com/item/32977687533.html) | 1.2
[AP2112K-3.3](https://www.diodes.com/assets/Datasheets/AP2112.pdf) | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA, QC 55 uA | [$0.92 / 10](https://www.aliexpress.com/item/32884059737.html) | All versions
[LD3985](https://www.st.com/resource/en/datasheet/ld3985.pdf) | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA, QC 70 uA | [$0.82 / 10](https://www.aliexpress.com/item/4000046333275.html) | All versions
[XC6220](https://www.torexsemi.com/file/xc6220/XC6220.pdf) | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, QC 8 uA | [$4.00 / 30](https://www.aliexpress.com/item/4000271612572.html) | All versions

* Aliexpress is mostly Vanxy store because of combined shipping (beware, he often ships LTC4054 as TP4054).
* USB 2.0 ports are normally capped at 500 mA (there's no 900 mA USB 3.0 negotiation), so 500 mA charger is fine.

## Substitutes

Choose components with the largest forward current and smallest QC (leak), e.g. XC6220 is better than AP2112.

* AP2112 LDO regulator (600 mA with 55 uA leak) is replaceable with a much better XC6220 (1A with 8 uA leak).
* 1N5819 Schottky diode (350 mA) is replaceable with BAT60B (3A), still heats up pretty substantially with 10+ RGB LEDs.
* LTC4054 charger (600 mA) is replaceable with more reliable 500 mA MCP73831 (noname China vs USA Microchip).
* 100K in the power selector may be replaced with 820K or 2M, it only affects opening time (t = 3nC/5V*2M = ~1200uS)

## Looting

You can salvage a few parts from the old computer motherboards (they are mostly unrelated to nRFMicro):

* Resistors (very few useful ones, mostly 22 Ohm and/or resistor arrays).
* A few 10 uF or 15 uF ceramic capacitors under the CPU, mostly 0.1 uF elsewhere.
* Many 2n7002 N-MOSFETS marked 7Ex or 702x, a few or no P-MOSFETS marked TR7x, lots of useless transistors.
* Shottky diodes marked SL or S4 (mostly useless Schottky diode pairs in SOT-23 - KJE or 65s).
* 32.768 kHz crystal in a cylindrical package, 25 MHz chip crystal in SMD package.

## Diodes

Schottky diode in the power selector circuit (1N5819 in SOD-323 package) is rated 350 mA, full LED matrix that can draw up to 900 mA (60 LEDs at 15 mA each) so it can lead to overheating of the diode (only when powered from USB). Most SOD-323 diodes seem to have 350 mA continiuous forward current. There are rare power diodes such as 0.5 mA B0540WS-7 or 3A BAT60B. Note that SOD-323F package is slighly better for SMD soldering (flatter) but it's hard to find.

* https://www.aliexpress.com/item/1005001498312983.html BAT60B diode, 1N5819 substitute (3A vs 350mA for RGB).

Note that in reality current is limited to 500 mA (900 mA would need USB3.0 negotiation and unsupported by hardware).

Even with 3A BAT60B you won't get rid of the overheating issue (checked with nRFMicro 1.4 and 28 LEDs, it's heating up pretty substantially). 
It's caused by the Schottky's voltage drop multiplied by the overall current consumed the by LEDs (with 8-10 LEDs it's barely noticeable). You may check for "ideal" (zero drop) diodes or try larger diodes with a better heat dissipation.

* https://www.analog.com/en/technical-articles/ideal-diode-controller-eliminates-energy-wasting-diodes-in-power-or-ing-applications.html
* https://www.ti.com/product/TPS2116#product-details

Increasing the copper area also could help significantly (SOD-323 pads are super-tiny so heat just cannot dissipate properly).

Also see related issue here:

* https://github.com/joric/nrfmicro/issues/38

Also read the story about the old Elite-C thing, bad diode choice (good read):

* https://medium.com/@keebio/the-case-of-the-wayward-elite-c-73f0fd691f88

## Crystals

Note that there are two crystals. The 32M crystal is always present (it runs MCU core), the 32K external crystal is optional.

The 32.768 kHz external crystal (XTAL) can help running precompiled 3-rd party firmware and improve battery life (not much, the difference is just about 0.008 mA, so it's practically useless in that sense). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it).

An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:

* The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA.
* The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average
* The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal.

In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal.


### 1610 Package

You can use small crystals in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They can be soldered directly to the top of the Bluetooth module (polarity doesn't matter). Later revisions have dedicated footprint.

* https://www.aliexpress.com/item/33012635917.html (32.768 Khz crystal in 1610 package)

![](https://i.imgur.com/v0GoK7S.jpg)

### Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no polarity, no capacitors, and no grounding needed). 

* https://www.aliexpress.com/item/32833684573.html (32.768 Khz crystal in cylindrical 2*6 mm package)

![](https://i.imgur.com/YwX41jq.jpg)

### References

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal
* https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061


## Design ideas

The design was mostly about easy soldering and cheap components. Moving towards PCBA could change a few things.

A few ideas (in no particular order, no ETA):

* Use a combined (anode anode cathode) schottky diode such as [BAT54C](https://www.vishay.com/docs/85508/bat54.pdf) to do usb/battery switching rather than the schottky/mosfet/pull resistor combination favored by adafruit/nicenano. Leaks more than the mosfet switch though.

## References

* http://www.smdmark.com (probably the best SMD codes lookup site, in Chinese, understands ABx notation)
* http://caxapa.ru/codebook another SMD codes search
* https://lighthouseleds.com/blog/polarity-guide-of-0402-0603-0805-1206-and-most-all-smd-leds.html
