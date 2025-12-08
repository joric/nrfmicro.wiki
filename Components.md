This article is NOT about Bill of Materials, it's about component substitutes. See [[Releases]] article for BOM. Also see [[Soldering]].

![welcome](https://user-images.githubusercontent.com/852547/183291284-29a564aa-333b-44a5-8adb-f0035c38dde9.png)
<br/>_Welcome to electronics! (1-wire SOT23 EEPROM actually exists, e.g. [AT21CS01](https://eu.mouser.com/datasheet/2/268/AT21CS01_AT21CS11_Serial_EEPROM_Unique_ID_Data_DS2-3048656.pdf))_

### Codes

This table helps to check part codes and spot a substitute part. Make sure that both package and description match.

Datasheet | Code | Package | Description | Comment | Aliexpress | nRFMicro
---|---|---|---|---|---|---
[2G4M08S1C](http://www.ebyte.com/en/downpdf.aspx?id=445) | S1C | SMD | nRF52840| 1M Flash / 256K RAM | [$3-$5 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1C)| All
[2G4M08S1CX](https://www.ebyte.com/downpdf.aspx?id=1320) | S1CX | SMD + IPEX | nRF52840 | 1M Flash / 256K RAM | [$6-$9 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1CX)| All
[2G4M08S1E](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1E | SMD | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| All
[2G4M08S1EX](https://www.ebyte.com/en/downpdf.aspx?id=1035) | S1EX | SMD + IPEX | nRF52833 ([issues](https://github.com/joric/nrfmicro/wiki/Components#alternative-modules)) | 512K Flash / 128K RAM | [$5-$6 / 1](https://www.aliexpress.com/wholesale?SearchText=E73%202G4M08S1E)| All
[1N5819](https://www.diodes.com/assets/Datasheets/ds23001.pdf) |  S4 |SOD-323 | Schottky diode | 20V, 350 mA | [$0.84 / 100](https://www.aliexpress.com/item/32849879904.html) | >=1.2
[BAT60B](https://www.infineon.com/dgdl/Infineon-BAT60BSERIES-DS-v01_01-en.pdf?fileId=db3a304314dca3890115195908c50f0b) |  SL | SOD-323 | Schottky diode | 10V, 3A | [$0.94 / 20](https://www.aliexpress.com/item/1005001498312983.html) | >=1.2
[B0540WS-7](https://www.diodes.com/assets/Datasheets/B0540WS.pdf) | SF | SOD-323 | Schottky diode | 40V, 500 mA | [$2.00 / 10](https://www.aliexpress.com/item/4000546274459.html) | >=1.2
[MBR0540WS](https://www.y-ic.com/pdf/10c5681458/MBR0540-NL.pdf) | B4 | SOD-323 | Schottky diode | 40V, 500 mA | [$0.85 / 100](https://www.aliexpress.com/item/4000917132519.html) | >=1.2
[AO3406](http://www.aosmd.com/pdfs/datasheet/AO3406.pdf) | A69T | SOT-23-3 | N-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/33020379198.html) |  <=1.1
[2n7002e](https://www.vishay.com/docs/70860/70860.pdf) | 7ERBC | SOT-23-3 | N-MOSFET | 60V, 240 mA | [$6.32 / 50](https://www.aliexpress.com/item/32908683685.html) | <=1.1
[Si2302](https://www.vishay.com/docs/70628/70628.pdf) | A7SHB | SOT-23-3 | N-MOSFET | 20V, 2.8A | [$0.95 / 50](https://www.aliexpress.com/item/33014985354.html) | <=1.1
[Si2301](https://www.vishay.com/docs/70627/70627.pdf)| A1SHB |SOT-23-3|P-MOSFET|20V, 2.3A | [$0.75 / 50](https://www.aliexpress.com/item/33014985354.html) | All
[Si2305](https://www.vishay.com/docs/70833/70833.pdf)| A5SHB |SOT-23-3|P-MOSFET|20V, 3.5A | [$1.50 / 50](https://www.aliexpress.com/item/33014985354.html) | All
[AO3401](http://www.aosmd.com/pdfs/datasheet/AO3401.pdf) | A19T | SOT-23-3 | P-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/32491247912.html) | All
[AO3407](http://www.aosmd.com/pdfs/datasheet/AO3407.pdf) | A79T | SOT-23-3 | P-MOSFET | 30V, 4.1A | [$0.95 / 50](https://www.aliexpress.com/item/32491247912.html) | All
[TP4054](http://images.100y.com.tw/pdf_file/38-TP-TP4054x.pdf) | 54b6 | SOT-23-5 | Charger IC | up to 800 mA | [$0.78 / 10](https://www.aliexpress.com/item/32903061307.html) | All
[LTC4054](http://www.kontest.ru/datasheet/liner/ltc405442.pdf) | LTH7 | SOT-23-5 | Charger IC | up to 600 mA | [$0.60 / 20](https://www.aliexpress.com/item/32714940184.html) | All
[MCP73831](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KD** | SOT-23-5 | Charger IC | up to 500 mA | [$1.02 / 10](https://www.aliexpress.com/item//32714249253.html) | All
[MCP73832](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP73831-Family-Data-Sheet-DS20001984H.pdf) | KR** | SOT-23-5 | Charger IC | up to 500 mA ([High-Z](#Chargers))| [$1.99 / 10](https://aliexpress.ru/item/33016908513.html) | All
[LN2054](https://datasheet.lcsc.com/szlcsc/NATLINEAR-LN2054Y42AMR_C141406.pdf) | 2YL6 | SOT-23-5 | Charger IC | up to 500 mA | [$0.99 / 10](https://www.aliexpress.com/item/32834325642.html) | All
[MCP73811](http://ww1.microchip.com/downloads/en/devicedoc/22036b.pdf) | KSB7 | SOT-23-5 | Charger IC (digital) | Switchable 85/450 mA | [$10.34 / 20](https://www.aliexpress.com/item/32977687533.html) | 1.2 only
[AP2112K-3.3](https://www.diodes.com/assets/Datasheets/AP2112.pdf) | G3P | SOT-23-5 | LDO Regulator | 3.3V 600 mA, QC 55 uA | [$0.92 / 10](https://www.aliexpress.com/item/32884059737.html) | All
[LD3985](https://www.st.com/resource/en/datasheet/ld3985.pdf) | 4A2D  | SOT-23-5 | LDO Regulator | 3.3V 150 mA, QC 70 uA | [$0.82 / 10](https://www.aliexpress.com/item/4000046333275.html) | All
[XC6220](https://www.torexsemi.com/file/xc6220/XC6220.pdf) | H633P | SOT-23-5 | LDO Regulator | 3.3V 1A max, QC 8 uA | [$4.00 / 30](https://www.aliexpress.com/item/4000271612572.html) | All
[MIC5216](https://www.mouser.com/datasheet/2/268/mic5216-1082365.pdf) | LH33 | SOT-23-5 | LDO Regulator | 3.3V 500 mA, QC 3-8 uA | [$6.54 / 20](https://aliexpress.com/item/32603509778.html) | All
[FC1610AN](https://www5.epsondevice.com/en/products/crystal_unit/fc1610an.html)|A***L|1610|32.768 kHz Crystal|1.65x1.05mm|[$3.37 / 10](https://www.aliexpress.com/item/33012635917.html) | 1.4
[FC-12M](https://datasheet.lcsc.com/lcsc/1810251322_KDS-Daishinku-1TJG125DR1A0019_C93231.pdf)|DA***|2012|32.768 kHz Crystal|2.0x1.2mm|[$2.67 / 10](https://www.aliexpress.com/item/32991925425.html) | 1.4
[FC-135](https://jlcpcb.com/parts/componentSearch?searchTxt=C32346)|A****|3215|32.768 kHz Crystal|3.2x1.5mm|[$1.90 / 10](https://www.aliexpress.com/item/1005003008025686.html) | 1.4

* Aliexpress is mostly Vanxy store because of combined shipping (beware, he often ships LTC4054 as TP4054).

### Substitutes

Choose components with the largest forward current and smallest QC (leak), e.g. XC6220 is better than AP2112.

* AP2112 LDO regulator (600 mA with 55 uA leak) is replaceable with a much better XC6220 (1A with 8 uA leak).
* 1N5819 Schottky diode (350 mA) is replaceable with 3A BAT60B (still heats up pretty substantially with 10+ RGB LEDs).
* LTC4054 charger (600 mA) is replaceable with more reliable 500 mA MCP73831 (noname China vs USA Microchip).

#### Chargers

Note that on charge complete the STAT pin on MCP73831 goes HIGH where as on MCP73832 it becomes High-Z (high impedance, i.e. it becomes disconnected). Hasu uses MCP73832 in his [HHKB controller](https://github.com/tmk/HHKB_controller) to avoid leaking back to VUSB but it doesn't really seem to matter here, I used both MCP73831 and MCP73832 (should be better) without any issues. There's no essential difference if there's HIGH on both ends or one end is floating, both turn LEDs off when charging is done.

#### Looting

You can salvage a few parts from the old computer motherboards (they are mostly unrelated to nRFMicro):

* Resistors (very few useful ones, mostly 22 Ohm and/or resistor arrays).
* A few 10 uF or 15 uF ceramic capacitors under the CPU, mostly 0.1 uF elsewhere.
* Many 2n7002 N-MOSFETS marked 7Ex or 702x, a few or no P-MOSFETS marked TR7x, lots of useless transistors.
* Schottky diodes marked SL or S4 (mostly useless Schottky diode pairs in SOT-23 - KJE or 65s).
* 32.768 kHz crystal in a cylindrical package, 25 MHz chip crystal in SMD package.

#### Alternative modules

There's currently shortage of E73 2G4M08S1C so there are alternative modules arrived lately:

* [2G4M08S1CX](https://aliexpress.com/wholesale?SearchText=2G4M08S1CX) - needs external antenna with IPEX connector.
* [2G4M08S1E](https://aliexpress.com/wholesale?SearchText=2G4M08S1E) - nRF52833-based (half Flash, no Python). Lacks 1.11 (D0), needs wire jumper. Also it might not run full ZMK with OLED/RGB support because it's larger than 512K. **Upd.** nRF52833 are now supported by ZMK https://github.com/zmkfirmware/zmk/pull/912

See pinout here https://github.com/joric/nrfmicro/wiki/Pinout#e73-2g4m08s1cx

##### Antennas

You can buy E73-compatible IPEX-I antennas here:

* https://www.aliexpress.com/item/4001282492257.html (1 pcs)
* https://www.aliexpress.com/item/4000141195687.html (5 pcs)

![](https://ae01.alicdn.com/kf/He3616026ea6241a98047560798700566E/5PCS-Lot-TX2400-FPC-5015-2-4GHz-FPC-Wifi-Antenna-3-0dBi-Omnidirectional-4g-FM-Antennas.jpg)

Looks like it's also possible to solder ceramic antenna in place of connector ([source](https://discord.com/channels/675924128108118016/718844332760760422/898944813251051561)):

![IMG_20211016_224230__01](https://user-images.githubusercontent.com/852547/137601389-7f112970-4f43-40f9-984e-b9fe560ef50e.jpg)

#### Resistors

* 100K in the power selector may be replaced with 820K or 2M, it only affects opening time (t = 3nC/5V*2M = ~1200uS)
* 10K in the charger (100 mA current) may be replaced to 2K (max) if you have > 500 mAh batteries (1C rate is 1000/R)

#### LED Polarity

LED polarity: **align square bracket on the PCB and the side of the LED painted green**.

![polarity](https://user-images.githubusercontent.com/852547/213743414-1289320e-da65-451b-a440-3047a316a011.jpg)

The negative electrode of the LED is marked by the green color on the front. The negative electrode of the PCB pad is marked by a silk screen 匚 frame. You do not really need to look at the diode back, ever. It's the standard SMD LED footprint, nobody changes that (see [#17](https://github.com/joric/nrfmicro/issues/17), [#39](https://github.com/joric/nrfmicro/issues/39)).

#### LDO

##### AP2112K

AP2112K 3.3V LDO leaks around 55uA in work load (0.055mA, 100 mAh in 2.5 months):

![](https://i.imgur.com/s5Yrfge.jpg)

Note the internal 3M pulldown that is responsible for about 1.5 uA of the overall 55uA leak:

![](https://i.imgur.com/al3XEEg.png)

If you're strapped on space/money you can use the xc6220, which pulls around 8uA in PS (Power Saving) mode. Much better than the ~55uA of the ap2112k. xc6220 can also output more amperage.

If you have the space and money, there's a big line of TI Buck and Buck/Boost switching regulators that have very low quiescient power 4-30uA, which means you keep low power use when sleeping, but when running, you get efficiency in the 90%s, which is quite good compared to the ap2112k/xc6220. Check TIs website or look for TPS62/TPS63 lines of products.

##### XC6220

XC6220 is better than AP2112K. It's SOT-23-5 with the same pinout. It supports HS (High Speed) and PS (Power Saving, ~1-10mA range) modes.
Bluetooth transmission is about 1.2-1.6 mA peak so we're mostly going to be in the PS mode.

* https://www.torexsemi.com/file/xc6220/XC6220.pdf

![image](https://user-images.githubusercontent.com/852547/122690340-617a1f80-d242-11eb-98cf-1aceec55da8c.png)

![](https://i.imgur.com/DCtBgaC.png)

* https://www.aliexpress.com/item/4000271612572.html XC6220B331MR-G, AP2112K-3.3 substitute (8uA vs 55uA leak).

##### TPS7A2633

Alternative to the XC6220, seems cheaper with 1/4th the quiescent. TPS7A2633 is the specific chip with 3.3 output

* https://www.ti.com/lit/ds/symlink/tps7a26.pdf

Only concerning piece is it looks like the quiescent spikes when you're within 1V of the output

![image](https://github.com/joric/nrfmicro/assets/852547/0f49eb74-c88e-469b-9b4e-5fe3628c4026)

I wonder if this is the same for the 3.3V one, batteries really live in that 1V difference.

Another interesting alternative: https://www.st.com/resource/en/datasheet/ld39130s.pdf

Probably the winner: https://www.richtek.com/assets/product_file/RT9080/DS9080-07.pdf

##### Misc

Looking at the graphs makes the xc6504 even more interesting though, seems like for 1-2 mA Bluetooth transmissions it could actually be as low as 1 uA working current, and the xc6504 is quite cheap on lcsc.

#### Crystal

There are two types of crystals on the board. The 32M crystal is mandatory (it runs MCU), the 32K external crystal is optional.

The 32K (32.768 kHz) external crystal (XTAL) can help running precompiled 3-rd party firmware and improve battery life (not much, the difference is just about 0.008 mA, so it's practically useless). Neither [[ZMK]] nor [[QMK]] use it by default. You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h`.

An external 32 kHz crystal will give lower average current consumption than using the RC oscillator, at the expense of cost and board space. There are primarily 3 reasons the current consumption is lower:

* The RC oscillator must be calibrated every 4 seconds to be accurate enough. Calibration normally takes about 17 ms, and requires the 16 MHz to be running, giving an average current consumption increase of about 6-7 µA.
* The receive window must be widened to account for the worse accuracy. Since the RC is 250 ppm, compared with typically 20-30 ppm for an external crystal, the radio must receive for a slightly longer time, giving an increase of 1-2 µA average
* The run current or the RC is 0.8 µA instead of 0.4 µA for a typical crystal.

In total, this gives 8-10 µA extra average current consumption. Depending on application, this may be enough to justify the cost and board space for a crystal.


##### 1610 Package

You can use small crystals in 1610 package, similar to 0603 (1610 is 1.6 x 1.0mm, 0603 is 1.55 x 0.85 mm). They can be soldered directly to the top of the Bluetooth module (polarity doesn't matter). Later revisions have dedicated footprint.

* https://www.aliexpress.com/item/33012635917.html (32.768 Khz crystal in 1610 package)

![crystal-inline](https://user-images.githubusercontent.com/852547/134743508-0c06049e-c1bd-49f3-bf06-f3230dc19d48.jpg)


##### 3215 package

It's possible to replace 1610 package with 3215 package on nRFMicro 1.4. It barely fits but it works.

![crystal-14](https://user-images.githubusercontent.com/852547/134743497-b9783663-207c-4a2a-a178-1a42fb44b8f2.jpg)

Got this crystal on JLCPCB, see [[PCBA]] article, part number https://jlcpcb.com/parts/componentSearch?searchTxt=C32346

![crystal-14-2](https://user-images.githubusercontent.com/852547/134743504-059d1844-075b-406f-a0e0-b41b6c2aa933.jpg)

##### Cylindrical package

There are larger 2*6mm crystals, you can also solder them directly to the module (just two pins - XL1/XL2, also no polarity, no capacitors, and no grounding needed). 

* https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061
* https://www.aliexpress.com/item/32833684573.html (32.768 Khz crystal in cylindrical 2*6 mm package)

![crystal-barrel](https://user-images.githubusercontent.com/852547/134743507-b926fc2f-4d73-4602-95e9-75cca30a6fb6.jpg)


##### Links

* https://devzone.nordicsemi.com/f/nordic-q-a/19/what-s-the-benefit-of-having-an-external-32-khz-crystal

### RGB

RGB is fully supported by [[ZMK]] now. 3.3V appears to be enough for all the 5V RGB LEDs. Video:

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

#### P-MOSFET-based switch for EXT_VCC

Some nRFMicros disable external VCC bus with a P-MOSFET. The 2M pull-down resistor keeps the switch open by default. There's a tradeoff in battery leak (I = 3.3V/2M = ~1.65 uA) vs mosfet opening time (t = 3nC/3.3V*2M = ~1800uS) for the 2M resistor.

You can keep LEDs turned off indefinitely and the keyboard matrix still works (it's connected to its own bus through the MCU). The GPIO state is [retained in deep sleep mode](https://devzone.nordicsemi.com/f/nordic-q-a/19942/gpio-state-during-deepest-sleep-mode) so it's possible to keep the High state on the power pin even during a deep sleep, preserving the battery.

TL;DR: this switch works in reverse, high level on the POWER_PIN sets low level on EXT_VCC.

![](https://i.imgur.com/x4iiw9G.jpg)

#### N-MOSFET-based switch for EXT_GND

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


#### LDO-based switch (EN pin)

Another possible solution is to use a single 3.3V or 5V LDO (Low Dropout Regulator) to control VCC output. There's EN pin on the regulator that enables output voltage at a logical High, so you get both regulated output and a trigger without pull-up resistors. The problem is to use it you would need a second LDO (or use an internal LDO if any) to power MCU separately.

You can use AP2112K-3.3-TRG1 in SOT-23-5 package, they cost just $6 for 100 pcs, or 6 cents a piece:

* https://www.aliexpress.com/item/32527338845.html (AP2112K-3.3, $6 for 100 pcs, marked 4A2D, probably XC6204)

#### Other methods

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

### Diodes

There are a few types of diodes (rectifying, switching, schottky, etc). Keyboard matrix is pretty robust and works with any type, except LEDs - their voltage drop is higher than a logical 1 (0.9V), also they have ~0.1mA reverse leakage that causes ghosting.

* **LEDs do not work as diodes in a keyboard matrix:** https://www.40percent.club/2016/07/diodes.html 
* **Schottky diodes leak 1000x more reverse current causing ghosting:** https://github.com/joric/nrfmicro/wiki/Archive#ghosting-issue

_According to the AtMega32U4 [datasheet](http://www.atmel.com/Images/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf), at a Vcc of 5volts, for a pin to read as low it must be below 0.9volts. The 4 rectifying diodes all pull the voltage down to below 0.9volts. The two LEDs do not._

BYV10-40 | 1N34A
---|---
![image](https://github.com/user-attachments/assets/07d84997-7a26-4457-878a-7705b7ddb0cd)|![image](https://github.com/user-attachments/assets/571ad913-5904-41bc-a106-d6c6a25a5497)

1N4148 | 1N4001
---|---
![image](https://github.com/user-attachments/assets/f26e5fbc-44e6-4714-baea-da08400bb604)|![image](https://github.com/user-attachments/assets/d97ce4b2-d927-4f1b-b857-9a545737333f)

Red LED | White LED
---|---
![image](https://github.com/user-attachments/assets/a13907a0-1519-4c50-be56-ae2190096ff7)|![image](https://github.com/user-attachments/assets/08c89a21-4f05-47b2-9a19-dd46a89a90cc)

For the voltage source selector, using 1N5819 (S4) Schottky diode is a solid choice, but not so much for the keyboard matrix.

At first glance, the 1N4148 (T4) has a higher forward voltage drop than the 1N5819, so more energy turns into heat during conduction. That means a bit more power loss overall (unlike resistors, diodes do not limit current).

However (and this is critical) the 1N5819 leaks ~1000x more reverse current (in the blocking direction) than the 1N4148 (1 mA vs. 1 uA). It's possible that it can be handled in firmware using columnar pull-ups, but it hasn't been tested yet.

_Did some very rough numbers,  I think with 10k keypresses a day, you’d expect a loss of about 0.263 mAh with the 1N4148 and 0.131 mAh with the 1N5819, just from the forward voltage drop (not considering reverse leakage). Depending on how scanning is handled, I’d estimate reverse leakage in the 0.2–0.5 mAh/day range in a worst-case scenario for the 1N5819._ ([ZMK Discord](https://discord.com/channels/719497620560543766/1157825408130101349/1370020440923312178))

So, if the diode is mostly conducting (the keyboard is active), the 1N5819 is more efficient. But if it spends most of its time reverse-biased (during standby), the 1N4148 may save battery. Significant leakage can also [cause ghosting](https://github.com/joric/nrfmicro/wiki/Archive#ghosting-issue). If you want to use Schottky diodes in a low-power design, consider ones with lower reverse leakage than the 1N5819, e.g. the BAT54 (< 1uA).

Related links:

* BAT54 specs: https://www.vishay.com/docs/86410/bat54_bat54a_bat54c_bat54s.pdf
* 1N5819 specs: https://www.st.com/resource/en/datasheet/1n5817.pdf
* 1N4148 specs: https://www.vishay.com/docs/81857/1n4148.pdf
* Ghosting issue: https://github.com/joric/nrfmicro/wiki/Archive#ghosting-issue
* Reddit: https://www.reddit.com/r/ErgoMechKeyboards/comments/1i9hmt5/choosing_diodes_1n4148_vs_1n5819/
* Reddit: https://www.reddit.com/r/MechanicalKeyboards/comments/6oyxqt/which_diodes_can_i_use_help/

### References

* http://www.smdmark.com (probably the best SMD codes lookup site, in Chinese, understands ABx notation)
* http://caxapa.ru/codebook another SMD codes search
* [Methods preventing reverse current in LDOs](https://e2e.ti.com/blogs_/b/powerhouse/archive/2018/07/25/ldo-basics-preventing-reverse-current-in-ldos)
* https://connectorbook.com/identification.html Connector identification chart

