## nRFMicro Features

* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Drop-in replacement for a regular Pro Micro board (PCB size 18.034mm x 33.274mm)
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Small footprint MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional LIR2032 holder (BS-7) and battery ON/OFF switch (MSK-12C02)
* Optional Crystal (2-pin, 32.768khz) and Inductor (0805 package, 10uH)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

## Bill of materials

* [CDEBYTE E73-2G4M08S1C-nRF52840 module](https://www.aliexpress.com/item//32944356249.html) (18x13mm, [$7.39](https://www.aliexpress.com/item//32944356249.html) or [$7.99](https://www.aliexpress.com/item//32906661666.html) Aliexpress, [$6](https://www.aliexpress.com/item//32956825918.html) in bulks)
* [16-pin USB Type-C female connector, top-mount, model MC-372](https://www.aliexpress.com/item//32840308311.html) ($0.19 on Aliexpress)
* [Micro USB Type-B female connector, 5-pin, 4 Legs, 90 Degree](https://www.aliexpress.com/item/10-Pcs-Silver-Tone-Micro-USB-Type-B-5-Pin-Female-Socket-Connector-SMD-4-Legs/32884015517.html) (optional, $0.03 on Aliexpress)

Most SMD packages originaly were 0805, but eventually became 0603 to reduce height.
I recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store (10-100pcs SMD tapes for $1, combined shipping). See schematic pdf in the [releases section](https://github.com/joric/nrfmicro/releases). The 32.768 kHz external crystal is optional.

## nRFMicro pinout

nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro
:----:|:----:|:----:|:----:|:----:|:----:
P0.6  |D3    |PIN1  |PIN24 |RAW   |RAW
P0.8  |D2    |PIN2  |PIN23 |GND   |GND
GND   |GND   |PIN3  |PIN22 |RST   |P0.18
GND   |GND   |PIN4  |PIN21 |VCC   |VCC
P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30
P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31
P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29
P0.13 |C6    |PIN8  |PIN17 |F7    |P0.2
P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13
P0.9  |E6    |PIN10 |PIN15 |B3    |P0.3
P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28
P1.6  |B5    |PIN12 |PIN13 |B6    |P1.11

### nRFMicro service pins

* P1.10 - BLUE_LED
* P0.18 - RESET
* P1.00 - SWO
* P1.02 - DFU

## PCB manufacturers

* https://oshpark.com ($4.70 for 3 PCBs, including shipping), recommended!
* https://pcbs.io ($3.77 for 4 PCBs, needs margins instead of edge cuts, can't do plated slots)

### PCBS.io plot options

PCBS.io needs round holes instead of the slots on the drill layer. Oval Holes options in Kicad do not seem to help.

* enable "Exclude PCB Edge layer from other layers"
* enable "Use Protel filename extensions"
* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* drill file - enable "PTH and NPTH in a single file"
* (IMPORTANT) manually replace all oval pads with a few round pads in series

## Other hardware

Hardware listed below is NOT compatible with nRFMicro (yet)

### Modules

#### Raytac MDBT50Q

nRF52840-based, 10.5x15.5mm, sells for $8.89

* https://www.ebay.com/itm//173373877282
* https://www.raytac.com/upload/download_files/1bca545683ea4caf48e1ec796c09b9d9.pdf

![](https://i.imgur.com/545gZUj.png)

#### Lairdtech BL654

nRF52840-based, 10x15mm, sells for $15.97

* https://fccid.io/SQGBL654/User-Manual/Users-Manual-3905952.pdf
* https://www.lairdconnect.com/bl654-ble-modules-and-development-kits
* https://www.mouser.com/datasheet/2/223/BL654_Datasheet_v1_2-1479813.pdf
* https://www.mouser.com/Search/Refine?Keyword=bl654

![](https://i.imgur.com/IB5wYVI.jpg)

#### Holyot YJ-18010

nRF52840-based, 18x13.5x1.6mm, sells for $10.11

* Aliexpress: https://www.aliexpress.com/item//32868365660.html ($10.11 for 1 pcs, ~$7 in bulks)

![](https://i.imgur.com/UtDb5IB.jpg)

#### Other modules

Mind that anything that's wider than about 13.5mm won't fit on a Pro Micro footprint

* [SKYLAB SKB501](https://www.aliexpress.com/item/SKYLAB-Long-Distance-ARM-M4-Core-bluetooth-dongle-5-0-bluetooth-5-0-dongle-nRF52-nrf52840/32982453902.html) ought to be 13.7x17.4mm and it fits just fine, and it's about the cheapest on Aliexpress ($8.53 total). But there is **NO USB** on this module, no USB pins in the pinout albeit it's nRF52840.

### Assembled boards

#### Adafruit Feather nRF52840 Express

NOT Pro-Micro compatible. Uses MDBT50Q module. Schematic and PCB are open source. Sells for $24.95.

* https://www.adafruit.com/product/4062
* https://github.com/adafruit/Adafruit-nRF52-Bluefruit-Feather-PCB
* [Adafruit Feather nRF52840 Express Downloads](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* [Adafruit Feather nRF52840 Express Schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png)

![](https://cdn-learn.adafruit.com/guides/cropped_images/000/002/343/medium640/thumb.jpg?1546469094)

#### Particle.io Xenon

NOT Pro-Micro compatible. Open source, nRF52840-based, assembled board sells for about $15. No module is used, nRF52840 soldered on board. Meets the Adafruit Feather [specification](https://learn.adafruit.com/adafruit-feather/feather-specification) in dimensions and pinout.
 
* https://docs.particle.io/xenon
* https://store.particle.io/products/xenon
* https://docs.particle.io/datasheets/mesh/xenon-datasheet
* https://github.com/particle-iot/xenon

![](https://cdn.shopify.com/s/files/1/0925/6626/products/xenon_top.jpg?v=1542762789)

#### BLE-Micro-Pro

Pro-Micro compatible. Uses BL654 module and QMK firmware, assembled board sells for about $36. Schematic is open, but no PCB gerbers available for this board.

* https://nogikes.booth.pm (Online shop)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/blob/master/schematic.pdf
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52

![](https://booth.pximg.net/c/620x620/9eb59d13-a644-4951-8279-08a5340df148/i/1177319/2aa406c2-97a5-445d-8579-af781a6cc70d_base_resized.jpg)
