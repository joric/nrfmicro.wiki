This article is NOT about Bill of Materials, it's about substitutes and schemes. See [[Releases]] article for BOM. Also see [[Soldering]].

![welcome](https://user-images.githubusercontent.com/852547/183239355-e16e9c48-2163-46ca-b9f7-9fcf8997a277.png)

## Codes

This table helps to check part codes and spot a substitute part. Make sure that both package and description match.

Datasheet | Code | Package | Description | Comment | Aliexpress | nRFMicro
---|---|---|---|---|---|---
[2G4M08S1C](http://www.ebyte.com/en/downpdf.aspx?id=445) | S1C | SMD | nRF52840| 1M Flash / 256K RAM | [$3-$5 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1C)| *
[2G4M08S1CX](https://www.ebyte.com/downpdf.aspx?id=1320) | S1CX | SMD + IPEX | nRF52840 | 1M Flash / 256K RAM | [$6-$9 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1CX)| *
[2G4M08S1E](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1E | SMD | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| *
[2G4M08S1EX](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1EX | SMD + IPEX | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| *
[1N5819](https://www.diodes.com/assets/Datasheets/ds23001.pdf) |  S4 |SOD-323 | Schottky diode | 20V, 350 mA | [$0.84 / 100](https://www.aliexpress.com/item/32849879904.html) | >=1.2
[BAT60B](https://www.infineon.com/dgdl/Infineon-BAT60BSERIES-DS-v01_01-en.pdf?fileId=db3a304314dca3890115195908c50f0b) |  SL | SOD-323 | Schottky diode | 10V, 3A | [$0.94 / 20](https://www.aliexpress.com/item/1005001498312983.html) | >=1.2
[B0540WS-7](https://www.diodes.com/assets/Datasheets/B0540WS.pdf) | SF | SOD-323 | Schottky diode | 40V, 500 mA | [$2.00 / 10](https://www.aliexpress.com/item/4000546274459.html) | >=1.2
[MBR0540WS](https://www.y-ic.com/pdf/10c5681458/MBR0540-NL.pdf) | B4 | SOD-323 | Schottky diode | 40V, 500 mA | [$0.85 / 100](https://www.aliexpress.com/item/4000917132519.html) | >=1.2
[AO3406](http://www.aosmd.com/pdfs/datasheet/AO3406.pdf) | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/33020379198.html) |  <=1.1
[2n7002e](https://www.vishay.com/docs/70860/70860.pdf) | 7ERBC | SOT-23-3 | N-MOSFET | 60V, 240 mA | [$6.32 / 50](https://www.aliexpress.com/item/32908683685.html) | <=1.1
[Si2302](https://www.vishay.com/docs/70628/70628.pdf) | A7SHB | SOT-23-3 | N-MOSFET | 20V, 2.8A | [$0.95 / 50](https://www.aliexpress.com/item/33014985354.html) | <=1.1
[Si2301](https://www.vishay.com/docs/70627/70627.pdf)| A1SHB |SOT-23-3|P-MOSFET|20V, 2.3A | [$0.75 / 50](https://www.aliexpress.com/item/33014985354.html) | *
[Si2305](https://www.vishay.com/docs/70833/70833.pdf)| A5SHB |SOT-23-3|P-MOSFET|20V, 3.5A | [$1.50 / 50](https://www.aliexpress.com/item/33014985354.html) | *
[AO3407](http://www.aosmd.com/pdfs/datasheet/AO3407.pdf) | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/32491247912.html) | *
[TP4054](http://images.100y.com.tw/pdf_file/38-TP-TP4054x.pdf) | 54b6 | SOT-23-5 | Charger IC | up to 800 mA | [$0.78 / 10](https://www.aliexpress.com/item/32903061307.html) | *
[LTC4054](http://www.kontest.ru/datasheet/liner/ltc405442.pdf) | LTH7 | SOT-23-5 | Charger IC | up to 600 mA | [$0.60 / 20](https://www.aliexpress.com/item/32714940184.html) | *
[MCP73831](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KD** | SOT-23-5 | Charger IC | up to 500 mA | [$1.02 / 10](https://www.aliexpress.com/item//32714249253.html) | *
[MCP73832](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KR** | SOT-23-5 | Charger IC | up to 500 mA (High-Z) | [$1.99 / 10](https://aliexpress.ru/item/33016908513.html) | *
[LN2054](https://datasheet.lcsc.com/szlcsc/NATLINEAR-LN2054Y42AMR_C141406.pdf) | 2YL6 | SOT-23-5 | Charger IC | up to 500 mA | [$0.99 / 10](https://www.aliexpress.com/item/32834325642.html) | *
[MCP73811](http://ww1.microchip.com/downloads/en/devicedoc/22036b.pdf) | KSB7 | SOT-23-5 | Charger IC (digital) | Switchable 85/450 mA | [$10.34 / 20](https://www.aliexpress.com/item/32977687533.html) | 1.2 only
[AP2112K-3.3](https://www.diodes.com/assets/Datasheets/AP2112.pdf) | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA, QC 55 uA | [$0.92 / 10](https://www.aliexpress.com/item/32884059737.html) | *
[LD3985](https://www.st.com/resource/en/datasheet/ld3985.pdf) | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA, QC 70 uA | [$0.82 / 10](https://www.aliexpress.com/item/4000046333275.html) | *
[XC6220](https://www.torexsemi.com/file/xc6220/XC6220.pdf) | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, QC 8 uA | [$4.00 / 30](https://www.aliexpress.com/item/4000271612572.html) | *
[MIC5216](https://www.mouser.com/datasheet/2/268/mic5216-1082365.pdf) | LH33 | SOT-23-5 | LDO Regulator | 3.3V 500 mA, QC 3-8 uA | [$6.54 / 20](https://aliexpress.com/item/32603509778.html) | *
[FC1610AN](https://www5.epsondevice.com/en/products/crystal_unit/fc1610an.html)|A***L|1610|32.768 kHz Crystal|1.65x1.05mm|[$3.37 / 10](https://www.aliexpress.com/item/33012635917.html) | 1.4
[FC-12M](https://datasheet.lcsc.com/lcsc/1810251322_KDS-Daishinku-1TJG125DR1A0019_C93231.pdf)|DA***|2012|32.768 kHz Crystal|2.0x1.2mm|[$2.67 / 10](https://www.aliexpress.com/item/32991925425.html) | 1.4
[FC-135](https://jlcpcb.com/parts/componentSearch?searchTxt=C32346)|A****|3215|32.768 kHz Crystal|3.2x1.5mm|[$1.90 / 10](https://www.aliexpress.com/item/1005003008025686.html) | 1.4



* Aliexpress is mostly Vanxy store because of combined shipping (beware, he often ships LTC4054 as TP4054).

## Substitutes

Choose components with the largest forward current and smallest QC (leak), e.g. XC6220 is better than AP2112.

* AP2112 LDO regulator (600 mA with 55 uA leak) is replaceable with a much better XC6220 (1A with 8 uA leak).
* 1N5819 Schottky diode (350 mA) is replaceable with 3A BAT60B (still heats up pretty substantially with 10+ RGB LEDs).
* LTC4054 charger (600 mA) is replaceable with more reliable 500 mA MCP73831 (noname China vs USA Microchip).

Note that on charge complete the STAT pin on MCP73831 goes HIGH where as on MCP73832 it becomes High-Z. Hasu uses MCP73832 in his [HHKB controller](https://github.com/tmk/HHKB_controller) to avoid leaking back to VUSB but it doesn't really seem to matter here.

### Looting

You can salvage a few parts from the old computer motherboards (they are mostly unrelated to nRFMicro):

* Resistors (very few useful ones, mostly 22 Ohm and/or resistor arrays).
* A few 10 uF or 15 uF ceramic capacitors under the CPU, mostly 0.1 uF elsewhere.
* Many 2n7002 N-MOSFETS marked 7Ex or 702x, a few or no P-MOSFETS marked TR7x, lots of useless transistors.
* Shottky diodes marked SL or S4 (mostly useless Schottky diode pairs in SOT-23 - KJE or 65s).
* 32.768 kHz crystal in a cylindrical package, 25 MHz chip crystal in SMD package.

### Alternative modules

There's currently shortage of E73 2G4M08S1C so there are alternative modules arrived lately:

* [2G4M08S1CX](https://aliexpress.com/wholesale?SearchText=2G4M08S1CX) - needs external antenna with IPEX connector.
* [2G4M08S1E](https://aliexpress.com/wholesale?SearchText=2G4M08S1E) - nRF52833-based (half Flash, no Python). Lacks 1.11 (D0), needs wire jumper. Also it might not run full ZMK with OLED/RGB support because it's larger than 512K. **Upd.** nRF52833 are now supported by ZMK https://github.com/zmkfirmware/zmk/pull/912

See pinout here https://github.com/joric/nrfmicro/wiki/Pinout#e73-2g4m08s1cx

#### Antennas

You can buy E73-compatible IPEX-I antennas here:

* https://www.aliexpress.com/item/4001282492257.html (1 pcs)
* https://www.aliexpress.com/item/4000141195687.html (5 pcs)

![](https://ae01.alicdn.com/kf/He3616026ea6241a98047560798700566E/5PCS-Lot-TX2400-FPC-5015-2-4GHz-FPC-Wifi-Antenna-3-0dBi-Omnidirectional-4g-FM-Antennas.jpg)

Looks like it's also possible to solder ceramic antenna in place of connector ([source](https://discord.com/channels/675924128108118016/718844332760760422/898944813251051561)):

![IMG_20211016_224230__01](https://user-images.githubusercontent.com/852547/137601389-7f112970-4f43-40f9-984e-b9fe560ef50e.jpg)

### Resistors

* 100K in the power selector may be replaced with 820K or 2M, it only affects opening time (t = 3nC/5V*2M = ~1200uS)
* 10K in the charger (100 mA current) may be replaced to 2K (max) if you have > 500 mAh batteries (1C rate is 1000/R)

### LDO

#### AP2112K

AP2112K 3.3V LDO leaks around 55uA in work load (0.055mA, 100 mAh in 2.5 months):

![](https://i.imgur.com/s5Yrfge.jpg)

Note the internal 3M pulldown that is responsible for about 1.5 uA of the overall 55uA leak:

![](https://i.imgur.com/al3XEEg.png)

If you're strapped on space/money you can use the xc6220, which pulls around 8uA in PS (Power Saving) mode. Much better than the ~55uA of the ap2112k. xc6220 can also output more amperage.

If you have the space and money, there's a big line of TI Buck and Buck/Boost switching regulators that have very low quiescient power 4-30uA, which means you keep low power use when sleeping, but when running, you get efficiency in the 90%s, which is quite good compared to the ap2112k/xc6220. Check TIs website or look for TPS62/TPS63 lines of products.

#### XC6220

XC6220 is better than AP2112K. It's SOT-23-5 with the same pinout. It supports HS (High Speed) and PS (Power Saving, ~1-10mA range) modes.
Bluetooth transmission is about 1.2-1.6 mA peak so we're mostly going to be in the PS mode.

* https://www.torexsemi.com/file/xc6220/XC6220.pdf

![image](https://user-images.githubusercontent.com/852547/122690340-617a1f80-d242-11eb-98cf-1aceec55da8c.png)

![](https://i.imgur.com/DCtBgaC.png)

* https://www.aliexpress.com/item/4000271612572.html XC6220B331MR-G, AP2112K-3.3 substitute (8uA vs 55uA leak).

#### Misc

Looking at the graphs makes the xc6504 even more interesting though, seems like for 1-2 mA Bluetooth transmissions it could actually be as low as 1 uA working current, and the xc6504 is quite cheap on lcsc.

### Crystal

There are two types of crystals on the board. The 32M crystal is mandatory (it runs MCU), the 32K external crystal is optional.

The 32K (32.768 kHz) external crystal (XTAL) can help running precompiled 3-rd party firmware and improve battery life (not much, the difference is just about 0.008 mA, so it's practically useless in that sense). You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it).

An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:

* The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA.
* The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average
* The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal.

In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal.


#### 1610 Package

You can use small crystals in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They can be soldered directly to the top of the Bluetooth module (polarity doesn't matter). Later revisions have dedicated footprint.

* https://www.aliexpress.com/item/33012635917.html (32.768 Khz crystal in 1610 package)

![crystal-inline](https://user-images.githubusercontent.com/852547/134743508-0c06049e-c1bd-49f3-bf06-f3230dc19d48.jpg)


#### 3215 package

It's possible to replace 1610 package with 3215 package on nRFMicro 1.4. It barely fits but it works.

![crystal-14](https://user-images.githubusercontent.com/852547/134743497-b9783663-207c-4a2a-a178-1a42fb44b8f2.jpg)

Got this crystal on JLCPCB, see [[PCBA]] article, part number https://jlcpcb.com/parts/componentSearch?searchTxt=C32346

![crystal-14-2](https://user-images.githubusercontent.com/852547/134743504-059d1844-075b-406f-a0e0-b41b6c2aa933.jpg)

#### Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no polarity, no capacitors, and no grounding needed). 

* https://www.aliexpress.com/item/32833684573.html (32.768 Khz crystal in cylindrical 2*6 mm package)

![crystal-barrel](https://user-images.githubusercontent.com/852547/134743507-b926fc2f-4d73-4602-95e9-75cca30a6fb6.jpg)

#### Links

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal
* https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061

## RGB

RGB is fully supported by [[ZMK]] now. Video:

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

You may use any addressable RGB leds, if you enable VCC control in firmware. There was an RGB leak issue in the earlier versions. Now all the latest nRFMicro releases have the output switch that cuts off external VCC so there's no leak anymore.

**nRFMicro doesn't have the RGB leak issue anymore (software controlled EXT_GND since 1.0, EXT_VCC since 1.2).**

The problem is that addressable RGB LEDs draw up to 1 mA each when off.

* https://cdn-shop.adafruit.com/product-files/1138/SK6812+LED+datasheet+.pdf (see "Static power consumption")
* https://www.pjrc.com/how-much-current-do-ws2812-neopixel-leds-really-use

Possible solutions would be desoldering ALL LEDs or cutting VCC line on the Corne/Helidox boards or/and adding a software-controllable
switch to the power bus. The only source of power on the keyboard is the keyboard controller so if we disconnect VCC or GND pins internally, we completely prevent the battery leak. Historically there were two methods:

* ЕXT_VCC - software-controlled VCC output from the controller
* EXT_GND - software-controlled GND output from the controller

It's either EXT_VCC or EXT_GND, not both. Note keyswitch matrix works no matter what, because it's wired directly to gpio pins.

### P-MOSFET-based switch for EXT_VCC

You could try disabling external VCC bus with a P-MOSFET. The 2M pull-down resistor keeps the switch open by default. There's a tradeoff in battery leak (I = 3.3V/2M = ~1.65 uA) vs mosfet opening time (t = 3nC/3.3V*2M = ~1800uS) for the 2M resistor.

You can keep LEDs turned off indefinitely and the keyboard matrix still works (it's connected to its own bus through the MCU). The GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the High state on the power pin even during a deep sleep, preserving the battery.

TL;DR: this switch works in reverse, high level on the POWER_PIN sets low level on EXT_VCC.

![](https://i.imgur.com/x4iiw9G.jpg)

### N-MOSFET-based switch for EXT_GND

nRFMicro boards prior to 1.2 were cutting off external GND (not VCC). The schematic (taken from Hasu Alt controller) is somewhat flawed, it leaks current if the pin is not in the Hi-Z state (set the pin to input to save power). You can significantly reduce battery leak with 100K, 1M or even 2M resistor.

```
<Joric> hasuTMK, can you please elaborate about power control from Alt controller?
apparently when power pin is GND it leaks about 0.5 mA straight to the ground. or not?
how to make it battery friendly?
<Joric> people say 100K or even 1M will do, mosfet doesn't need much current
<Joric> i'm just wondering what were you thinking
<hasuTMK> It is just for sake of my assembly process. I also think you can use those values.
```

You can replace R = 10K with R = 2M (gate charge q = 3nС max, at Vgs = 4.5V). After that we get only 1.65uA leakage current (I = 3.3V/2M) with ~ 450uS mosfet opening time (t = q/I = 3nC/1.65uA).

![](https://i.imgur.com/iUnn78r.jpg)


### LDO-based switch (EN pin)

Another possible solution is to use a single 3.3V or 5V LDO (Low Dropout Regulator) to control VCC output. There's EN pin on the regulator that enables output voltage at a logical High, so you get both regulated output and a trigger without pull-up resistors. The problem is to use it you would need a second LDO (or use an internal LDO if any) to power MCU separately.

You can use AP2112K-3.3-TRG1 in SOT-23-5 package, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3, $6 for 100 pcs, marked 4A2D, probably XC6204)

### Other methods

You can also try adding power switching circuit to the keyboard. It could be problematic but possible to cut through the VCC line for the LEDs on the keyboard and to add a digital switch. You can cut off the OLED screen as well.

Circuitjs simulation for the power switch: https://tinyurl.com/t9ayker

[![](https://i.imgur.com/eMkYgma.jpg)](https://tinyurl.com/t9ayker)

The "Hasu scheme" (see [HHKB_controller_revG.pdf](https://github.com/tmk/HHKB_controller/blob/master/schematic/HHKB_controller_revG.pdf)) sets power pin (PORTD) to low to disable switchboard ("input with pull-up" is not related to the power switch, it's another circuit, matrix output, PORTB). See [hhkb_avr.h](https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hhkb/hhkb_avr.h#L51). For the power switch we just set mosfet pin to High for ON and set it Low for OFF.

```cpp
static inline void KEY_POWER_OFF(void) {
    /* input with pull-up consumes less than without it when pin is open. */
    DDRB = 0x00; PORTB = 0xFF;          // change pins input with pull-up
    DDRD |= (1<<4); PORTD &= ~(1<<4);   // MOS FET switch off
}
```

So the options are:

1. Single N-MOSFET (Si2036) disconnects GND, usually there's no room for the second GND net.
2. Single P-MOSFET (AO3047) disconnects VCC at 1, interferes with deep sleep on some MCUs
3. Two mosfets and a resitor to model high-side switch with active-high enable pin.
4. Solid state relay (also high-side switch with active-high enable pin).
5. Voltage regulator and the EN pin (also high-side switch with active-high enable pin).

Possible 2 mosfet solution (LVCC is LED VCC line, digital POWER_PIN turns LVCC on with the logical 1):

![](https://i.imgur.com/fe5iJWG.jpg)

Possible solid state relay solution in SOT-23-5: [G5243A](https://www.aliexpress.com/item/32906275427.html) ([Vanxy store](https://vanxy888.aliexpress.com/store/1911309)).

![](http://images.vfl.ru/ii/1513688180/e318d121/19850638_m.png)

Wire POWER_PIN to EN, GND to GND, VCC to IN, LVCC to OUT. Capacitors are not necessary.

* G5243A substitutes (high-side switch with active-high enable pin): AP2821, RT9724.
* Other possible substitutes (different pinout):
RT9711
NCP380
FP6861
RT9706
AAT4612
AAT4250
AAT4610
AAT4618
NCT3521U
MIC5214
RT9702
PI5PD2051B, 41B
PI5PD2061, 65
R5524N
LN9701
AOZ1310
YF9001
SiP4610
AAT4614
R5523N
SC1301A/B.

Possible LDO solution in SOT-23-5: AP2112K-3.3-TRG1, XC6220B331MR-G, generally all the LDO regulators with the EN pin.

### Diode overheating issue

**Upd.** Apparently diode is not responsible that much, see [even I connect 1N5819W(SOD123) directly to these two pad, the board still hot while I turn on the RGB](https://discord.com/channels/675924128108118016/718844332760760422/896350518853664788).

Schottky diode in the power selector circuit (1N5819 in SOD-323 package) is rated 350 mA, full LED matrix that can draw up to 900 mA (60 LEDs at 15 mA each) so it can lead to overheating of the diode (only when powered from USB). Most SOD-323 diodes seem to have 350 mA continiuous forward current. There are rare power diodes such as 0.5 mA B0540WS-7 or 3A BAT60B. Note that SOD-323F package is slighly better for SMD soldering (flatter) but it's hard to find.

* https://www.aliexpress.com/item/1005001498312983.html BAT60B diode, 1N5819 substitute (3A vs 350mA for RGB).

Note that in reality current may exceed 1A (USB 2.0 should be capped to 500 mA but really you can draw much more than that).

Even with 3A BAT60B you won't get rid of the overheating issue (checked with nRFMicro 1.4 and 28 LEDs, it's heating up pretty substantially). 
It's caused by the Schottky's voltage drop multiplied by the overall current consumed the by LEDs (with 8-10 LEDs it's barely noticeable). You may check for "ideal" (zero drop) diodes or try larger diodes with a better heat dissipation.

* https://www.analog.com/en/technical-articles/ideal-diode-controller-eliminates-energy-wasting-diodes-in-power-or-ing-applications.html
* https://www.ti.com/product/TPS2116#product-details

Increasing the copper area also could help significantly (SOD-323 pads are super-tiny so heat just cannot dissipate properly).

Here's how diode pads look in nRFMicro 1.4 (middle of the picture, pads 1 and 2). The size of those tiny pads actually made the layout possible becase I needed data vias around there.
Resistors are so tightly packed you can't even put a trace between them.

![image](https://user-images.githubusercontent.com/852547/120915543-a8520c00-c6bd-11eb-9ba1-e583ee036a64.png)

All the traces in nRFMicro are 0.2 mm. If you go sub 0.2 this calculator might help:

* https://www.omnicalculator.com/other/pcb-trace-current

![image](https://user-images.githubusercontent.com/852547/120915589-e3ecd600-c6bd-11eb-8f5a-a46c8e4a597b.png)

Also see related issue here:

* https://github.com/joric/nrfmicro/issues/38

Also read the story about the old Elite-C thing, bad diode choice (good read):

* https://medium.com/@keebio/the-case-of-the-wayward-elite-c-73f0fd691f88

## Charging


### nRFMicro Charger

Charging current is set by the PROG pull-down resistor, `Icharge = 1000V/Rprog`. Safe charging current in mA roughly equals battery capacity in mAh ([1C rate](https://www.large.net/news/8du43qb.html)) and default batteries are 100 mAh so charging current is 100 mA and PROG resistor is 10K.

If you want 2500 mAh battery, mind that charging it at 100 mA would take 25 hours. Charging current is also limited by the USB port (USB 2.0 is 500 mA) and the charger (TP4054/MCP73831 both rated for about 500 mA), so the best you can do is replace 10K resistor with a 2K resistor for 500 mAh. Charging still takes at least 5 hours (2500 mA / 500 mA).

Software control in nRFMicro 1.3 (PROG resistor wired to the GPIO pin) adds more options with 13K internal pull-down:

* 10K resistor (100 mAh default) with 13K pull-down option: 1000/(10+13) ~= 43 mA (for LIR2032 coin cell batteries)
* 2K resistor (500 mAh default) with 13K pull-down option: 1000/(2+13) ~= 67 mA (for small Li-Po batteries)


```cpp
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_NOPULL); // charger disabled (PROG pin set to float)
nrf_gpio_cfg_output(PROG_PIN); nrf_gpio_pin_write(PROG_PIN, 0); // just the onboard resistor
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_PULLDOWN); // onboard resistor and 13K internal pulldown
```

![](https://i.imgur.com/BFLW5bb.jpg)

### 03962A Charger

Neither TP4054 nor BQ24072 (introduced in nicenano V2) provide overdischarge protection. BQ24072 [provides short-circuit protection](https://e2e.ti.com/support/power-management-group/power-management/f/power-management-forum/742371/bq24072-battery-over-discharge-shutdown) but not the overdischarge protection. Unprotected 18650s (or coin cells) can't go lower than is 2.5V or they die. If they go lower it causes permanent damage to the cell. Even worse, if you don't realize you severely overdischarged a Li-Ion cell and try to recharge it, there's a significant chance of thermal runaway (explosion).

The 03962A schematic provides both overcharge and overdischarge protection with DW01A, R3 is RProg (charging current):

![03962A-schematic](https://www.best-microcontroller-projects.com/image-files/tp4056-breakout-boad-schematic-enh.jpg)

* Overdischarge protection IC is DW01A: https://www.best-microcontroller-projects.com/dw01a.html

You can use 03962A charger for LIR2032s (35 mA max charging current) either, but you must to replace R3 = RProg. TP4056 current is calculated differently from TP4054, it's `Icharge = 1200V/Rprog`, so closest R is 34K at 35 mA (you can buy 33K).

* http://www.dothediy.com/2018/08/dual-lir2032-charger.html

![charger](https://user-images.githubusercontent.com/852547/136074068-6f8b8e7f-edb2-44a1-bdb8-11167ddd5a0f.jpg)

Using default R3 = 1.2K (1000 mA) or 10K (120 mA) for coin cell LIR2032 batteries (rated at 35 mA max) is not safe.

You can use that as an external charger for 18650s batteries. You would have to disable the built-in nRFMicro charger by desoldering the PROG resistor, solder USB 5V+/GND to +/- and solder OUT+/OUT- to B+/B- pins of the nRFMicro.

### Other chargers

* There's also MCP73812, it has CE pin but doesn't have digital power selector (charging current is Rprog-controlled).
* There's a whole bunch of SOT-23-5 chargers it seems ([TP4054, TP4055, TP4065](https://www.aliexpress.com/item/4001017358928.html)), all SOT-23-5 all MCP73831 clones. Using MCP73831 at the time probably was a bad decision, it's just that Adafruit feather uses it. It's worth to go with TP4054 next time. The cheapest substitute with the english datasheet is LN2054Y42AMR.
* You could try to get rid of the battery measuring voltage divider altogether (minus 2 resistors) and use internal input [VDDHDIV5](https://devzone.nordicsemi.com/f/nordic-q-a/46513/how-to-measure-battery-voltage-4-2v-3-0v-without-external-resistors-on-nrf52840) of SAADC (still needs 10 uH inductor for the high voltage mode). Sadly, without the divider you can't measure the battery when the USB is on because power selector switches to USB.
* Nicenano V2 and Mikoto use BQ24075 in VQFN-16 package.

### Measuring battery capacity

You can measure either battery voltage with voltage divider or both battery current and voltage (also temperature) with fuel gauges.

Note that nRFMicro 1.1 uses 10K/13K divider (external pull up/internal pull-down). That'd give us about 4.2 V / 26 K = 0.16 mA leak (that's quite a lot), however it can be controlled from firmware (internal pull down can be turned off). Also the battery can be disconnected through the physical on/off switch. nRFMicro 1.2 introduces 800K/2M battery divider so the leak is almost non-existent (1.5 uA, or 0.0015 mA).

#### Voltage divider

There are two versions of the battery voltage measuring circuit pointed out here:

* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52

To reduce the leakage current through the voltage divider to the minimum, we want the total resistance to be as high as possible. Therefore, we choose R1 to be 800 KΩ. This is the maximum source resistance we can have if we use an acquisition time of 40 us, see here https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.nrf52832.ps.v1.1%2Fsaadc.html

We also want R2 to be large. R2 should be chosen such that the input voltage does not exceed Vdd when the battery is full (4.2 V). In this example Vdd is 3.3 V, so we choose R2 to be 2 MΩ which will give 3 V at AIN when battery is 4.2 V. With a gain of 1/5 we can use the internal reference at 0.6 V.

The leakage current with this configuration will be:

4.2 V / 2.8 MΩ = 1.5 uA
If you are using lower Vdd, R2 will have to be smaller and the leakage current will increase.

#### Usable ADC resolution

If we assume that the voltage range of the Lithium battery is 2.7 V - 4.2 V, i.e. 2.7 V when empty and 4.2 V when fully charged, then the voltage range on the ADC AIN input pin is:

* Maximum voltage: 4.2 V * (2 M/(0.8 M+2 M)) = 3 V
* Minimum voltage: 2.7 V * (2 M/(0.8 M+2 M)) = 1.93 V
* ADC value at 4.2 V – 12 bit setup: 3 V * (1/5) / 0.6 V * 4095 = 4095
* ADC value at 2.7 V - 12 bit setup: 1.93 V * (1/5) / 0.6 V * 4095 = 2634
* Usable ADC resolution - 12 bit setup: 4095 - 2634 = 1461

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/5086.schemeit_2D00_project-_2800_7_2900_.png)

(Leakage current 4.2 V / 2.8 MΩ = 1.5 uA)

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-04-DZ-943/0172.schemeit_2D00_project-_2800_8_2900_.png)

R1=4M, R2=10M, Cext=10nF, Csample=2.5pf, leakage current 4.2V / (10MOhm + 4MOhm) = 300nA

You can also try using a pfet controlled by a mcu pin with a capacitor in series, that way there's no leakage, apart from the iq from the pfet (via @gms):

![](https://i.imgur.com/hNSugwp.png)

#### Fuel gauge

* There are things like [STC3100](https://www.st.com/resource/en/datasheet/stc3100.pdf) with a built in battery gauge (current in/current out over time), but it's controlled via I2C, so that might be too complicated and it's pretty expensive overall: STC3100 costs $1-$1.5. Current gives way more accurate measurement in terms of battery capacity though, voltage is [superflat](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png) almost the entire discharge time:

![](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-discussions-components-files/4/e3e3e3e3.png)

* There are also other dedicated ICs, like [MAX17055](https://datasheets.maximintegrated.com/en/ds/MAX17055.pdf) (The MAX17055 is a low 7μA operating current fuel gauge which implements Maxim ModelGauge™ m5 EZ algorithm. The MAX17055 provides precision measurements of current, voltage, and temperature). It costs $2 on lcsc.

* There is also [LC709203](https://www.onsemi.com/pub/Collateral/LC709203F-D.PDF) used in [[BluePhage|ALternatives]], this is the only one supported by Circuitpyhon, so recommended. Example wiring (note those fuel gauges do NOT include battery charging ICs):

![LC709203 wiring](https://i.imgur.com/E0r67xy.png)

Note that the nRF52 chips have a temperature sensor embedded. We don't call it in our keyboard software but it would be relatively easy to add. Perhaps a bit more difficult than just adding a library for the DHT temp sensor:

* https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.nrf52832.ps.v1.1%2Ftemp.html

### Discharge rates

More realistic charge for RC batteries (from http://learningrc.com/lipo-battery):

![](https://i.imgur.com/Qd6xtjB.png)

### Disabling the charger

It's possible to monitor battery voltage accurately while charging. You'd need to disable the charger to see the lipo's actual value.

_you will need to occasionally stop the charge current to read the battery voltage at open load. This will help you correctly find the actual State Of Charge (SOC)_

* https://electronics.stackexchange.com/questions/428217/how-to-measure-the-battery-voltage-while-charging

Without disabling the charger you get somewhat average voltage between 4.2V and the actual battery voltage so you have to account for it.

Chargers such as MCP73831 or TP4054 can be disabled by setting PROG pin to float (this is official documented way of disabling those chargers). Disabling a charger in software is super easy. Just cut the line after the PROG resistor and put a digital pin there. Set it to 0 to enable, set it to float (input with no-pull or default high-z state) to disable.

![](https://i.imgur.com/jSSHjzq.png)

It's probably even better when the charger is disabled by default, people using non-chargeable batteries all the time, getting a Li-Po is somewhat more complicated.

Another possible solution could be using MCP73811, which has enable pin (CE) and also can digitally switch between 85 mA and 450 mA, that could be useful for handling different batteries (recommended charging current is at most 1x capacity, e.g. 100 mA for 100 mAh battery).

**WARNING: MCP73811 is not MCP73831 compatible, the pinout is different, they work differently!**

* http://ww1.microchip.com/downloads/en/DeviceDoc/22036b.pdf (MCP73811 datasheet)
* http://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf (MCP73831 datasheet)

![](https://i.imgur.com/iWEuzSE.png)

**MCP73811**

* 3.1 Charge Enable Input (CE)
A logic High enables battery charging. A logic Low
disables battery charging. The charge enable input is
compatible with 1.8V logic.

* 3.5 Current Regulation Set (PROG)
For the MCP73811, the current regulation set input
(PROG) functions as a digital input selection. A logic
Low selects a 85 mA charge current; a logic High
selects a 450 mA charge current.

Sadly MCP73811 are kind of rare and expensive, the cheapest I could find cost $0.50 a piece:

* https://www.aliexpress.com/item/32977687533.html (MCP73811T-420IOT, $10 for 20 pcs)

## Reverse polarity protection

You may accidentally connect the battery in reverse. Neither nRFMicro nor Nice!nano 1.0/2.0 have reverse polarity protection (BQ24073 doesn't have it either). Connecting a battery in reverse results in a momentary death of a charger IC (typically MCP73831). 

Same goes for the majority of DIY boards, e.g. Hasu and YDKB controllers. This is a very common mistake, considering battery connectors do not really have a standard. There is no rule for a proper connector orientation. Even in China, batteries from Taobao aren't always the same.

* https://community.particle.io/t/why-isnt-battery-polarity-always-the-same-in-jst-pins/44474/2

Hasu polarity is used by Particle, Sparkfun and Adafruit. YDKB polarity is used by Aliexpress sellers and Varmilo VB87M. Luckily you can change the order of the wires in the connector without recrimping or resoldering (there are plastic latches).

![bh4uwuJ](https://user-images.githubusercontent.com/852547/179790170-3947d0ea-fd24-43c5-a18c-31812596e01d.jpg)

To protect the board you can use a single N-FET (not P-FET!) after the battery (ala Mitosis hardware):

![image](https://user-images.githubusercontent.com/852547/179790825-701b8c39-39ea-4877-ab1c-0155aa24d784.png)

You could also use a P-FET and a Schottky diode as here ([discord](https://discord.com/channels/675924128108118016/698923975002292245/999027997782843442)):

* https://components101.com/articles/design-guide-pmos-mosfet-for-reverse-voltage-polarity-protection

before|after
---|---
![image](https://user-images.githubusercontent.com/852547/179869522-8f9bfd8e-1f45-4768-afd5-1ca4735e0399.png)|![image](https://user-images.githubusercontent.com/852547/179869526-d7cf5ffd-99be-4649-8384-e96a30734e30.png)


Given some space you could even have autodetected/arbitrary polarity:

![image](https://user-images.githubusercontent.com/852547/179790955-e7baad5f-1f1b-483d-a080-874428efa543.png)

## References

* http://www.smdmark.com (probably the best SMD codes lookup site, in Chinese, understands ABx notation)
* http://caxapa.ru/codebook another SMD codes search
* [Methods preventing reverse current in LDOs](https://e2e.ti.com/blogs_/b/powerhouse/archive/2018/07/25/ldo-basics-preventing-reverse-current-in-ldos)

