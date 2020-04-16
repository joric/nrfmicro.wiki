### Versions

Mind that there are also [minimal](https://github.com/joric/nrfmicro/tree/minimal) and [hhkb-ble](https://github.com/joric/nrfmicro/tree/hhkb-ble) branches that are yet untested.

#### 1.0

* https://oshpark.com/shared_projects/qKXfBu0d
* Added power mosfet
* Added battery pins
* Bridge pin 0.26 to pin 0.04/AIN2 using a piece of wire to read the battery voltage from the analog pin (affected versions 0.03 and 1.0, fixed in the upcoming 1.1.)

#### 0.03

* https://pcbs.io/share/rEVPb
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-oshpark.zip
* https://github.com/joric/nrfmicro/releases/download/0.03/nrfmicro-0.03-gerbers-pcbs-io.zip
* Fully reversible design with solder jumpers, doesn't matter which side is up
* Hardware Bluetooth/USB modes switch support with a dedicated mode pin
* Convenient status LEDs placement (on the front edge of the board)
* Keepout area for the better antenna reception

#### 0.02

* Full Type-C support including both PD and QC cables (also supports optional MicroUSB)
* 0.85mm drill holes to provide [spring-loaded pin headers](https://yushakobo.jp/shop/a01mc-00/) support

#### 0.01

* https://oshpark.com/shared_projects/Oe5Xs77v
* Hardware USB support with E73-2G4M08S1C (nRF52840), both Micro-USB and USB-C
* Small size MCP73831 (SOT23) and AP2112K-3.3-based LiPo charger and power circuit
* Optional Crystal (2-pin, 32.768khz) and battery ON/OFF switch (MSK-12C02)


## Soldering

### Version 0.03

* PCBs are published on PCBS.io: https://pcbs.io/share/rEVPb ($3.77 for 4 pcs with shipping, total)

![](https://i.imgur.com/rv2ljz0.jpg)

### Version 1.0

* version 1.0 needs bridging 0.26 to analog pin (0.04/AIN2), version 1.1 fixes this issue

![](https://i.imgur.com/yiNclo1.jpg)


## Misc

### PCBS.io plot options

**ONLY if you need to modify and reexport the board!** Manually replace all oval pads with 4-5 round pads (PCBS.io needs round holes on the drill layer), and use the following plot settings:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

As of 2020-02-27 PCBS.io supports edge cuts but I'm still not getting proper oval slots, they must be properly pre-drilled.

## TODO

* Move battery signal from 0.26 to analog pins (0.02-0.05 or 0.28-0.31) to actually read voltage (you can probably bridge 0.26 to the analog pin 0.04/AIN2 on the backside). See details [here](https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/measuring-lithium-battery-voltage-with-nrf52).

### Long term future plans (no TBD)

* Use [Goldfish](https://github.com/Dr-Derivative/Goldfish)-style Type-C midmount for the next generation, e.g. from [Aliexpress, $1.15 for 10 pcs](https://www.aliexpress.com/item/32998900371.html) (USB-C is way taller than everything else on the board, even the shielded module).
* Add power control mosfet to disconnect power-hungry switchboards such as HHKB Pro 2
* PCBA setup, see [[PCBA]] article
* High voltage supply option for nRF52840 (needs an inductor between VCC and DCCH and enabled DCDCEN0 register to activate the internal DC/DC converter, default is DCDCEN1).
* Maybe remap pins the way it would not need to solder underside pins at all? There would be 18 GPIOs on the outer edge if we reuse XL1/XL2 and P0.18 (RESET) pins (see [[Pinout]]). Reusing RESET might be impossible though.

## High voltage mode

It's not implemented yet neither in 0.03 nor in the upcoming 1.0 but it's possible to get rid of external voltage regulator altogether and use internal regulator built in nRF52840.

* Normal voltage mode - Powers the device through the VDD pin
* High voltage mode - Powers the device through the VDDH pin

### Related topics

* https://devzone.nordicsemi.com/f/nordic-q-a/19527/shall-i-leave-the-lc-filter-attached-to-dcch-pin-alone - 
The nRF52840 has two voltage regulators, one for high voltage (2.5-5.5V) and one for low voltage (1.7-3.6V). These two regulators have two operation modes: LDO or DCDC. With the DCDC mode you need to add an external inductor (between VDDH and VDD). If your input voltage is lower than 3.6V you can skip regulator 0 and connect VDDH and VDD together (see figure 2). The reference layouts will also show you the different configurations. We strongly recommend that you follow the reference layout as much as possible.

*  https://devzone.nordicsemi.com/f/nordic-q-a/35178/dc-dc-converter-on-nrf52840 - 
The only requirement is that you also populate a 10µH and a 15nH inductor between DCC and DEC4 pins (single 10µH for REG0 DC/DC). See the DC/DC option in the reference layout. Once populated the DC/DC converter is then enabled either by writing to NRF_POWER->DCDCEN if you are not using our Softdevice, or by calling sd_power_dcdc_mode_set() if you are using the Softdevice. Once enabled, the power management unit will lautomatically configure the power system for operation mode that is most efficient for the current load and active components.

### Reference layouts

* http://infocenter.nordicsemi.com/pdf/nRF52840-QIAA_Ref_Layout_v0.5.zip

### Internal regulator issues

The internal regulator power is up to 25 mA. If you use it as VCC for RGB keyboards (up to 500mA) it will probably burn. One could just pass through the lipo to the keyboard LEDs and OLED screens. 4.2-3.0V should be good.

* https://devzone.nordicsemi.com/f/nordic-q-a/44051/nrf52840-internal-regulated-power-supply

### Shipping log for 0.01

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-02-18 | 2019-02-19 | 2019-03-06 | 16
[OSHPark PCBs 0.01](https://oshpark.com) | 3 | $4.70 | 2019-02-23 | 2019-03-06 | 2019-03-23 | 28


### Shipping log for 0.03

Item | Pcs | Total | Paid | Shipped | Received | Days
:--|--:|--:|:-:|:-:|:-:|:-:
[SMDs from Vanxy](https://vanxy888.aliexpress.com/store/1911309) | 1 | $11.38 | 2019-04-23 | 2019-04-27 | 2019-05-06 | 13
[PCBS.io PCBs 0.03](https://pcbs.io/share/rEVPb) | 4 | $3.77 | 2019-04-23 | 2019-05-02 | 2019-05-14 | 21
[2G4M08S1C Modules](https://www.aliexpress.com/item//32944356249.html) | 2 | $14.78 | 2019-04-23 | 2019-05-05 | 2019-05-17 | 24