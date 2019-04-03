## Features

* Drop-in replacement for a regular Pro Micro board (PCB size 18.034mm x 33.274mm)
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* E73-2G4M08S1C (nRF52840) based (hardware USB support), both Micro-USB and USB-C
* Small footprint MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional LIR2032 holder (BS-7) and battery ON/OFF switch (MSK-12C02)
* Optional Crystal (2-pin, 32.768khz) and Inductor (0805 package, 10uH)
* 0.825mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

## Bill of materials

* [CDEBYTE E73-2G4M08S1C-nRF52840 module](https://www.aliexpress.com/item//32944356249.html) ($7.39 on Aliexpress)
* [16-pin USB Type-C female connector, top-mount, model MC-372](https://www.aliexpress.com/item//32840308311.html) ($0.19 on Aliexpress)

Most SMD components are in 0805 packages, see schematics.

## PCB manufacturers

* https://oshpark.com ($4.70 for 3 PCBs, including shipping), recommended!
* https://pcbs.io ($3.77 for 4 PCBs, but needs margins instead of edge cuts, and doesn't support oval drill holes)
