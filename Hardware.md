## Features

* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Drop-in replacement for a regular Pro Micro board (PCB size 18.034mm x 33.274mm)
* Built in KiCad and fully autorouted with [Freerouting](https://freerouting.org) (shouldn't be a problem to modify)
* Small footprint MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional LIR2032 holder (BS-7) and battery ON/OFF switch (MSK-12C02)
* Optional Crystal (2-pin, 32.768khz) and Inductor (0805 package, 10uH)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

## Bill of materials

* [CDEBYTE E73-2G4M08S1C-nRF52840 module](https://www.aliexpress.com/item//32944356249.html) ($7.39 on Aliexpress)
* [16-pin USB Type-C female connector, top-mount, model MC-372](https://www.aliexpress.com/item//32840308311.html) ($0.19 on Aliexpress)
* [Micro USB Type-B female connector, 5-pin, 4 Legs, 90 Degree](https://www.aliexpress.com/item/10-Pcs-Silver-Tone-Micro-USB-Type-B-5-Pin-Female-Socket-Connector-SMD-4-Legs/32884015517.html) (optional, $0.03 on Aliexpress)

Most SMD footprints are 0805, but it's possible to use 0603 packages to reduce height.
I recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store (10-100pcs SMD tapes for $1, combined shipping).

## nRFMicro Pinout

BLE-M-Pro | nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro | BLE-M-Pro
:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:
P0.8  |P0.6  |D3    |PIN1  |PIN24 |RAW   |RAW   |RAW
P0.11 |P0.8  |D2    |PIN2  |PIN23 |GND   |GND   |GND
GND   |GND   |GND   |PIN3  |PIN22 |RST   |P0.18 |P0.7
GND   |GND   |GND   |PIN4  |PIN21 |VCC   |VCC   |VCC
P0.18 |P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30 |P0.5
P0.16 |P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31 |P0.0
P0.19 |P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29 |P0.30
P0.2  |P0.13 |C6    |PIN8  |PIN17 |F7    |P0.2  |P0.3
P0.22 |P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13 |P1.14
P0.23 |P0.9  |E6    |PIN10 |PIN15 |B3    |P0.3  |P1.15
P1.0  |P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28 |P0.10
P1.3  |P1.6  |B5    |PIN12 |PIN13 |B6    |P1.11 |P0.9

### nRFMicro service pins

```
P1.10 BLUE_LED
P0.18 RESET
P1.00 SWO
P1.02 DFU
```


## PCB manufacturers

* https://oshpark.com ($4.70 for 3 PCBs, including shipping), recommended!
* https://pcbs.io ($3.77 for 4 PCBs, but needs margins instead of edge cuts, and doesn't support oval drill holes)

## Alternatives

* [Adafruit Feather](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
([schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png))
(sells for $24.95) - uses MDBT50Q module (10.5x15.5mm) could fit Pro Micro footrpints as well 
([mouser](https://www.mouser.com/Search/Refine?Keyword=MDBT50Q))
([datasheet](https://www.raytac.com/upload/download_files/1bca545683ea4caf48e1ec796c09b9d9.pdf))
(module price starts from $16.03) (the board is NOT ProMicro compatible)

![](https://cdn-learn.adafruit.com/guides/cropped_images/000/002/343/medium640/thumb.jpg?1546469094)

* [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) by Sekigon - uses BL654 module (10x15mm)
([mouser](https://www.mouser.com/Search/Refine?Keyword=bl654))
([datasheet](https://ru.mouser.com/datasheet/2/223/BL654_Datasheet_v1_2-1479813.pdf))
(module price starts from $15.97, assembled board [sells for 4000 JPY ~$36](https://nogikes.booth.pm/))

![](https://booth.pximg.net/c/620x620/9eb59d13-a644-4951-8279-08a5340df148/i/1177319/2aa406c2-97a5-445d-8579-af781a6cc70d_base_resized.jpg)


