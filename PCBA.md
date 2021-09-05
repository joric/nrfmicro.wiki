PCBA (Printed Circuit Board Assembly), or SMT (Surface Mount Technology) assembly is required for mass production. The goal is to make a Pro Micro-sized, cheap, single-sided low profile nRF52840 board with Li-Po charger and USB-C. PCBA can be done by many fabs, the easiest to deal with are JLCPCB, Elecrow and PCBWay.

* **As of 2 May 2020 PCBA branch got too much attention and went closed source. Please make your own board.**
* It needs a quite a few iterations and months of time. Each iteration costed me around $50 (it's closer to $100 now).
* A great starting point would be nRF52832-based [BlueNano 2.0](https://github.com/jpconstantineau/NRF52-Board/tree/master/BlueNano/BlueNano%202.0) (naked chip version) or [Mikoto](https://github.com/zhiayang/mikoto) (nRF52840-based).

**Contents**
- [TL;DR](#tldr)
  * [nRFNano](#nrfnano)
  * [Mikoto](#mikoto)
  * [JLCPCB parts](#jlcpcb-parts)
- [Schematic](#schematic)
- [Manufacturers](#manufacturers)
  * [JLCPCB](#jlcpcb)
    + [Capabilities](#capabilities)
    + [nRF52840](#nrf52840)
    + [PCBs](#pcbs)
    + [Connectors](#connectors)
    + [Partial assembly](#partial-assembly)
    + [Links](#links)
    + [Example setup](#example-setup)
    + [Production files](#production-files)
  * [PCBWay](#pcbway)
  * [Elecrow](#elecrow)
- [Antenna design](#antenna-design)
  * [Clearance area](#clearance-area)
  * [Impedance matching trace](#impedance-matching-trace)
  * [VSS_PA Capacitor](#vss_pa-capacitor)
  * [SMA socket](#sma-socket)
  * [Alternative antennas](#alternative-antennas)
- [Components](#components)
  * [LCSC parts](#lcsc-parts)
  * [Other sources](#other-sources)
- [References](#references)

## TL;DR

The cheapest factory for now is JLCPCB. Board size is 20x20mm minimum so add tooling holes or panelize the board. They didn't solder USB connectors back then ([now they do](https://jlcpcb.com/parts/componentSearch?searchTxt=usb%20connector)) so I used card edge PCB connector (try green mask for 0.8mm PCBs). Use nRF52840 in AQFN-73 package and small parts in 0402 packages. Use reference schematic from Nordic (e.g. rev. 5) with PCB antenna from nRF52840 dongle. Minumum cost is about $34 for 2 pcs and about $5 a board in larger batches (mostly because of nRF52840). I've used HASL, 2-layer board with 0.15 tolerance and 0.6 mm vias, so no added cost.

### nRFNano

* 2021-01-28 This 1mm thick 2-layer HASL board was fully built by JLCPCB using JLCPCB website (no e-mail interaction at all).

#### Video

[![](http://img.youtube.com/vi/xmzxtMZCiEU/hqdefault.jpg)](https://youtu.be/xmzxtMZCiEU)

First revision failed. One of the boards heated up, I've tried to resolder MCU but it was dead. Maybe needs ENIG for precision. The other board worked but didn't have radio (probably because I missed N24 cap and VSS_PA grounding).

### Mikoto

Mikoto is a new ready to manufacture open-source PCBA alternative to nice!nano. See [[Alternatives#mikoto]].

* https://github.com/zhiayang/mikoto

You can't really buy Mikoto at the moment so it's not listed in the [[Alternatives]] article.

* 2021-06-08 zhiayang @ discord: [most things seem to work, including bluetooth but looks like the antenna needs tuning](https://discord.com/channels/675924128108118016/718847575234445453/851478675811205150).

It's a 4-layer 1.6mm board with ENIG plating (JLCPCB has a bunch of weird restrictions - no 0.8mm for 4L, and no ENIG for 2L 0.8mm) following reference config 4 with the high voltage mode. All elements are 0402 or bigger (though JLCPCB has a bunch of [0201](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=c270781) elements now). Costed about $80 for 2 pcs. The name is みこと in Hiragana, (Mikoto, it's a character from [Railgun](https://en.wikipedia.org/wiki/A_Certain_Scientific_Railgun)).

Midmount connector was soldered at home because JLCPCB didn't have those connectors (now they do, search for [C168688](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=C168688) or [C168689](https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=C168689) for 1.6 and 1.0 mm accordingly). 

**Upd:** It's open source now: https://github.com/zhiayang/mikoto looks like antenna is okay.

More pictures: [front](https://i.imgur.com/s041084.jpg), [back](https://i.imgur.com/DnyNBaR.jpg), [panel](https://i.imgur.com/pKoHsUx.jpg).

![image](https://user-images.githubusercontent.com/852547/121774374-a98ea780-cb9b-11eb-96a9-cf69da9a0604.png)

The panel looks like this:

![image](https://i.imgur.com/pKoHsUx.png)

**Upd.** version 5.1 uses nicenano 2.0 schematic. This one is assembled at home (issues with pin 1.11, [discord](https://discord.com/channels/675924128108118016/718847575234445453/877085971781406720)):

![unknown](https://user-images.githubusercontent.com/852547/129694613-58f0f746-6a64-4bea-babc-1ed0bc399bfb.png)

It still uses 0402 components, there are no 0201 parts, which is good. It's still 4-layer which is bad.

**Upd.** 2021-08-18 figures 1.11 was missing because of that (fixed now): 

![image](https://user-images.githubusercontent.com/852547/129979398-bf742383-a50c-4e24-a8f2-bb14777c01d9.png)

Sadly 5.x stopped provide production files for JLCPCB so you can revert to 4.7, or (better) add BOM to 5.x.

![image](https://user-images.githubusercontent.com/852547/129980210-589f7739-a8ba-45ba-b4a8-a1ecc502316f.png)

It uses the same battery management IC as nicenano 2.0, bq24075 (JLCPCB has it in the extended parts, it costs about $1/pcs):
https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=bq24075

Check out the reduced size heatsink pad for the nRF52840. This design allows for more vias for the internal pins. Very clever.

![image](https://user-images.githubusercontent.com/852547/130880425-b08f3c7a-07e5-458c-b76d-98f00a5a9778.png)


### JLCPCB parts

Note JLCPCB only solders their own components so you're limited to their inventory: https://jlcpcb.com/parts

Parts I used in my prototype (all parts are from basic inventory, except nRF52840 and 32Mhz resonator):

Comment | Designator | Footprint | LCSC Part #
-- | -- | -- | --
12pF Unpolarized capacitor | C1,C2,C3,C4 | C_0402_1005Metric | [C1547](https://jlcpcb.com/parts/componentSearch?searchTxt=C1547)
4.7uF Unpolarized capacitor | C5,C6,C7,C11 | C_0402_1005Metric | [C23733](https://jlcpcb.com/parts/componentSearch?searchTxt=C23733)
100nF Unpolarized capacitor | C8,C9,C12,C13 | C_0402_1005Metric | [C1525](https://jlcpcb.com/parts/componentSearch?searchTxt=C1525)
1uF Unpolarized capacitor | C14,C21 | C_0402_1005Metric | [C52923](https://jlcpcb.com/parts/componentSearch?searchTxt=C52923)
100pF Unpolarized capacitor | C16 | C_0402_1005Metric | [C1546](https://jlcpcb.com/parts/componentSearch?searchTxt=C1546)
1.5pF Unpolarized capacitor | C18 | C_0402_1005Metric | [C1552](https://jlcpcb.com/parts/componentSearch?searchTxt=C1552)
1pF Unpolarized capacitor | C19,C20 | C_0402_1005Metric | [C1550](https://jlcpcb.com/parts/componentSearch?searchTxt=C1550)
B5819W Schottky diode | D1 | D_SOD-123 | [C8598](https://jlcpcb.com/parts/componentSearch?searchTxt=C8598)
RED Light emitting diode | D2 | LED_0603_1608Metric | [C2286](https://jlcpcb.com/parts/componentSearch?searchTxt=C2286)
BLUE Light emitting diode | D3 | LED_0603_1608Metric | [C72041](https://jlcpcb.com/parts/componentSearch?searchTxt=C72041)
3.9 nH Inductor | L2 | L_0402_1005Metric | [C14033](https://jlcpcb.com/parts/componentSearch?searchTxt=C14033)
15nH Inductor | L3 | L_0402_1005Metric | [C27143](https://jlcpcb.com/parts/componentSearch?searchTxt=C27143)
10uH Inductor | L4 | L_0603_1608Metric | [C1035](https://jlcpcb.com/parts/componentSearch?searchTxt=C1035)
AO3401A P-MOSFET transistor | Q1,Q2 | SOT-23 | [C15127](https://jlcpcb.com/parts/componentSearch?searchTxt=C15127)
100k Resistor | R1 | R_0402_1005Metric | [C25741](https://jlcpcb.com/parts/componentSearch?searchTxt=C25741)
5.1k Resistor | R2,R3 | R_0402_1005Metric | [C25905](https://jlcpcb.com/parts/componentSearch?searchTxt=C25905)
10k Resistor | R4 | R_0402_1005Metric | [C17168](https://jlcpcb.com/parts/componentSearch?searchTxt=C17168)
1k Resistor | R5,R8 | R_0402_1005Metric | [C11702](https://jlcpcb.com/parts/componentSearch?searchTxt=C11702)
750k Resistor | R6 | R_0603_1608Metric | [C23240](https://jlcpcb.com/parts/componentSearch?searchTxt=C23240)
2M Resistor | R7,R9 | R_0603_1608Metric | [C22976](https://jlcpcb.com/parts/componentSearch?searchTxt=C22976)
0R Resistor | R10 | R_0402_1005Metric | [C17168](https://jlcpcb.com/parts/componentSearch?searchTxt=C17168)
nRF52840, AQFN-73 | U1 | Nordic_AQFN-73-1EP_7x7mm_P0.5mm | [C190794](https://jlcpcb.com/parts/componentSearch?searchTxt=C190794)
TP4054 Li-Ion/Li-Po controller | U2 | SOT-23-5 | [C32574](https://jlcpcb.com/parts/componentSearch?searchTxt=C32574)
XC6206P332MR 200mA LDO 6V to 3.3V | U3 | SOT-23-3 | [C5446](https://jlcpcb.com/parts/componentSearch?searchTxt=C5446)
32MHz Three pin crystal, GND on pin 2 | Y1 | Crystal_SMD_2016-4Pin_2.0x1.6mm | [C383840](https://jlcpcb.com/parts/componentSearch?searchTxt=C383840)
32.768kHz Two pin crystal | Y2 | Crystal_SMD_3215-2Pin_3.2x1.5mm | [C32346](https://jlcpcb.com/parts/componentSearch?searchTxt=C32346)

* You can replace mosfets with [SI2301CDS-T1-GE3](https://jlcpcb.com/parts/componentSearch?searchTxt=SI2301CDS-T1-GE3) or any SOT-23 P-MOSFET.

* There are no 2M and 806K resistors in 0402 packages in the basic inventory. You can either use 750K+2M in 0603 packages or 470K+1M in 0402 packages (I used 0603 packages where needed).

* The BlueMicro840 build managed to have only two parts from the extended catalog: AP2112K and 806K resistor in 0603 package (if you go from 0603 to 0402 you will need more extended parts).

* You can try replacing 806K resistor with 750K from the basic catalog, the error is 6.25% from the ideal 800K one, and ADC will be capped at about 3.93V instead of 4.2V. You can't go up to 1M, because of 40us ADC acquisition time, see [[Batteries]].

* It's probably possible to use 470K/1M divider using 0402 parts. The error would be about 15% (470K vs 400K) but considering voltage measurement isn't accurate anyway it'll do. You can also try 1M pull-down for the EXT_VCC mosfet.

* You can try replacing AP2112K with XC6220 (600 mA, QC 55uA vs 1A, QC 8uA so it's much better) from the extended catalog, looks like SOT25 and SOT-23-5 have precisely the same footprint (do not confuse with SOT-23-3 as in XC6206).

* You can replace AP2112 with XC6206 from the basic catalog if you CHANGE THE FOOTPRINT, because they are in different packages (SOT-23-5 vs SOT-23-3), if you ignore that, the pins don't line up. Also XC6206 is only 200 mA compared to 600 mA AP2112K so you won't be able to run per-key RGB LEDs. 

## Schematic

Schematic is mostly taken from the [reference layouts](http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip) (I used ver. 5 with 3.3V external power, ver. 4 with High Voltage mode has SWD issues because of 1.8V core). I'm trying to use LCSC components only, so no prebuilt BT modules. PCB antenna is taken from [nRF52840-Dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle) Altium HW files.

I used rev. 5 with DCDC mode (not the high voltage mode, so no VDDH supply), because power consumption is like double without DCDC, and e73 uses it, see https://devzone.nordicsemi.com/nordic/power/w/opp/2/online-power-profiler-for-ble.

## Manufacturers

### JLCPCB

TL;DR: JLCPCB SMT assembly can't do much. Super limited inventory that you can't expand, so partial assembly only.

#### Capabilities

Considering sticking to the 2-layer board, minimum specifications are 0.127mm traces with 0.127 spacing. JLCPCB is a cheap fab house, and I wouldn't push the limits unless I need to, so I prefer using 0.15mm traces and 0.15mm spacing. Regarding vias, absolute minimum via size for the 2-layer board is 0.6 mm with 0.3mm via drill.

* https://jlcpcb.com/capabilities/Capabilities

#### nRF52840

* 2021-08-19: There's a new R7 packaged nRF58240, part code C1851953 on lcsc (and surprisingly also on jlc) that's nrf52840 but cheaper. $7 per chip at quantities of 1-9. QIAA-R and QIAA-R7 are supposedly only packaging differences so idk what's going on here: https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=nrf52840 **upd.** This is referring to what kind of container the devices will be delivered in, 13" reel, 7" reel or tray, https://devzone.nordicsemi.com/f/nordic-q-a/33499/nordic-nrf52840-qiaa-r-or-r7 so they're the same just cheaper

![image](https://user-images.githubusercontent.com/852547/129977833-44e28a7c-90d8-49cc-8b8e-a424edbae51d.png)


* 5 Dec. 2020: they got [nRF52840 MCUs](https://jlcpcb.com/parts/componentSearch?searchTxt=nrf52840) in their extended inventory:

![screenshot](https://i.imgur.com/QeKrbbz.jpg)

* 10 Dec. 2020: nRF52840 REMOVED.
* 11 Dec. 2020: nRF52840 ADDED back.
* 19 Dec. 2020: they got [e73 nR52840 modules](https://jlcpcb.com/parts/componentSearch?searchTxt=e73) in their extended inventory (mostly out of stock):

![screenshot](https://i.imgur.com/DqF7uJ4.jpg)

* 24 Apr. 2021, naked [nRF52840](https://jlcpcb.com/parts/componentSearch?searchTxt=nrf52840) started to cost crazy expensive due to shortage, $7 for small batches, $29 for 2 pcs.

NRF52840-QIAA-R, 5 Dec 2020, JLCPCB | NRF52840-QIAA-R, 24 Apr 2021, JLCPCB
---|---
![image](https://user-images.githubusercontent.com/852547/117526586-a2460e00-afdf-11eb-893e-c54994727ec9.png) | ![image](https://user-images.githubusercontent.com/852547/117526501-04eada00-afdf-11eb-8156-60e5c66c66ef.png)

* 6 Jul 2021, they cost $9.55 now and almost out of stock https://jlcpcb.com/parts/componentSearch?searchTxt=nrf52840

![image](https://user-images.githubusercontent.com/852547/124613825-14768a00-de8d-11eb-8d80-516e0adc5f1a.png)

Note nRF52840 doesn't need in-pad-vias, just can short a few pads to route out reset, etc. (see [nRF52840 dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle)). I've managed to do that with 0.15 tracks, 0.15 spacing, 0.6 vias and 0.3 via drills.

You can route all the pins if you cut out the rectangle in the middle. it does nothing aside from heat dissipation, you can trim it substantially (don't forget to put 4x4 grid of ground vias to this polygon for better shielding/thermal mass).

![](https://i.imgur.com/OLN6TWY.png)

More about aQFN-73 and its problems here (TL;DR some fabs, e.g. PCBWay require ENIG instead of HASL for those chips):

* https://devzone.nordicsemi.com/f/nordic-q-a/49268/issue-for-smt-smd-aqfn-package

![](https://devzone.nordicsemi.com/resized-image/__size/640x480/__key/support-attachments/beef5d1b77644c448dabff31668f3a47-9b531049b9ea46178f0071f23c209b13/pastedimage1562114011660v1.png)

* [Circuit Board Guidelines for aQFN Package](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fnan_040%2FAPP%2Fnan_040%2Fnan40_intro.html&resultof=%22%61%71%66%6e%22%20)
* [There are no balls on the pins of the aQFN package, meaning it is more a LGA style than BGA style](https://devzone.nordicsemi.com/f/nordic-q-a/53025/aqfn73-footprint)

#### PCBs

* Nov. 2020: they started assembling boards with [black mask](https://jlcpcb.com/smt-assembly), only green boards were available back then:

![screenshot-pcbs](https://i.imgur.com/XHafAoW.png)

There's also a problem with 20x20 mm min size limitation (pro micro is 18 mm wide). You can try adding tooling holes, grouping two boards into one with mouse bites or use inhouse panelization by JLCPCB (see video about small boards): https://youtu.be/GpR87cdEdZc

[![20x20 mm panelization](https://i.imgur.com/dhUlb6v.jpg)](https://youtu.be/GpR87cdEdZc)
#### Connectors

* 2021-06-08: JLCPCB got midmount 14-pin connector C168689 https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=c168689

It's very similar to C168688, I think footrpints are compatible. This one is for 1.0 mm PCBs only.

![image](https://user-images.githubusercontent.com/852547/121139338-14657900-c852-11eb-8bd9-db8e844dc5be.png)

* They also have real C168688 now https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=C168688

![image](https://user-images.githubusercontent.com/852547/121140438-4aefc380-c853-11eb-982e-adaf8dc133e0.png)


There were no connectors in the JLCPCB inventory. You could've tried PCB USB-C connectors library to make complete boards.

* https://www.40percent.club/2020/08/gherkin-express.html
* https://github.com/Pinuct/Eagle_PCB_USB_connectors
* https://www.snapeda.com/parts/add (eagle converter)

PCB connectors will work with 0.8 mm PCBs only (preferably even 0.7-0.6 mm). JLCPCB SMT only allowed >=1.0mm.

While 0.8mm is not ideal (0.7mm is better) it still works with standard USB-C connectors. 1.0 mm barely fits.

* See [USB Type-C Specification Release 1.2.pdf](https://github.com/Pinuct/Eagle_PCB_USB_connectors/blob/master/micro%20USB%20type%20c/USB%20Type-C%20Specification%20Release%201.2.pdf), page 46:

![0.8mm opening](https://i.imgur.com/wIhDuHV.png)

USB-C leaf should be 0.70mm +/- 0.05 mm but 0.8mm is totally fine (I even managed to use 1.0mm PCBs).

![usb-c leaf](https://user-images.githubusercontent.com/852547/119773659-65807f00-beda-11eb-8428-c80f4541f1dd.png)


* 10 Dec. 2020: they DON'T do 0.8 mm PCBs, only "1.0/1.2/1.6mm thickness and 1oz copper" so no PCB connectors.
* 12 Dec. 2020: got official reply about 0.8 mm pcbs from JLCPCB support _Very sorry that we don't support 0.8mm PCB assembly at present. Since very few customer need this 0.8mm option, if we open it, there is no enough orders for panel production, it will cause very big production cost, so, we don't support 0.8mm assembly now, please kindly understand._
* 5 Jan. 2021: it's possible to order 0.8 mm PCBs for SMT assembly, green mask only (at least [order form](https://jlcpcb.com/order) allows it).
* 24 May 2021: they officially support green 0.8 mm PCBs now, see https://cart.jlcpcb.com/quote:

![image](https://user-images.githubusercontent.com/852547/119344758-77330e00-bcb1-11eb-8063-67822a2c0785.png)


You can also try combining footprints so you can just break the middle leaf off and solder midmount connector:

![nrfmicro with pcb usb-c](https://i.imgur.com/3nS01QB.jpg)

See [Eagle USB-C library](https://github.com/Pinuct/Eagle_PCB_USB_connectors).

* 2020-02-02 JLCPCB added [USB connectors](https://jlcpcb.com/parts/componentSearch?searchTxt=usb%20type-c) to their library. Currently top mount only.

![](https://i.imgur.com/PD1Gkze.png)

* 17 Apr. 2021: they got USB-C midmount connectors (TYPE-C-31-M-27): https://jlcpcb.com/parts/componentSearch?isSearch=true&searchTxt=TYPE-C-31-M-27 But they are 24-pin, not 12 so much harder to route on a small board.

![](https://i.imgur.com/9bk9SpL.png)

It needs 1.6 mm PCB and it looks like this, it's not quite the 12-pin type I use, at all:

![image](https://user-images.githubusercontent.com/852547/116486520-47a60700-a8a7-11eb-8fb5-ecb240531ad4.png)

#### Partial assembly

When asked for missing parts, JLCPCB answers:

**"For the components that not in JLCPCB library, I am sorry that we don't support to assemble them.
Maybe you can find replaceable parts in library, if there is no replaceable parts, eithter, then you only can make SMT order without the parts."**

JLCPCB only does surface mount parts within a [tiny subset](https://jlcpcb.com/parts) of [LCSC](https://lcsc.com) (only common and in-demand parts), they manage to hold fast turnaround and dirt cheap price by limiting the parts subset, but it's mostly for prototypes (not production) and you're expected to solder on missing parts. Benefit is dirt cheap assembly if you optimize for it but you'd have to solder missing parts yourself.

* https://jlcpcb.com/parts

As to date there was only 689 Basic components in the [JLCPCB library](https://jlcpcb.com/parts), their extended catalog (items marked as "Extended Part") is pretty expensive ($3 per every name) and also very limited.

See BlueMicro840 setup for JLCPCB (use BlueMicro840.csv and BlueMicro840-all-pos.csv as BOM and CPL).

* https://github.com/jpconstantineau/NRF52-Board/tree/master/BlueMicro840 (repository)
* https://store.jpconstantineau.com/#/group/bluemicro (prebuilt boards store)

Bluemicro840 is double sided, one side is for SMT assembly the second is for module and connector (this is BlueMicro840 VDDH version 0.3 on the picture,
but BlueMicro840 v1.x is about the same).

![](https://store.jpconstantineau.com/img/BlueMicro840V0.3VDDH.PNG)

**30 preassembled boards (except USB-C and E73 module) will cost about $54.95 plus shipping (E73 modules and top-mount USB-C from aliexpress will cost another $150 for 30 pcs)**

This is for 30 pcs, including PCB cost, parts and assembly:

![bluemicro840 order](https://i.imgur.com/nrEqvNP.jpg)

#### Links

* https://jlcpcb.com/smt-assembly (JLCPCB SMT Assembly)
* https://youtu.be/GpR87cdEdZc (video about an example JLCPCB PCBA setup)
* https://jlcpcb.com/parts (JLCPCB parts catalog, different from LCSC)
* https://lcsc.com - LCSC inventory (thousands of parts, but unavailable for JLCPCB SMT)

#### Example setup

* Green and black mask only, min size 20x20, Pro Micro is 33x18, had to add pieces on the sides
* They need "tooling holes" (managed to locate them outside of the board extended up to 20x20)
* No 0201 components at all, neither in Basic nor in Extended catalog, everything should be 0402+
* Mosfets are SOT23-5 only, no smaller ones
* Chargers are sot23-5 only, TP4054 is basic (not sure if suitable), mcp73871 is extended
* No nRF52840 (even nRF52832 that I cannot use is in extended catalog and out of stock)

Extended parts (EVERY extended part adds $3 to the total price of the SMT assembly):

* 4M resistor only in Extended, 4.7M is basic and 0603 only, 5.1M is extended, all 0402
* 820pF is only extended, 1nF is basic, 12pF is 0402 only, no 0.8pF, only 1pF.
* 0.5 pf is extended (1pF is basic), 32Mhz resonator is extended ONLY

Screenshot (pricing is for 5 assembled boards total, no shipping included):

![](https://i.imgur.com/lkJr1Gl.jpg)

The above setup is not working, saved for history only.

#### Production files

Along with the gerbers you also need bill of materials (BOM) and a component placement list (CPL). I'm using KiCad scripts, but you still need to check for the proper rotation (JLCPCB rotation doesn't always match KiCad, i.e. nRF52840 may be rotated 90):

*  https://github.com/wokwi/kicad-jlcpcb-bom-plugin

##### BOM file example

Bill of materials, see "File" - "Fabrication Outputs" - "BOM file..." in Pcbnew (Kicad).

```
Comment,Designator,Footprint
"12pF","C1,C2","0201_C"
"0.8pF","C3","0201_C"
"0.5pF","C4","0201_C"
...
```

##### CPL file example

Component placement list, "File" - "Fabrication Outputs" - "Footprint position (pos) file..." in Pcbnew.

```
Designator,MidX,MidY,Layer,Rotation
C1,30.212,-44.708,top,180
C2,30.4,-40.644,top,0
C3,25.955,-42.676,top,0
...
```

### PCBWay

* https://www.pcbway.com/assembly-capabilities.html

Sourcing from LCSC and assembly in small batches would cost about $23 per board at 5 pcs. Assembly cost scales really well from there: PCBs and assembly cost $4 at 100 pcs, $2.3 at 200 pcs, $1.13 at 1000pcs. The most expensive part is parts cost, especially nRF52840 ($3.50 on average), so completed boards cost maybe $6-$8 total in large batches. You can also get components from other suppliers, see Consigned/kitted, Turn-key and Partial Turn-key/Combo options.

### Elecrow

* https://github.com/ai03-2725/Unified-Daughterboard (Elecrow example setup)

Not checked, it could be $100 at small batches but it scales maybe down to $15 (can't really compete with PCBWay until getting into the 1000s). From June 1st 2020, they offer a 20%-50% discount for the PCB assembly cost.



## Antenna design

If you're designing a PCB antenna this is your bible (please read):

* [AN91445 - Antenna Design and RF Layout Guidelines](https://www.cypress.com/file/136236/download)

Basic commandments:

1. Remember the keepout area, to keep it holy.
2. Honour thy 50 Ohm impedance matching trace.
3. Thou shalt place components directly on the impedance matching trace with no stubs.
4. Thou shalt keep VSS_PA capacitor separate from the common ground plane.
5. Thou shalt have vias for every ground pin of the remaining capacitors of the RF block.

### Clearance area

Antennas usually want unobstructed sides but we can't just provide that for the Pro Micro footprint.
Luckily the antenna is omnidirectional, but the Pro Micro headers sure mess it up.

See https://devzone.nordicsemi.com/f/nordic-q-a/38418/nrf52840-dongle-antenna-characteristics:

![](https://devzone.nordicsemi.com/resized-image/__size/570x640/__key/communityserver-discussions-components-files/4/Radiation.png)

### Impedance matching trace

Tracks on the PCB for the PCB antennas (and even chip antennas) should be carefully calculated and checked before putting in production. Ceramic antennas (chip antennas) are usually worse - they're smaller, have lower db than PCB antennas and have the same strict clearance requirements.

RF circuit usually includes 0 ohms resistor that can be changed later, the 50 ohms impedance matching trace (important!) and a capacitor before exiting the GND plane area (top and bottom GND planes should be really well connected with vias, add more GND vias, especially under the MCU, every capacitor need a separate via near the ground pin).

Impedance matching trace from nice!nano 1.0:

![](https://i.imgur.com/ALIQ7KT.jpg)

There's a PCB calculator built in the Kicad launcher:

![](https://i.imgur.com/vZjj8Zk.jpg)

Apparently the 50 ohm track should be 1mm wide with 0.2 mm gap, length doesn't really matter much.

Alternatives:

* AppCad: http://www.hp.woodshot.com (see "Coplanar Waveguide" for the 50 ohms track)
* Saturn PCB design: https://saturnpcb.com/pcb_toolkit ("Conductor Impedance", haven't used)

See Nordic USB dongle schematic (N.C. means Not Connected, this part is optional for tuning):

![](https://i.imgur.com/zW5jFSZ.jpg)

PCB (from the Nordic USB dongle schematic):

![](https://i.imgur.com/r1RH1gQ.jpg)

You can download PDFs and Altium design files here (use [altium2kicad](https://github.com/thesourcerer8/altium2kicad) for conversion):

* https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle/Download

Impedance matching trace and antenna example (from the Nordic Dongle altium files):

![](https://i.imgur.com/UHU6Qmm.jpg)

* https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle/Download

### VSS_PA Capacitor

Note **the C3 capacitor should be connected separately from the common ground** to enable harmonic filtering, use keepout area to keep it off the common GND plane.

![](https://i.imgur.com/1jE5SVE.png)

I don't know how that matters, but it is somehow important. Note it STILL CONNECTED to the ground plane from the other side:

![](https://i.imgur.com/nNsj1Tu.png)

See nRF52840 datasheet, page 542:

* https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.0.pdf

![](https://i.imgur.com/q0tQ1vW.jpg)

It would seem you'd have to go beyond 0.15 tolerance to layout the RF block properly. I tried to connect C3 via ground plane but apparently it might not work. Figures it could be routed with 0.15 tracks, 0.15 spacing if you move side pins just 0.00625 mm apart:

![](https://i.imgur.com/SzqgTWN.jpg)

### SMA socket

SMA socket placement example (from the Nordic DC):

![](https://i.imgur.com/we8FpCS.jpg)

Note the SMA connector on the picture (MM8130-2600) has a built in switch that disconnects the PCB antenna when the external antenna is plugged in. Closeup:

![](https://i.imgur.com/H8DehCx.jpg)

DK uses a straight monopole antenna instead of the meander one, more info:

* https://infocenter.nordicsemi.com/pdf/nwp_008.pdf (printed monopole antennas)

### Alternative antennas

* BlueNano (832 chip) antenna is based on the TI Aplication note 43 (it's similar to the nordic one but has a clear grounding point): http://www.ti.com/lit/an/swra117d/swra117d.pdf

* Another similar project, TinyPICO (https://www.tinypico.com) uses 3D antenna (proant 440). It's absurdly large but has 75% efficiency (PCB antennas barely do 50%, ceramic antennas are even worse).

![](https://i.imgur.com/TCwSZI0.jpg)

## Components

### LCSC parts

JLCPCB SMT uses their own inventory (NOT LCSC), so the absolute majority of LCSC catalog is unavailable for JLCPCB soldering. It's possible, however to use Elecrow or PCBWay SMT soldering services and source parts from LCSC.

Example LCSC components for PCBWay sourcing. Prices are for 10+ units. Most SMDs are 0201, large capacitors are 0402:

ID| LCSC PN | Price | Qt | Mfr.Part | Package |Description
---|---|--:|:-:|---|---|---
U1   |[C190794](https://lcsc.com/product-detail/Others_Nordic-Semicon_NRF52840-QIAA-R_Nordic-Semicon-NRF52840-QIAA-R_C190794.html)|$4.41|1|NRF52840-QIAA-R|AQFN-73|nRF52840
J1   |[C168688](https://lcsc.com/product-detail/USB-Connectors_Jing-Extension-of-the-Electronic-Co-C168688_C168688.html)|$0.31|1|USB-C SMD 16 pin|SMD|Midmount USB-C
Q1|[C461063](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMP2088LCP3-7_C461063.html)|$0.14|1|	DMP2088LCP3-7|X2-DSN1006-3|P Channel MOSFET
Q2|[C443826](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMN3110LCP3-7_C443826.html)|$0.14|1|DMN3110LCP3-7|X2-DSN1006-3|N Channel MOSFET
D1|[C478156](https://lcsc.com/product-detail/Schottky-Barrier-Diodes-SBD_Nexperia-PMEG4010ESBYL_C478156.html)|$0.14|1|PMEG4010ESB|DSN1006-2|Schottky diode
X1|[C341819](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Murata-Electronics-XRCGB32M000F2P10R0_C341819.html)|$0.14|1|XRCGB32M000|SMD-2016_4P|32MHz Resonator
X2|[C99009](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Seiko-Epson-FC-12M32-768KHZ7PF20PPM_C99009.html)|$0.15|1|7PF20PPM|SMD-2012_2P|32.768KHz Crystal

* You can also use look for MOSFETs in SOT-883 packages, e.g. LP0404N3T5G, they're pretty small.
* Also, add a fuse protection, maybe (the board is pretty much out of free space already).

### Other sources

* [Symmetry Electronics](https://www.semiconductorstore.com/) has nRF52840-QIAA in stock (starting from $3.49).

* Also the new nRF52833 came out and it looks to be super similar to nrf52840 in features with half the ram, half the flash, but a pretty cheap price ([$3.32](https://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=100419)). It also has Bluetooth 5.2 direction finding.

* nRF52840 QIAA costed just [14.80 CNY](https://item.taobao.com/item.htm?spm=a230r.1.14.21.30774d67iUBCOF&id=614923409464) (~ $2.07) on Taobao.

* Alibaba.com (kinda like taobao for suppliers) do have some of these for fairly reasonable prices. But the downside is you gotta message/chat with them for a quote (larger suppliers are more responsive from my experience).

* Alibaba sells E73s for $4.56 (100-499 pcs): https://www.alibaba.com/product-detail/small-size-integrated-ARM-MCU-wireless_62096319088.html

* Alibaba also sells NRF52480 (I'm assuming highest price would be around $2.86, although it doesn't get much better until you get into the 10000s): https://www.alibaba.com/product-detail/-Bluetooth-Module-NRF52840_62403034094.html

![](https://i.imgur.com/sjwdVlQ.jpg)

* Winsource quoted nRF52840-QIAA-R $2.65 for 19+ pcs, but I haven't checked the reliability of this source: https://www.win-source.net/search?q=nrf52840


## References

* https://jlcpcb.com/smt-assembly
* https://jlcpcb.com/client/index.html#/parts/
* https://github.com/ai03-2725/Unified-Daughterboard
* https://github.com/jpconstantineau/NRF52-Board/
* http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip
* https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle
* https://devzone.nordicsemi.com/f/nordic-q-a/38418/nrf52840-dongle-antenna-characteristics
* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52
* https://devzone.nordicsemi.com/f/nordic-q-a/16589/nrf52-output-impedance-clarification