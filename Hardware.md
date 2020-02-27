Current revision: 1.0. Previous versions moved to [[Archive]]. Schematic is available in the [releases](https://github.com/joric/nrfmicro/releases) section.

## Bill of materials

You can use either Aliexpress or [LCSC](https://lcsc.com/) (the latter ships [JLCPCB](https://jlcpcb.com/) boards in the same box). Mind that LCSC doesn't usually have [E73-2G4M08S1C](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C) modules and [MSK-12C02](https://www.aliexpress.com/wholesale?catId=0&SearchText=MSK%2012C02) switches in stock.

### Aliexpress

I'd really recommend [Vanxy](https://vanxy888.aliexpress.com/store/1911309) Aliexpress store instead of LCSC. Most components cost less than $1 in bulks, and for a small price you can ship them **all in a single package** with a trackable shipping.

Name | LCSC PN | Qty | Package | Value | Description | Aliexpress
---|---|:-:|---|---|---|---
U1   |C331405|1|SMD|2G4M08S1C|E73 nRF52840|[$3-$5 / 1](https://www.aliexpress.com/wholesale?catId=0&SearchText=E73%202G4M08S1C)
J2   |C165948|1|SMD|MC-372| USB-C 16-pin     |[$0.19 / 1](https://www.aliexpress.com/item//32840308311.html)
R1,R3|C14675 |2|0603|100K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R8   |C98220 |1|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R4,R5|C105580|2|0603|5.1K | SMD Resistor       |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
R2   |C99782 |1|0603|4.7K | SMD Resistor       |[$0.61 / 100 ](https://www.aliexpress.com/item//32847135098.html)
R6,R7|C22548 |2|0603|1K | SMD Resistor         |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)
D3   |C84263 |1|0603|Red | SMD LED             |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
D2   |C84266 |1|0603|Blue | SMD LED            |[$0.87 / 100](https://www.aliexpress.com/item//32798686869.html)
C1-C3|C1691  |3|0603|10uF | SMD Capacitor      |[$1.69 / 100](https://www.aliexpress.com/item//32810080463.html)
Q1   |C351408|1|SOT-23-3 | AO3407 | P-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item//32491247912.html)
D1   |C82544 |1|SOD-123 |1N5819| Schottky Diode|[$0.84 / 100](https://www.aliexpress.com/item//32849879904.html)
U3   |C51118 |1|SOT-23-5|AP2112K-3.3|VCC Regulator|[$0.81 / 10](https://www.aliexpress.com/item//32884059737.html)
U4   |C14879 |1|SOT-23-5|MCP73831|Li-Po Charger |[$1.02 / 10](https://www.aliexpress.com/item//32714249253.html)
Y1   |C13712 |1|TH 2*6mm| 32.768KHz | Crystal (opt.)|[$0.87 / 10](https://www.aliexpress.com/item//32833684573.html)
J1   |C40943 |1|5P |5P 4 legs|MicroUSB (opt.)|[$0.46 / 10](https://www.aliexpress.com/item//32868434389.html)
SW1  |C16168 |1|SMD | MSK-12C02 | SPDT Switch   |[$1.31 / 10](https://www.aliexpress.com/item//32856542440.html)
Q2   |C88051|1|SOT-23-3 | AO3406 | N-MOSFET   |[$0.95 / 50](https://www.aliexpress.com/item/33020379198.html)
R9   |C98220 |1|0603|10K | SMD Resistor        |[$0.61 / 100](https://www.aliexpress.com/item//32847135098.html)


* The 4.7K resistor (Li-Po current) can be replaced with 5.1K if you want to save money
* Blue LED comes with Red LED (5 colors 20 pcs each, you also get other colors)
* The 32.768 kHz external crystal is optional (QMK firmware does not use it)
* MicroUSB is an option to replace USB-C (you can solder either of those)

### SWD Programmer

To flash the bootloader you may need either ST-LINK/V2 or the STM32-based Bluepill board. Read more about unblocking and flashing the nRFMicro bootloader in the [[Software]] article.

#### ST-LINK/V2

You can use ST-LINK/V2 and OpenOCD software (easier, and you won't need UART adapter then).

* [ST-LINK/V2 on Aliexpress](https://www.aliexpress.com/wholesale?catId=0&SearchText=ST-LINK%20V2) ($1.50)

![](https://i.imgur.com/WUCKbaS.png)

#### Bluepill

Bluepill needs Blackmagic firmware and external UART to program the Blackmagic firmware, but it provides an additional virtual COM port for debugging, and doesn't need the OpenOCD software. Read more about flashing the Bluepill here: https://github.com/joric/bluetosis/wiki/Uploading.

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/item/32583160323.html) ($1.56)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98)

![](https://i.imgur.com/ds9N8w1.jpg)

## Soldering

PCBS.io gerbers for version 1.0 are now published on OSHPark. I used "After Dark" option (clear mask on a black PCB substrate). Download or order them there:

* https://oshpark.com/shared_projects/qKXfBu0d ($4.70 for 3 pcs with shipping, total)

You can also try [PCBS.io](https://pcbs.io), same gerbers ($3.77 for 4 pcs, now supporting oval drill holes and edge cuts).

![](https://i.imgur.com/yiNclo1.jpg)

* It's better to pre-tin underside pads to make a layer of solder, it should be as thin as possible to level the module. Then heat the pads from the other side with the soldering iron and pour more solder to the underside pins via holes, if needed.

* You might want to cover MicroUSB contacts with a piece of tape before soldering the USB-C connector, they normally won't short because there's a small gap between the USB-C and the PCB but I usually tape them over just to be sure.

* Bridge pin 0.26 to pin 0.04/AIN2 using a piece of wire to read the battery voltage from the analog pin (affected versions 0.03 and 1.0, should be fixed in the [upcoming](https://oshpark.com/shared_projects/4ov7EnoB) [1.1](https://PCBs.io/share/46enW)).

### Solder Jumpers

Many split keyboards use upside down mounted Pro Micros. You can use solder jumpers to keep the antenna side up. top 4 rows of pins can be flipped by those jumpers, bottom 8 rows of pins could be just remapped, see [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) (build with `CFLAGS +=-DFLIPPED_NRFMICRO`).

* regular Pro Micro - solder jumpers on the antenna side (bluetooth module side)
* flipped Pro Micro - solder jumpers on the on/off switch side (keeps antenna side up) 

### Battery

Li-Po battery uses RAW and GND pins (check for 4.2V charging voltage after assembly). Avoid reverse polarity! If charging circuit appears dead, replace 1N5819 or MCP73831, they fry first.

Literally every 3.7V Li-Po works, I got 501230 (5.0x12x30mm, it [fits under Pro Micros](https://i.imgur.com/O1yX529.jpg)
just fine with longer pins, but lower profile could be better (e.g [301230](https://www.aliexpress.com/item/32831998939.html), untested). 

* https://www.aliexpress.com/item/32973664026.html (501230, $4.73 for 4 pcs with JST-2P GH)

The battery width could not exceed 13 mm to fit between the pin headers, length is limited by the keyboard, (e.g. 33-35mm on Corne). Mind that there's a [limited set of sizes](https://www.batterylipo.com/lithium-polymer-battery-list-by-capacity/).

### Battery Life

Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life [here](https://twitter.com/_gonnoc/status/1108306431579553794):

_It higly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in stanby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 130 mAh battery in about 130/0.2 = 650 hours (27 days).

### Switch Pin

Pin 0.26 is connected to the battery switch via 10K resistor and detects whether the battery switch (SW1) is ON or OFF in wired mode. The switch disconnects the battery from the BT module, but not from the Li-Po charger. Used as wireless/wired mode flag in [Jian BLE](https://github.com/joric/qmk/blob/nrf52-jian/keyboards/jian_ble/master/master.c#L37) while USB is plugged in:

```cpp
#define SWITCH_PIN GPIO(0,26)
...
nrf_gpio_cfg_input(SWITCH_PIN, NRF_GPIO_PIN_PULLDOWN);
...
if (nrf_gpio_pin_read(SWITCH_PIN)) {
    // battery switch is ON
} else {
    // battery switch is OFF
}
```

### Battery voltage

I was under impression 0.26 could be configured as an analog pin but it only detects two logic levels. You can try to bridge 0.26 to analog pins (0.02-0.05 or 0.28-0.31) e.g. 0.04/AIN2 on the backside to read the actual battery voltage. If you use the internal pull down of 13kOhms and then bridge that 0.26 to analog pin, you'll get a useable range of 2.37V (at 4.2V) to 1.36 (at 2.4V).

Code in question ([adc.c](https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/protocol/nrf/nrf52/adc.c#L50)):

```cpp
void adc_start() {
  nrf_saadc_channel_config_t pincfg = 
    NRF_DRV_SAADC_DEFAULT_CHANNEL_CONFIG_SE(NRF_SAADC_INPUT_AIN2); // was NRF_SAADC_INPUT_VDD
  nrf_drv_saadc_channel_init(0, &pincfg);
  nrf_drv_saadc_buffer_convert(adc_buffer, 1);
  nrf_drv_saadc_sample();
}

uint16_t get_vcc() {
  // we're using pin AIN2 with 10K/13K pulldown so we have to adjust the voltage a little bit
  // charged shows 2371mV so we scale that up to 4.2 and we get about 1.77 or 453/256
  // 2.37V (at 4.2V) to 1.36 (at 2.4V).
  return ((uint32_t)adc_buffer[0]*6*600/255) * 453/256;
}
```

### Indicator LEDs

Onboard Red LED should blink if battery is not connected or the power switch is off, it's normal (it's wired directly to the charger). Onboard Blue LED is internally connected to the unused pin (P1.10) and controlled from firmware.

### External Crystal

The 32.768 kHz external crystal could improve battery life and help running precompiled 3-rd party firmware. You can switch to the external crystal by setting source to `NRF_CLOCK_LF_SRC_XTAL` in `custom_board.h` (default QMK firmware does not use it). You can also solder it directly to the module as shown [here](https://devzone.nordicsemi.com/f/nordic-q-a/40627/zigbee-coordinator-production-configuration-missing-or-invalid/158061#158061) (just two pins - XL1/XL2, no capacitors, and no grounding needed).


### Power mosfet

Power mosfet (pin 1.09, since version 1.0) disconnects external GND to improve battery life for power hungry switchboards such as HHKB and SK6812 RGB LED stripes (each LED consumes ~1mA of current when OFF). Keyboard matrix still works no matter what, because matrix connects to GND internally via MCU. Usage:

```cpp
#define POWER_PIN GPIO(1,9)
...
nrf_gpio_cfg_output(POWER_PIN);
...
nrf_gpio_pin_set(POWER_PIN); // set power on
...
nrf_gpio_pin_clear(POWER_PIN); // set power off
```

## Testing

Testing firmware for nRFMicro (copy this file to the USB Mass Storage device):

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently with LED- via 1K resistor. LED should blink on all GPIO pins. If it doesn't blink, it's mostly bad soldering on the underside pins (maybe you forgot to pre-tin them), add more solder to the pads on the other side and heat them well to fill the gaps.

## Video

[![](http://img.youtube.com/vi/hTTLyR1nII0/0.jpg)](https://youtu.be/hTTLyR1nII0)

