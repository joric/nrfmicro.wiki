Please note that most of the work is done by [sekigon-gonnoc](https://github.com/sekigon-gonnoc). He maintans the actual QMK nrf52 upstream (mine is always a little bit outdated), so please base all your forks off his repository:

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52

Specific keyboard firmware moved to a separate QMK wiki:

* https://github.com/joric/qmk/wiki

Mind that nRF52840 is a pretty powerful MCU (especially in comparison with Atmega 32u4):

* 32-bit 64 MHz Cortex M4 vs 8-bit 16 Mhz AVR
* 1 Mb flash vs 32 Kb flash
* 256 Kb RAM vs 2.5 Kb RAM

It runs QMK, SSD1306 OLED displays and SK6812 RGB LEDs but the only QMK software is maintaned by one guy and it would never be merged because QMK is shit scared of dual-licensing with Nordic.

## Adafruit bootloader

If you got your nRFMicro with a preinstalled bootloader you can skip to [Keyboard firmware](#keyboard-firmware).

You have to get SWD programmer to flash bootloader before you could update userspace firmware via USB.
I recommend [Bluepill](https://www.aliexpress.com/item//32583160323.html) board with [Blackmagic](https://github.com/blacksphere/blackmagic) software and [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases).

* [pca10056_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/pca10056_bootloader-0.2.11_s140_6.1.1.hex) for nRFMicro 0.03+ (nRF52840-based boards)
* [feather_nrf52832_bootloader-0.2.6_s132_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/feather_nrf52832_bootloader-0.2.11_s132_6.1.1.hex) for [BlueMicro 2.0c](https://github.com/jpconstantineau/NRF52-Board) (nRF52832 boards)

### Unlocking nRF52 and flashing bootloader

Modules arrive factory-locked, you have to unlock them first. You can use either standard J-Link, ST-Link with the latest OpenOCD or Blackmagic programmer (recommended).

After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). See Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example. You don't need to flash Softdevice, it's already merged with the bootloader. You can also flash userspace firmware this way but bootloader enables USB updates.

The first line is unlocking, the second line is flashing:

#### J-Link

```
nrfjprog --recover --log
nrfjprog -f nrf52 --program adafruit.hex --sectorerase
```

#### ST-LINK/V2

```
openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"
openocd -f interface/stlink.cfg -f target/nrf52.cfg -c "gdb_flash_program enable"
-c "gdb_breakpoint_override hard" -c "init" -c "reset halt"
-c "flash write_image erase ./adafruit.hex"
```

#### Blackmagic 

Considering COM5 is the first virtual port:

```
arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5"
-ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"
arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5"
-ex "mon swdp_scan" -ex "att 1" –ex "load adafruit.hex"
```

(Target 1 is protected and "mon erase_mass" is the only available command on target 2, after erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52.)

## Keyboard firmware

After flashing the bootloader press reset button twice within 500ms interval to boot to the UF2 Mass Storage device. You have to convert standard .hex firmware to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py).

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uf2 file to the UF2 USB drive (split keyboards require either master or slave firmware file accordingly). The module will automatically reboot after firmware update. 

### Building keyboard firmware

You will need nRF52 SDK to build it:

* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/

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

## BLE-Micro-Pro "Default Firmware"

There's a new firmware that reads json layouts from the USB drive (not ported yet), related links:

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/tree/master/AboutDefaultFirmware
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/releases

It looks like an attempt to get around Nordic/QMK licensing issues (are there any?) by creating an extra API layer. Everything nRF52-related went into a userspace app that exposes a set of wireless API functions at address 0xFDE00 (see [apidef.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/4d087223b43653d2557e59f4afbc356201e9d2b9/tmk_core/protocol/nrf/sdk15/apidef.h#L379-L398). 
Unfortunately it was closed source last time I checked and it's almost impossible to proxy because it only works with a fixed set of BMP pins, so you'd need to reimplement all the API from scratch. It's also incompatible with the Adafruit bootloader.

If you want it opensourced, bug sekigon here: https://discord.gg/MqufYtS

## References

* https://github.com/AndruPol/nrf52832-recover/issues/1 (nRF52 unlocking)
* https://github.com/blacksphere/blackmagic/issues/230 (unlocking with BMP)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader (Adafruit bootloader)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/joric/qmk/wiki (my nRF52 firmware for different keyboards)


