See [[Alternatives]] article for supported boards.

The nRF5x-compatible QMK fork is maintaned by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). My copy is always a little bit outdated, so please base all your keyboards off his repository. You will also need my [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) for the nRFMicro pin definitions. Note that nrf52 fork will never be officially merged into QMK, because QMK apparently сonflicts with the Nordic licensing terms.

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (original fork by sekigon)
* https://github.com/joric/qmk/tree/nrf52-jorne (my fork, RGB sync and EEPROM, see [jorne_ble](https://github.com/joric/qmk/wiki/jorne_ble))
* https://github.com/Lenbok/qmk_firmware/ (integration, staging and features by Lenbok)
* https://github.com/chie4hao/qmk_firmware_nrf52840 (took [eeprom.c](https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/common/nrf/eeprom.c) from there)

Articles about keyboards (e.g. [jorne_ble](https://github.com/joric/qmk/wiki/jorne_ble)) moved to QMK wiki: https://github.com/joric/qmk/wiki

* Also check out alternative firmware: https://github.com/jpconstantineau/BlueMicro_BLE
* Also started opensource BMPAPI implementation: https://github.com/joric/qmk_bmpapi

## Bootloader

If you got your nRFMicro with a preinstalled bootloader you can skip to [Keyboard firmware](#keyboard-firmware).

I use a standard [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases). You don't need to flash Softdevice, it's already merged:

* [pca10056_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/pca10056_bootloader-0.2.11_s140_6.1.1.hex) for nRFMicro 0.03+ (nRF52840-based boards)

You have to get SWD programmer to flash the bootloader. I use [Bluepill](https://www.aliexpress.com/item//32583160323.html) board with [Blackmagic](https://github.com/blacksphere/blackmagic) software but it's probably easier to use ST-LINK/V2 or J-Link (e.g. Segger clone). See Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example. 

### Unlocking nRF52 and flashing bootloader

Modules arrive factory-locked, you have to unlock them first (just once). After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). You can also flash userspace firmware this way but bootloader enables easier USB updates. First line is unlock, second line is flash:

#### J-Link

* `nrfjprog --recover --log`
* `nrfjprog -f nrf52 --program bootloader.hex --sectorerase`

#### ST-LINK/V2
See https://mvdlande.wordpress.com/2015/10/05/cmsis-dap-on-a-cheap-st-link-v2-mini-adapter/

* `openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"`
* `openocd -f interface/stlink.cfg -f target/nrf52.cfg -c "gdb_flash_program enable" -c "gdb_breakpoint_override hard" -c "init" -c "reset halt" -c "flash write_image erase ./bootloader.hex"`

#### Blackmagic

Target 1 is protected and "mon erase_mass" is the only available command on target 2. After erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52. COM5 in this example is the first virtual port in the device manager (the second port is UART for debugging).

* `arm-none-eabi-gdb.exe --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"`
* `arm-none-eabi-gdb.exe --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 1" –ex "load bootloader.hex"`

## Keyboard firmware

After flashing the bootloader press reset button twice within 500ms interval to boot to the UF2 Mass Storage device. You have to convert standard .hex firmware to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py).

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uf2 file to the UF2 USB drive (split keyboards require either master or slave firmware file accordingly). The module will automatically reboot after firmware update. 

You can get example precompiled firmware here:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

### Building keyboard firmware

You will need nRF52 SDK (namely nRF5_SDK_15.0.0_a53641a) to build it:

* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/

#### Linux and Windows 10 (WSL 1)

You will need following packages:

`sudo apt-get install make gcc unzip wget zip gcc-avr binutils-avr avr-libc dfu-programmer dfu-util gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi`

You can build nrf52 QMK fork as so (paths are WSL-compatible):

```
make git-submodule
export NRFSDK15_ROOT=/mnt/c/SDK/nRF5_SDK_15.0.0_a53641a
make ergo42_ble/master
make ergo42_ble/slave
```

You might need to patch the makefile tmk_core/nrf.mk beforehand if you're using WSL.

* error: 'for' loop initial declarations are only allowed in C99 or C11 mode:

```diff
-CC = arm-none-eabi-gcc
+CC = arm-none-eabi-gcc -std=c99
```

* get rid of wchar_t size warnings:
```diff
#  LDFLAGS += -L. $(NRFLIB)
+ LDFLAGS += -Wl,--no-wchar-size-warning
```

Also make sure that arm-gcc --version is at least 5.4.0 (I'm using WSL on Windows 10 with Ubuntu 18.04).

You have to flash Master and Slave firmwares separately, there's no unified firmware for both halves.

See example firmware and all the hardware keyboard shortcuts here: https://github.com/joric/qmk/wiki/jorne_ble

#### Windows and ARM toolchain

Couldn't make it work without WSL but you could start from here:

* https://launchpad.net/gcc-arm-embedded/
* https://github.com/gnu-mcu-eclipse/windows-build-tools/releases

The easiest way is to install nRF52 boards from Arduino IDE and add toolchain to the path.

## Debugging

Every nrf52 keyboard automatically creates two virtual interfaces on a single USB port - USB HID and USB Serial for debugging. Use terminal at 115200 baud to debug. You can debug both Master and Slave using two USB cables and two ports.

Example output:

```
<info> app: Erase all bonds!
<info> app: Fast advertising.
<info> app: Slave keyboard is disconnected
<info> app: Scanning slave keyboard...
<info> app: Connected to the slave keyboard
```

### Reception issues

Stock QMK nrf52 is pretty laggy. Use these settings from [let's split BLE config.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/nrf52/keyboards/lets_split_ble/config.h) to make it better.

```
#define BLE_NUS_MIN_INTERVAL 30 // default 60
#define BLE_NUS_MAX_INTERVAL 60 // default 75
#define BLE_HID_MAX_INTERVAL 80 // default 90
#define BLE_HID_SLAVE_LATENCY 10 // default 4
```
It's all usually the smaller the faster, and bigger values save the battery life (e.g. use smaller `BLE_HID_SLAVE_LATENCY` if master-slave link lags). More info here https://github.com/sekigon-gonnoc/BLE-Micro-Pro (in Japanese). Also this guy talks about lags on QMK nrf52 (in Japanese): https://log.brdr.jp/post/395. Also follow this reddit thread: https://redd.it/brcxha. 

### RGB sync

How the RGB sync feature works basically: master is NUS (Nordic UART Service) central, slave is peripheral, the connection is bidirectional so along with receiving keystrokes from slave master also can send RGB sync packet to slave using `ble_nus_c_string_send` and slave can receive that data with `ble_nus_recv_bytes`. There's no much traffic, it doesn't affect the battery, it sends RGB config once when you change the mode. Related links (the commit adds reverse communication from master to slave and RGB sync, the eeprom file adds eeprom support because sekigon just used a stub):

* https://github.com/sekigon-gonnoc/qmk_firmware/issues/28 (enabling LEDs from battery)
* https://github.com/joric/qmk/commit/b6363608f97c91fdfb4b28cb1c48832b1bb8e9b2
* https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/common/nrf/eeprom.c

#### Video

[![](http://img.youtube.com/vi/db0lufQQNZY/maxresdefault.jpg)](https://youtu.be/db0lufQQNZY)


### Power mosfet

Power mosfet (pin 1.09, since version 1.0) disconnects external GND to improve battery life for power hungry switchboards such as HHKB and SK6812 RGB LEDs (each LED consumes ~1mA of current when OFF). Keyboard matrix still works no matter what, because matrix connects to GND internally via MCU. Usage:

```cpp
#define POWER_PIN GPIO(1,9)
...
nrf_gpio_cfg_output(POWER_PIN);
...
nrf_gpio_pin_set(POWER_PIN); // set power on
...
nrf_gpio_pin_clear(POWER_PIN); // set power off
```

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

I was under impression 0.26 could be configured as an analog pin but it only detects two logic levels. After bridging 0.26 to analog pin (currently 0.04/AIN2) it's possible to read the actual voltage. If you use 10K resistor and the internal pull-down of 13kOhms, you get a useable range of 2.37V (at 4.2V) to 1.36 (at 2.4V). Newer revisions use fixed 820K/2M divider. Code in question ([adc.c](https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/protocol/nrf/nrf52/adc.c#L50)):

```cpp
void adc_start() {
#ifdef USE_BATTERY_PIN
  nrf_saadc_channel_config_t pincfg = NRF_DRV_SAADC_DEFAULT_CHANNEL_CONFIG_SE(NRF_SAADC_INPUT_AIN2); // pin 0.04
#else
  nrf_saadc_channel_config_t pincfg = NRF_DRV_SAADC_DEFAULT_CHANNEL_CONFIG_SE(NRF_SAADC_INPUT_VDD);
#endif
  nrf_drv_saadc_channel_init(0, &pincfg);
  nrf_drv_saadc_buffer_convert(adc_buffer, 1);
  nrf_drv_saadc_sample();
}

uint16_t get_vcc() {
#ifdef USE_BATTERY_PIN
  return ((uint32_t)adc_buffer[0]*6*600/255) * (BATTERY_R1 + BATTERY_R2) / BATTERY_R2;
#else
  return ((uint32_t)adc_buffer[0]*6*600/255);
#endif
}
```
#### Battery Life

Author of https://github.com/sekigon-gonnoc/BLE-Micro-Pro commented on battery life on twitter:

* https://twitter.com/_gonnoc/status/1108306431579553794

_It higly depends on configuration and connection parameters which determine delay. With default parameters in master-slave configuration, current is 300uA while typing, <100uA in stanby (keyboard is connecting but you don't type), and <1uA in deep-sleep mode (no connection)._

So at 0.2mA average it discharges a 130 mAh battery in about 130/0.2 = 650 hours (27 days). With 2500 mAh battery that would be about 2500/0.2 = 12500 hours (520 days).

Also check out this video by [jpconstantineau](https://github.com/jpconstantineau) (numbers are a little different, 1.2-1.5 mA average):

[![](http://img.youtube.com/vi/bMEYIw4oQrw/maxresdefault.jpg)](https://youtu.be/bMEYIw4oQrw)


## BLE-Micro-Pro "Default Firmware"

There's a new firmware that reads json layouts from the USB drive (not ported yet), related links:

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/tree/master/AboutDefaultFirmware
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro

It looks like an attempt to get around Nordic/QMK licensing issues (are there any?) by creating an unnecessary API layer. Everything nRF52-related is packed into a binary blob that exposes a set of wireless API functions at address 0xFDE00 (see [apidef.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/4d087223b43653d2557e59f4afbc356201e9d2b9/tmk_core/protocol/nrf/sdk15/apidef.h#L379-L398)). Zvekr@QMK said [it's totally one way to do it](https://discord.com/channels/440868230475677696/473506116718952450/689251337149481071).

The blob is distributed as UF2 and it's called "BLE Micro Pro Bootloader":

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/releases

Unfortunately it was closed source last time I checked and it's almost impossible to proxy because it only works with a fixed set of BMP pins, so you'd need to reimplement all the API from scratch. It's also incompatible with the Adafruit bootloader (adresses slightly overlap). If you want it opensourced, bug sekigon here: https://discord.gg/MqufYtS.

As of May 2020 I have no idea if sekigon is going to opensource this closed source blob. I can't even tell if he has slightest intention to do so or not. As a speculation there could be another QMK inside it. It duplicates so much stuff it ends up with its own matrix/encoder/etc implementation.

As of June 2020 I started my own implementation:

* https://github.com/joric/qmk_bmpapi/

## Alternative Bluetooth stacks

* https://www.zephyrproject.org (GPL2+ licensed Bluetooth platform, sadly not a library)
* https://github.com/apache/mynewt-nimble (NimBLE - open source SoftDevice for Nordic)

NimBLE (same license as ChibiOS) looks promising for [merging into QMK upstream](https://discord.com/channels/440868230475677696/568161140534935572/717858292445216820). Finally! Sadly up to date NimBLE didn't seem to have any keyboard-related samples or even reference HID implementation.

* https://github.com/apache/mynewt-nimble/pull/37

## References

* https://github.com/AndruPol/nrf52832-recover/issues/1 (nRF52 unlocking)
* https://github.com/blacksphere/blackmagic/issues/230 (unlocking with BMP)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader (Adafruit bootloader)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/joric/qmk/wiki (my nRF52 firmware for different keyboards)


