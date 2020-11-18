Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware.

* https://zmkfirmware.dev (official site)
* https://i.imgur.com/MejLW5f.jpg ([Jorne keyboard](https://github.com/joric/jorne/wiki) running ZMK on nRFMicro 1.3)

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)
* https://github.com/joric/zmk/tree/boards/nrfmicro-prep (my branch for Corne/nRFMicro 1.3/RGB/OLED)
* https://github.com/okke-formsma/zmk/tree/nrfmicro (Okke's branch for nRFMicro)

## Instructions

* https://zmkfirmware.dev/docs (official documentation)
* https://zmkfirmware.dev/docs/user-setup (beginner's setup, how to build a keyboard firmware online via github actions!)
* https://zmkfirmware.dev/docs/dev-setup (developer setup, use it to debug/build your hardware)

## nRFMicro configuration

See https://github.com/joric/zmk/tree/boards/nrfmicro-prep (already done there)

* Disable external XTAL in app/boards/arm/nrfmicro/nrfmicro_defconfig:
```python
CONFIG_CLOCK_CONTROL_NRF=y
CONFIG_CLOCK_CONTROL_NRF_K32SRC_RC=y
```

* Set mapping as so (arduino_pro_micro_pins.dtsi):

```cpp
	pro_micro_d: connector_d {
		compatible = "arduino-pro-micro";
		#gpio-cells = <2>;
		gpio-map-mask = <0xffffffff 0xffffffc0>;
		gpio-map-pass-thru = <0 0x3f>;
		gpio-map
			= <0 0 &gpio0 8 0>		/* D2 - 0 */
			, <1 0 &gpio0 6 0>		/* D3 - 1 */
			, <2 0 &gpio0 15 0>		/* D1 - 2 */
			, <3 0 &gpio0 17 0>		/* D0 - 3 */
			, <4 0 &gpio0 20 0>		/* D4 - 4/A6 */
			, <5 0 &gpio0 13 0>		/* C6 - 5 */
			, <6 0 &gpio0 24 0>		/* D7 - 6/A7 */
			, <7 0 &gpio0 9 0>		/* E6 - 7 */
			, <8 0 &gpio0 10 0>		/* B4 - 8/A8 */
			, <9 0 &gpio1 6 0>		/* B5 - 9/A9 */
			, <10 0 &gpio1 11 0>	/* B6 - 10/A10 */
			, <16 0 &gpio0 28 0>	/* B2 - 16 */
			, <14 0 &gpio0 3 0>		/* B3 - 14 */
			, <15 0 &gpio1 13 0>	/* B1 - 15 */
			;
	};

	pro_micro_a: connector_a {
		compatible = "arduino-pro-micro";
		#gpio-cells = <2>;
		gpio-map-mask = <0xffffffff 0xffffffc0>;
		gpio-map-pass-thru = <0 0x3f>;
		gpio-map
			= <0 0 &gpio0 2 0>	/* F7 - 18/A0 */
			, <1 0 &gpio0 29 0>	/* F6 - 19/A1 */
			, <2 0 &gpio0 31 0>	/* F5 - 20/A2 */
			, <3 0 &gpio0 30 0>	/* F4 - 21/A3 */
			, <6 0 &gpio0 20 0>	/* D4 - 4/A6 */
			, <7 0 &gpio0 24 0>	/* D7 - 6/A7 */
			, <8 0 &gpio0 10 0>	/* B4 - 8/A8 */
			, <9 0 &gpio1 6 0>	/* B5 - 9/A9 */
			, <10 0 &gpio1 11 0>/* B6 - 10/A10 */
			;
	};

```

* Enable EXT_VCC and charger for nRFMicro 1.3 (app/boards/arm/nrfmicro/pinmux.c):

```cpp
#include <kernel.h>
#include <device.h>
#include <init.h>
#include <drivers/gpio.h>
#include <sys/sys_io.h>
#include <devicetree.h>
#include <pinmux/stm32/pinmux_stm32.h>

static int pinmux_stm32_init(struct device *port)
{
	ARG_UNUSED(port);

	struct device *p0 = device_get_binding("GPIO_0");
	struct device *p1 = device_get_binding("GPIO_1");

	// pin 1.09 enables EXT_VCC (use 0 for nRFMicro 1.3, use 1 for nRFMicro 1.1)
	gpio_pin_configure(p1, 9, GPIO_OUTPUT);
	gpio_pin_set(p1, 9, 0);

	// pin 0.05 enables charger when connected to ground (nRFMicro 1.3 only)
	gpio_pin_configure(p0, 5, GPIO_OUTPUT);
	gpio_pin_set(p0, 5, 0);

	return 0;
}

SYS_INIT(pinmux_stm32_init, APPLICATION, CONFIG_APPLICATION_INIT_PRIORITY);

```

CMakeLists.txt:
```make
if(CONFIG_PINMUX)
zephyr_library()
zephyr_library_sources(pinmux.c)
zephyr_library_include_directories(${ZEPHYR_BASE}/drivers)
endif()
```
nrfmicro_defconfig:
```python
CONFIG_PINMUX=y
```
* Copy OLED properties (&pro_micro_i2c) from lily58 to corne for 128x32 screen (corne.dtsi file).
```cpp
&pro_micro_i2c {
	status = "okay";

	ssd1306@3c {
		compatible = "solomon,ssd1306fb";
		reg = <0x3c>;
		label = "DISPLAY";
		width = <128>;
		height = <32>;
		segment-offset = <0>;
		page-offset = <0>;
		display-offset = <0>;
		multiplex-ratio = <31>;
		segment-remap;
		com-invdir;
		com-sequential;
		prechargep = <0x22>;
	};
};

```

* Enable RGB:

corne/boards/nrfmicro.conf:
```python
CONFIG_SPI=y
```

corne/boards/nrfmicro.overlay ("unused" SPI pins must be really unused [non low-frequency](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fps_nrf52840%2Fpin.html&cp=4_0_0_6_0) pins):
```cpp
&spi1 {
	compatible = "nordic,nrf-spi";
	/* Cannot be used together with i2c0. */
	status = "okay";
	mosi-pin = <6>;

	// Unused pins, needed for SPI definition, but not used by the ws2812 driver itself.
	sck-pin = <7>;
	miso-pin = <22>;

	led_strip: ws2812@0 {
		compatible = "worldsemi,ws2812-spi";
		label = "WS2812";

		/* SPI */
		reg = <0>; /* ignored, but necessary for SPI bindings */
		spi-max-frequency = <4000000>;

		/* WS2812 */
		chain-length = <6>; /* arbitrary; change at will */
		spi-one-frame = <0x70>;
		spi-zero-frame = <0x40>;
	};
};

/ {
	chosen {
		zmk,underglow = &led_strip;
	};
};
```

corne/corne.conf:
```python
# Uncomment the following line to enable the Corne RGB Underglow
CONFIG_ZMK_RGB_UNDERGLOW=y
CONFIG_WS2812_STRIP=y

# Uncomment the following line to enable the Corne OLED Display
CONFIG_ZMK_DISPLAY=y
```

* Build with this command line (cd to app directory first):

```bash
west build --force -b nrfmicro -- -DSHIELD=corne_left -DKEYMAP=default
```

## Issues

(Maybe already fixed up to date, haven't really checked for a while.)

* RGB LEDs flicker once in a while (maybe every few seconds), also no sync beetween halves
* zmk event handler says behavior returned error -35 from RGB_UNDERGLOW and RGB_TOG
* no power saving handlers for EXT_VCC and charger, OLED is always on (probaby fixed?)
* bonds are not saving (at least at the time), needs reconnecting to computer every power on (FIXED!)

## Power profiler

This patch adds power profiler:

* https://github.com/zmkfirmware/zmk/pull/312
* https://deploy-preview-312--zmk.netlify.app/power-profiler/

![](https://i.imgur.com/g53wjzw.png)
