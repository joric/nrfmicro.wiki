This article is about nrf52 QMK branch, the most mature software up to date.

* There's an article about alternative firmware by [jpconstantineau](https://github.com/jpconstantineau), it's much simpler than QMK (recommended!): [[Bluemicro]]
* There's also an article about the new Zephyr-based ZMK firmware, it's work in progress but it's very promising: [[ZMK]]
* Articles about nRFMicro-based keyboards moved here: http://github.com/joric/qmk/wiki ([Jorne BLE](https://github.com/joric/qmk/wiki/jorne_ble) gets latest updates)
* Also read about my take on open-sourcing the BLE-Micro-Pro "Default Firmware" bootloader: [[BMPAPI]] (doesn't work yet)

## Repositories

The nRF5x-compatible nrf52 QMK fork is maintaned by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). My copy is always a little bit outdated, so please base all your keyboards off his repository. You will also need my [custom_board.h](https://github.com/joric/qmk/blob/nrf52-jorne/keyboards/jorne_ble/board/custom_board.h) for the nRFMicro pin definitions. Note that nrf52 fork will never be officially merged into QMK, because QMK apparently сonflicts with the Nordic licensing terms.

Issue tracker: https://github.com/sekigon-gonnoc/qmk_firmware/issues 

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (original fork by sekigon)
* https://github.com/joric/qmk/tree/nrf52-jorne (my fork, RGB sync and EEPROM, see [jorne_ble](https://github.com/joric/qmk/wiki/jorne_ble))

See other repositories in the [Alternative firmware](#alternative-firmware) section.

## Bootloader

If you got your nRFMicro with a preinstalled bootloader you can skip to [Keyboard firmware](#keyboard-firmware).

I use a standard [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases). You don't need to flash Softdevice, it's already merged.

* [pca10056_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/pca10056_bootloader-0.2.11_s140_6.1.1.hex) for nRFMicro 0.03+ (nRF52840-based boards)

You have to get SWD programmer to flash the bootloader. I use [Bluepill](https://www.aliexpress.com/item//32583160323.html) board with [Blackmagic](https://github.com/blacksphere/blackmagic) software but it's probably easier to use ST-LINK/V2 or J-Link (e.g. Segger clone). See Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example. 


### SWD Programmer

To flash the bootloader you may need either J-Link or ST-LINK/V2 or the Bluepill board. Original J-Link is pretty expensive, generic ST-LINK/V2 [can't unlock nRF52](https://stackoverflow.com/a/52723152/1191438) so the only option left is Bluepill. Bluepill needs a one-time upgrade with an external UART to the Blackmagic firmware, but it's cheap and provides an additional virtual COM port for debugging.

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/wholesale?catId=0&SearchText=STM32F103C8T6+ARM+STM32+board) ($1.56)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98, if you don't have an UART adapter)

![](https://i.imgur.com/ds9N8w1.jpg)

To upgrade Bluepill, hook up an UART adapter first (A9 - RX, A10 - TX). Set Bluepill jumpers to bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0). Run STM32 Flash loader demonstrator, flash blackmagic_dfu.bin at offset 0x08000000 with "Erase all" option then flash blackmagic.bin at 0x08002000 with "Erase necessary pages" option. Don't forget to put jumpers back. After flashing unplug UART adapter, set jumpers back, plug in USB and update USB drivers with libusb from [Zadig](https://zadig.akeo.ie/) to get the ID mapped to the USB driver.

* [STM32 Flash loader demonstrator](https://www.st.com/en/development-tools/flasher-stm32.html) (official STM32 firmware flasher)
* [blackmagic_dfu.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic_dfu.bin) (blackmagic bootloader)
* [blackmagic.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic.bin) (stripped down to 57kb as written [here](https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/), only stm32f1 and nrf5x supported)

If it's not upgrading via UART it's probably board revision/resistor issues, fix as here https://github.com/joric/bluetosis/issues/13. Read more about flashing the Bluepill here: https://github.com/joric/bluetosis/wiki/Uploading. 

### Unlocking nRF52 and flashing bootloader

Modules arrive factory-locked, you have to unlock them first (just once). After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). You can also flash userspace firmware this way but bootloader enables easier USB updates. First line is unlock, second line is flash (ST-LINK/V2 needs [CMSIS-DAP firmware upgrade](https://mvdlande.wordpress.com/2015/10/05/cmsis-dap-on-a-cheap-st-link-v2-mini-adapter) to unlock):

#### J-Link

* Unlock: `nrfjprog --recover --log`
* Flash: `nrfjprog -f nrf52 --program bootloader.hex --sectorerase`

#### ST-LINK/V2

* Unlock: `openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"`
* Flash: `openocd -f interface/stlink.cfg -f target/nrf52.cfg -c "gdb_flash_program enable" -c "gdb_breakpoint_override hard" -c "init" -c "reset halt" -c "flash write_image erase ./bootloader.hex"`

#### Blackmagic

Target 2 is protected and "mon erase_mass" is the only available command on target 1. After erasing with "mon erase_mass" on target 1, the next scan should recognize target 1 as Nordic nRF52. COM5 in this example is the first virtual port in the device manager (the second port is UART for debugging).
Some Blackmagic versions mess up targets, try "att 2" if anything.

* Unlock: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 1" -ex "mon erase_mass"`
* Flash: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 1" –ex "load bootloader.hex"`

## Keyboard firmware

This section is about sekigon's QMK fork.

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52

After flashing the bootloader press reset button twice within 500ms interval to boot to the UF2 Mass Storage device. 

To flash the keyboard firmware you have to convert standard .hex to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py):

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uf2 file to the UF2 USB drive (split keyboards require either master or slave firmware file accordingly). The module will automatically reboot after firmware update. 

You can get example precompiled firmware here:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code)

### Building keyboard firmware

You will need nRF52 SDK (namely nRF5_SDK_15.0.0_a53641a) to build the firmware:

* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/

#### Linux and Windows 10 (WSL 1)

WSL1 is 10+ times faster than WSL2 if you work with NTFS partition. You will need following packages:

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

#### Windows and MSYS

* https://beta.docs.qmk.fm/tutorial/newbs_getting_started

TL;DR install msys2, read (or run) [qmk/util/msys2_install.sh](https://github.com/qmk/qmk_firmware/blob/master/util/msys2_install.sh) for dependencies.

#### Windows and ARM toolchain


Couldn't make it work but you could start from here:

* https://distortos.org/documentation/arm-toolchain-windows/
* https://launchpad.net/gcc-arm-embedded/
* https://github.com/gnu-mcu-eclipse/windows-build-tools/releases

The easiest way is to install nRF52 boards from Arduino IDE and add toolchain to the path.
"Bleeding edge" ARM toolchain also looks promising, but needs rebuilding.

## Debugging

Every nrf52 keyboard automatically creates two virtual interfaces on a single USB port - USB HID and USB Serial for debugging. Use terminal at 115200 baud to debug. You can debug both Master and Slave using two USB cables and two ports.

All the nrf info messages are also redirected there. It's also bidirectional so it's a whole debug console. I'm using Putty serial at 115200 baud, you can try something like `screen /dev/ttyACM0 115200` on Linux.

Example output (send "dfu" to reboot into bootloader, send "help" for help):

```html
<info> app: Erase all bonds!
<info> app: Fast advertising.
<info> app: Slave keyboard is disconnected
<info> app: Scanning slave keyboard...
<info> app: Connected to the slave keyboard
```

Example debug string:
```cpp
NRF_LOG_INFO("process_record_user, keycode: %d\n", keycode);
```

## Reception issues

Stock QMK nrf52 is pretty laggy. Use these settings from [let's split BLE config.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/nrf52/keyboards/lets_split_ble/config.h) to make it better.

```
#define BLE_NUS_MIN_INTERVAL 30 // default 60
#define BLE_NUS_MAX_INTERVAL 60 // default 75
#define BLE_HID_MAX_INTERVAL 80 // default 90
#define BLE_HID_SLAVE_LATENCY 10 // default 4
```
It's all usually the smaller the faster, and bigger values save the battery life (e.g. use smaller `BLE_HID_SLAVE_LATENCY` if master-slave link lags). More info here https://github.com/sekigon-gonnoc/BLE-Micro-Pro (in Japanese). Also this guy talks about lags on QMK nrf52 (in Japanese): https://log.brdr.jp/post/395. Also follow this reddit thread: https://redd.it/brcxha. 

## RGB sync

How the RGB sync feature works basically: master is NUS (Nordic UART Service) central, slave is peripheral, the connection is bidirectional so along with receiving keystrokes from slave master also can send RGB sync packet to slave using `ble_nus_c_string_send` and slave can receive that data with `ble_nus_recv_bytes`. There's no much traffic, it doesn't affect the battery, it sends RGB config once when you change the mode. Related links (the commit adds reverse communication from master to slave and RGB sync, the eeprom file adds eeprom support because sekigon just used a stub):

* https://github.com/sekigon-gonnoc/qmk_firmware/issues/28 (enabling LEDs from battery)
* https://github.com/joric/qmk/commit/b6363608f97c91fdfb4b28cb1c48832b1bb8e9b2 (rgb sync commit)
* https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/common/nrf/eeprom.c (eeprom)
* https://youtu.be/db0lufQQNZY (video)

## Pins

### Power Pin

Power mosfet (pin 1.09, since version 1.0) disconnects external GND to improve battery life for power hungry switchboards such as HHKB and SK6812 RGB LEDs (each LED consumes ~1mA of current when OFF). Keyboard matrix still works no matter what, because matrix connects to GND internally via MCU. Usage:

```cpp
#define POWER_PIN GPIO(1,9)
...
nrf_gpio_cfg_output(POWER_PIN);
...
nrf_gpio_pin_set(POWER_PIN); // set power on (off with 1.2+)
...
nrf_gpio_pin_clear(POWER_PIN); // set power off (on with 1.2+)
```

Since versions 1.2+ it works in reverse (mosfet turns off VCC at logical 1), MCU retains GPIO state in deep sleep so it's fine.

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

Switch pin is obsolete in 1.2+ version because there's no physical on/off switch on board anymore.

### Battery Pins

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

### Charger Pins

Versions 1.2+ can control charger PROG pin (it's connected via 10K resistor), it can be used for setting charger modes:

```cpp
#define PROG_PIN GPIO(0,5)
...
nrf_gpio_cfg_output(PROG_PIN); nrf_gpio_pin_clear(PROG_PIN); // 80+ mAh batteries (prog to ground, 10K ~= 100 mA)
...
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_NOPULL); // non-chargeable batteries (prog to float)
...
nrf_gpio_cfg_input(PROG_PIN, NRF_GPIO_PIN_PULLDONW); // LIR2032 batteries (low-current mode, 10K+13K ~= 43 mA)
```

Status pin (STAT) is not available in the latest nRFMicro revisions (there's no red LED also) so you'd have to check for the battery voltage to display the status (4.2V means Li-Po battery is fully charged).

## Alternative firmware

* https://github.com/jpconstantineau/BlueMicro_BLE (BlueMicro firmware)
* https://github.com/joric/bmpapi (Open-source version of the BLE-Micro-Pro "Default Firmware" bootloader)
* https://docs.nicekeyboards.com (Nice!nano documentation)
* https://github.com/Lenbok/qmk_firmware/ (integration, staging and features by Lenbok)
* https://github.com/chie4hao/qmk_firmware_nrf52840 (I took [eeprom.c](https://github.com/joric/qmk/blob/nrf52-jorne/tmk_core/common/nrf/eeprom.c) from here)
* https://github.com/jiaxin96/qmk/ (feature branches, e.g. nrf52-jiaxin-r2c)
* https://github.com/luantty2/qmk (includes EEPROM support, maybe more, haven't really checked)
* https://github.com/luantty2/nRF52840-instruction (some documentation and encoder support, in Chinese)
* https://github.com/tsiank/dev_qmk_nrf52840_ciank (something QMK, also see other repositories)
* https://github.com/Lotlab/nrf52-keyboard (TMK-based nRF52840 firmware)
* https://github.com/mrzealot/absolem-firmware (mrzealot's Absolem Firmware for nRF52 and Arduino IDE)
* https://github.com/zmkfirmware/zmk (Zephyr-based Mechanical Keyboard Firmware)

## Alternative Bluetooth stacks

* https://www.zephyrproject.org (GPL2+ licensed Bluetooth platform, but it's not a library)
* https://github.com/apache/mynewt-nimble (NimBLE - open source SoftDevice for Nordic, same license as ChibiOS) looks promising for [merging into QMK upstream](https://discord.com/channels/440868230475677696/568161140534935572/717858292445216820). Sadly up to date NimBLE lacks any keyboard-related samples or even [reference HID implementation](https://github.com/apache/mynewt-nimble/pull/37).

## References

* https://github.com/AndruPol/nrf52832-recover/issues/1 (nRF52 unlocking)
* https://github.com/blacksphere/blackmagic/issues/230 (unlocking with BMP)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader (Adafruit bootloader)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/joric/qmk/wiki (my nRF52 firmware for different keyboards)


