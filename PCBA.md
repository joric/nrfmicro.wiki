PCBA (Printed Circuit Board Assembly), or SMT (Surface Mount Technology) assembly is required for mass production. The goal is to make a Pro Micro-sized, cheap, single-sided low profile nRF52840 board with Li-Po charger and USB-C. PCBA can be done by either Elecrow, PCBWay or JLCPCB (recently started selling PCBA). Current best choice is [PCBWay](https://www.pcbway.com/pcb-assembly.html), JLCPCB can't do shit with their limited inventory.

* There's a working board that's currently in IC stage, see Nice!nano in the [[Alternatives]] article.

* Also check out nRF52832-QFAA-R based [BlueNano](https://github.com/jpconstantineau/NRF52-Board/tree/master/BlueNano) board  (made entirely in Kicad) by [jpconstantineau](https://github.com/jpconstantineau), this is a great starting point. The latest tested version at the moment was [BlueNano 2.0](https://github.com/jpconstantineau/NRF52-Board/tree/master/BlueNano/BlueNano%202.0) ([picture](https://imgur.com/gallery/Yr4n42w)).

## Repository

The project is currently in the pcba branch (in progress, not tested yet):

* https://github.com/joric/nrfmicro/tree/pcba

If you want to modify the board (add or remove tooling holes, etc.) remember it was done with 0.15 mm trace, 0.15 mm spacing and 0.6mm vias to use default (non-premium) manufacturing process.

The charging circuit is currently uses the same concept as nRFMicro 1.2, both PROG and STAT pins are wired directly to GPIO pins, so you'd need either to set STAT to internal 10K pull-down (MCP73831) or set PROG to logical 1 (MCP73811). This is done because you have to disable the charger to measure the actual battery voltage (though maybe not really, got to read about CC phase).

### TODO

* Optimize for the cost price (use the cheapest nRF52840 from Alibaba, TP4054 chargers)
* Make sure RF antenna is working (check GND planes and impedance matching trace)
* Add more GPIOs with the same 0.15/0.15 spacing (maybe try deleting/moving AQFN-73 pads)
* Thicker traces for VBUS and power lines, matching differential pairs, etc.

### Pictures

Current PCBA pictures (from the [pcba](https://github.com/joric/nrfmicro/tree/pcba) branch):

front | back
---|---
![](https://github.com/joric/nrfmicro/raw/pcba/hardware/plot/nrfmicro-Front.png)|![](https://github.com/joric/nrfmicro/raw/pcba/hardware/plot/nrfmicro-Back.png)

### Components

Example LCSC components. Prices are for 10+ units. Most SMDs are 0201, large capacitors are 0402.

ID| LCSC PN | Price | Qt | Mfr.Part | Package |Description
---|---|--:|:-:|---|---|---
U1   |[C190794](https://lcsc.com/product-detail/Others_Nordic-Semicon_NRF52840-QIAA-R_Nordic-Semicon-NRF52840-QIAA-R_C190794.html)|$4.41|1|NRF52840-QIAA-R|AQFN-73|nRF52840
J1   |[C168688](https://lcsc.com/product-detail/USB-Connectors_Jing-Extension-of-the-Electronic-Co-C168688_C168688.html)|$0.31|1|USB-C SMD 16 pin|SMD|Midmount USB-C
Q1|[C461063](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMP2088LCP3-7_C461063.html)|$0.14|1|	DMP2088LCP3-7|X2-DSN1006-3|P Channel MOSFET
Q2|[C443826](https://lcsc.com/product-detail/MOSFET_Diodes-Incorporated-DMN3110LCP3-7_C443826.html)|$0.14|1|DMN3110LCP3-7|X2-DSN1006-3|N Channel MOSFET
X1|[C341819](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Murata-Electronics-XRCGB32M000F2P10R0_C341819.html)|$0.14|1|XRCGB32M000|SMD-2016_4P|32MHz Resonator
X2|[C99009](https://lcsc.com/product-detail/SMD-Crystal-Resonators_Seiko-Epson-FC-12M32-768KHZ7PF20PPM_C99009.html)|$0.15|1|7PF20PPM|SMD-2012_2P|32.768KHz Crystal

* Note that JLCPCB SMT only sources small part of LCSC and all the above is unavailable. It's possible, however to source from LCSC and use Elecrow/PCBWay SMT.
* You can also use look for MOSFETs in SOT-883 packages, e.g. LP0404N3T5G, they're pretty small.
* One of the cheapest nRF52840 is at [Winsource](https://www.win-source.net/search?q=nrf52840) ($3.30 for 90+).
* Also check for nRF52840 at the [Symmetry Electronics](https://www.semiconductorstore.com/) (starting from $3.49).
* Also the new nRF52833 came out and it looks to be super similar to nrf52840 in features with half the ram, half the flash, but a pretty cheap price ([$3.32](https://www.semiconductorstore.com/cart/pc/viewPrd.asp?idproduct=100419)). It also has bt 5.1 direction finding.
* Also nRF52840 QIAA costed just [14.80 CNY](https://item.taobao.com/item.htm?spm=a230r.1.14.21.30774d67iUBCOF&id=614923409464) (~ $2.07) on Taobao.

Alibaba.com (kinda like taobao for suppliers) do have some of these for fairly reasonable prices. But the downside is you gotta message/chat with them for a quote (larger suppliers are more responsive from my experience):

E73s ($4.56 for 100-499 pcs): https://www.alibaba.com/product-detail/small-size-integrated-ARM-MCU-wireless_62096319088.html

NRF52480 (I'm assuming highest price would be around $2.86): https://www.alibaba.com/product-detail/-Bluetooth-Module-NRF52840_62403034094.html

### Fabrication files

Along with the gerbers you also need bill of materials (BOM) and a component placement list (CPL):

#### BOM file example

Bill of materials, see "File" - "Fabrication Outputs" - "BOM file..." in Pcbnew (Kicad).

```
Comment,Designator,Footprint
"12pF","C1,C2","0201_C"
"0.8pF","C3","0201_C"
"0.5pF","C4","0201_C"
...
```

#### CPL file example

Component placement list, "File" - "Fabrication Outputs" - "Footprint position (pos) file..." in Pcbnew.

```
Designator,MidX,MidY,Layer,Rotation
C1,30.212,-44.708,top,180
C2,30.4,-40.644,top,0
C3,25.955,-42.676,top,0
...
```

## Manufacturers

### JLCPCB

**As for now JLCPCB won't work, it doesn't have nRF52840 and USB connectors in their inventory.**

Response from JLC about missing parts:

_For the components that not in JLCPCB library, I am sorry that we don't support to assemble them.
Maybe you can find replaceable parts in library, if there is no replaceable parts, eithter, then you only can make SMT order without the parts._

JLCPCB only does surface mount parts within a [tiny subset](https://jlcpcb.com/parts) of [LCSC](https://lcsc.com) (only common and in-demand parts), they manage to hold fast turnaround and dirt cheap price by limiting the parts subset, but it's mostly for prototypes (not production) and you're expected to solder on missing parts. Benefit is dirt cheap assembly if you optimize for it but you'd have to solder USB connectors yourself.

As to date there was only 689 Basic components in the [JLCPCB library](https://jlcpcb.com/parts), their extended catalog (items marked as "Extended Part") is pretty expensive ($3 per every name) and also very limited.

* https://jlcpcb.com/smt-assembly (JLCPCB SMT Assembly)
* https://youtu.be/GpR87cdEdZc (video about an example JLCPCB PCBA setup)
* https://jlcpcb.com/parts (JLCPCB parts catalog, different from LCSC)
* https://lcsc.com - LCSC inventory (thousands of parts, but unavailable for JLCPCB SMT)

#### JLCPCB setup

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

The above setup is not working, saved for history only.

### PCBWay

* https://www.pcbway.com/pcb-assembly.html

Sourcing from LCSC and assembly in small batches would cost about $23 per board at 5 pcs. Assembly cost scales really well from there: PCBs and assembly cost $4 at 100 pcs, $2.3 at 200 pcs, $1.13 at 1000pcs. The most expensive part is parts cost, something like $8-$10 including nRF52840.

They also get components from other suppliers, see [Consigned/kitted, Turn-key and Partial Turn-key/Combo](https://www.pcbway.com/assembly-capabilities.html) options.

### Elecrow

* https://github.com/ai03-2725/Unified-Daughterboard (Elecrow example setup)

Not checked, it could be $100 at small batches but it scales maybe down to $15 (can't really compete with PCBWay until getting into the 1000s).

## Schematic

Schematic (see [pcba](https://github.com/joric/nrfmicro/tree/pcba) branch) is mostly taken from the [reference layouts](http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip) (ver 4 with high voltage mode, with the internal voltage regulator). I'm trying to use LCSC components only, so no prebuilt BT modules. PCB antenna is taken from [nRF52840-Dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle) Altium HW files.

### RF antennas

Tracks on the PCB for the PCB antennas (and even chip antennas) should be carefully calculated and checked before putting in production. Ceramic antennas (chip antennas) are usually worse - they're smaller, have lower db than PCB antennas and have the same strict clearance requirements.

RF circuit usually includes 0 ohms resistor that can be changed later, the 50 ohms impedance matching trace (important!) and a capacitor before exiting the GND plane area (top and bottom GND planes should be really well connected with vias, add more GND vias, especially under the MCU).

Impedance matching trace calculators:

* AppCad: http://www.hp.woodshot.com (see "Coplanar Waveguide" for the 50 ohms track)
* Saturn PCB design: https://saturnpcb.com/pcb_toolkit ("Conductor Impedance", haven't used)

There's also a PCB calculator built in the Kicad launcher:

![](https://i.imgur.com/vZjj8Zk.jpg)

Apparently the 50 ohm track should be 1mm wide with 0.2 mm gap, length doesn't really matter much.

See Nordic USB dongle schematic (N.C. means Not Connected, this part is optional for tuning):

![](https://i.imgur.com/zW5jFSZ.jpg)

PCB (from the Nordic USB dongle schematic):

![](https://i.imgur.com/r1RH1gQ.jpg)

You can download PDFs and Altium design files here (use [altium2kicad](https://github.com/thesourcerer8/altium2kicad) for conversion):

* https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle/Download

Those antennas usually want unobstructed sides but we can't just provide that for the Pro Micro footprint.
Luckily the antenna is omnidirectional, but the Pro Micro headers sure mess it up.

See https://devzone.nordicsemi.com/f/nordic-q-a/38418/nrf52840-dongle-antenna-characteristics:

![](https://devzone.nordicsemi.com/resized-image/__size/570x640/__key/communityserver-discussions-components-files/4/Radiation.png)

Impedance matching trace and antenna example (from the Nordic Dongle altium files):

![](https://i.imgur.com/UHU6Qmm.jpg)

* https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle/Download

Impedance matching trace and antenna example from Nice!nano 1.0:

![](https://i.imgur.com/kEifkQk.jpg)

Note the C3 capacitor should be connected separately to enable harmonic filtering, use keepout area to keep it off the common GND plane. I don't know how that matters (it's still connected to the GND plane on the other side of the MCU), but it is somehow important. See nRF52840 datasheet, page 542:

* https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.0.pdf

![](https://i.imgur.com/q0tQ1vW.jpg)

It would seem you'd have to go beyond 0.15 tolerance to layout the RF block properly. I tried to connect C3 via ground plane but apparently it might not work. Figures it could be routed with 0.15 tracks, 0.15 spacing if you move side pins just 0.00625 mm apart:

![](https://i.imgur.com/SzqgTWN.jpg)

SMA socket placement example (from the Nordic DC):

![](https://i.imgur.com/we8FpCS.jpg)

DK uses a straight monopole antenna instead of the meander one, more info:

* https://infocenter.nordicsemi.com/pdf/nwp_008.pdf (printed monopole antennas)

Note the SMA connector on the picture (MM8130-2600) has a built in switch that disconnects the PCB antenna when the external antenna is plugged in.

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