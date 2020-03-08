Currently in the [PCBA](https://github.com/joric/nrfmicro/tree/PCBA) branch (in progress, doesn't work yet).

### TL;DR

Apparently [JLCPCB](https://jlcpcb.com) **doesn't have nRF52840**, and **doesn't have midmount USB-C** connector (they dont have ANY connectors, really, even MicroUSB ones), it's not in their working [inventory](https://jlcpcb.com/client/index.html#/parts/componentSearch?searchTxt=nrf).

JLCPCB only does surface mount parts within a tiny (less than 5% apparently) subset of [LCSC](https://lcsc.com) inventory. Only common and in-demand parts. JLC manages to hold a lightning-fast turnaround and dirt cheap price by limiting the parts subset and fully automating. It's for prototypes not production so you're expected to solder on missing parts. Benefit is dirt cheap assembly if you optimize for it (e.g. <$7 for 66% keyboard boards at QTY 5 pcs but you'd have to solder USB connectors yourself).

Response from JLC about missing parts:

_For the components that not in [JLCPCB library](https://jlcpcb.com/client/index.html#/parts/), I am sorry that we don't support to assemble them.
Maybe you can find replaceable parts in library, if there is no replaceable parts, eithter, then you only can make SMT order without the parts._

It's possible, however to source from LCSC and assemble with Elecrow or AllPCB (haven't contacted them yet).

## PCBA overview

Automated PCBA (Printed Circuit Board Assembly), is required for mass production. The goal is to get a Pro Micro-sized, cheap, single-sided low profile nRF52840 board with Li-Po charger and USB-C. 

PCBA can be done by either Elecrow, AllPCB, or JLCPCB (recently started selling PCBA). Uses single-sided design for the flatter profile (probably saves on PCB assembly, also note JLCPCB PCBA is yet limited to single side, green mask PCBs only, and minimum size is 20x20mm).

A quick overview of some PCB fabs by [ai03](https://discordapp.com/channels/546284306482462731/620457733979897857/672197712447537152):

* JLCPCB: Extremely cheap, extremely fast. Can do assembly of SMT parts within their inventory of less than 100 units in green mask only for dirt cheap. Very good choice for prototyping. Occasionally shoddy quality, so not the first pick for production runs.
* AllPCB: Pretty good as well for speed and price. Single sided alu is cheap if you want to make cheap case parts for sandwich boards, although the edge cuts on them can be a tad rough. Can be used for production runs as well, especially for unassembled boards.
* Elecrow: The go-to for assembled PCBs and production runs. Can source parts from just about anywhere, and also can do through-hole parts. Price is on the higher side, but scales well with volume. Nearly double the price of JLC for lower quantities, so not good for prototyping.

## Schematic

Schematic (see [PCBA](https://github.com/joric/nrfmicro/tree/PCBA) branch) is mostly taken from the [reference layouts](http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip) (ver 4 with high voltage mode, with the internal voltage regulator). I'm trying to use LCSC components only, so no prebuilt BT modules.

PCB antenna is taken from [nRF52840-Dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle) Altium HW files (still considering ceramic antenna). Probably will reuse tracerouting from there as well.

## Images

![](https://github.com/joric/nrfmicro/raw/PCBA/hardware/front.png)

![](https://github.com/joric/nrfmicro/raw/PCBA/hardware/back.png)

## JLCPCB

### Links

* https://jlcpcb.com/smt-assembly (JLCPCB SMT Assembly)
* https://youtu.be/GpR87cdEdZc (video about JLCPCB PCBA)
* https://jlcpcb.com/client/index.html#/parts (JLCPCB parts catalog, different from LCSC)

### Test build

* Green mask only (yuck), min size 20x20, Pro Micro is 33x18, had to add pieces on the sides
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

## PCBWay

* https://www.pcbway.com/pcb-assembly.html

Sourcing from LCSC and assembly in small batches would cost about $23 per board.

## Elecrow

* https://github.com/ai03-2725/Unified-Daughterboard (Elecrow example setup)

Not checked, it could be $100 at small batches but it scales maybe down to $15.

## Components

LCSC components only. Prices are for 10+ units. Most SMDs are 0201, large capacitors are 0402.

ID| LCSC PN | Price | Qt | Mfr.Part | Package |Description
---|---|--:|:-:|---|---|---
U1   |[C190794](https://lcsc.com/product-detail/Others_Nordic-Semicon_NRF52840-QIAA-R_Nordic-Semicon-NRF52840-QIAA-R_C190794.html)|$4.41|1|NRF52840-QIAA-R|AQFN-73|nRF52840
J1   |[C168688](https://lcsc.com/product-detail/USB-Connectors_Jing-Extension-of-the-Electronic-Co-C168688_C168688.html)|$0.31|1|USB-C SMD 16 pin|SMD|Midmount USB-C
Q1|[C461063](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMP2088LCP3-7_C461063.html)|$0.14|1|	DMP2088LCP3-7|X2-DSN1006-3|P Channel MOSFET
Q2|[C443826](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMN3110LCP3-7_C443826.html)|$0.14|1|DMN3110LCP3-7|X2-DSN1006-3|N Channel MOSFET
X1|[C341819](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Murata-Electronics-XRCGB32M000F2P10R0_C341819.html)|$0.14|1|XRCGB32M000|SMD-2016_4P|32MHz Resonator
X2|[C99009](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Seiko-Epson-FC-12M32-768KHZ7PF20PPM_C99009.html)|$0.15|1|7PF20PPM|SMD-2012_2P|32.768KHz Crystal

* Note that JLCPCB SMT only sources small part of LCSC and all the above is unavailable. You can however use JCSC to source components for PCBWay or Elecrow.
* You can also use look for MOSFETs in SOT-883 packages, e.g. LP0404N3T5G, they're pretty small.
* The cheapest nRF52840 probably sells at [Winsource](https://www.win-source.net/search?q=nrf52840) ($3.30 for 90+).
* Also check for nRF52840 at [Symmetry Electronics](https://www.semiconductorstore.com/) (starting from $3.49).
* Also the new nRF52833 came out and it looks to be super similar to nrf52840 in features with half the ram, half the flash, but a pretty cheap price ([$3.32](https://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=100419)). It also has bt 5.1 direction finding.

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