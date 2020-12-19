New E73 modules sell clean without any bootloader and also write-protection locked. I'm using a standard [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases) for pca10056. You don't need to flash Nordic softdevice separately, it's already merged into the .hex file:

* [pca10056_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/pca10056_bootloader-0.2.11_s140_6.1.1.hex) for nRFMicro 0.01+ (all nRF52840-based boards)

With this bootloader you will be able to just press reset twice and drop .uf2 user firmware to the USB drive.

## SWD Programmers

To flash the bootloader you need either J-Link or ST-LINK/V2 or the Bluepill board. Original J-Link is pretty expensive, generic ST-LINK/V2 needs [CMSIS-DAP](https://stackoverflow.com/a/52723152/1191438) patch so the only cheap option left is Bluepill (with the Blackmagic probe firmware).

### Bluepill

Bluepill needs a one-time upgrade to the Blackmagic probe via UART adapter, but doesn't need OpenOCD and provides an extra virtual COM port for debugging.

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/wholesale?catId=0&SearchText=STM32F103C8T6+ARM+STM32+board) ($1.56)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98, if you don't have an UART adapter)

![](https://i.imgur.com/ds9N8w1.jpg)

#### Bluepill upgrade on Windows

* Hook up an UART adapter to Bluepill (A9 - RX pin, A10 - TX pin).
* Set Bluepill jumpers to the bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0).
* Plug in UART adapter to the computer. Download and run [STM32 Flash loader demonstrator](https://www.st.com/en/development-tools/flasher-stm32.html).
* Download to device [blackmagic_dfu.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic_dfu.bin) at offset 0x8000000 with "Global Erase" option.
* Download to device [blackmagic.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic.bin) at 0x8002000 with "Erase necessary pages" option.
* Put Bluepill jumpers back to the operational mode (BOOT0 jumper=0, BOOT1 jumper=0).
* Remove UART adapter, plug in Bluepill to the computer via its own onboard USB.
* Update USB drivers with libusb-win32 from [Zadig](https://zadig.akeo.ie/) (Options - List All Devices).

##### Possible issues

* https://github.com/joric/bluetosis/issues/13 (Bluepill is not accesible via UART, revision/resistor issue)
* https://github.com/joric/bluetosis/wiki/Uploading (MacOS/Linux setup and other SWD programmers)

If you rebuild the Blackmagic binaries they need to be stripped down to 57kb as [here](https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/) (only stm32f1 and nrf5x supported).

## Unlocking nRF52 and flashing bootloader

Power up nRFMicro from USB-C, plug in your selected programmer into the same computer (you need common ground), press and hold SWD and SWC pins (A5 is SWC, B14 is SWD on Bluepill) against nRFMicro pads on the back, then run commands.

First line is unlock, second line is flash (ST-LINK/V2 needs [CMSIS-DAP firmware upgrade](https://mvdlande.wordpress.com/2015/10/05/cmsis-dap-on-a-cheap-st-link-v2-mini-adapter) to unlock).

### J-Link

* Unlock: `nrfjprog --recover --log`
* Flash: `nrfjprog -f nrf52 --program bootloader.hex --sectorerase`

### ST-LINK/V2

* Unlock: `openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"`
* Flash: `openocd -f interface/stlink.cfg -f target/nrf52.cfg -c "gdb_flash_program enable" -c "gdb_breakpoint_override hard" -c "init" -c "reset halt" -c "flash write_image erase ./bootloader.hex"`

### Blackmagic

* Unlock: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 1" -ex "mon erase_mass"`
* Flash: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "file bootloader.hex" -ex "att 1" -ex "mon erase" -ex load`

Explanation: target 2 is protected and "mon erase_mass" is the only available command on target 1. After erasing with "mon erase_mass" on target 1, the next scan should recognize target 1 as Nordic nRF52. COM5 in this example is the first virtual port in the device manager (the second port is UART for debugging). Some versions mix targets up, try "att 2" instead of "att 1".

## Linux guide

(Taken from here: https://okke-formsma.github.io/blackmagic-on-a-bluepill.html)

To flash nrfmicro chips, you can use a bluepill with blackmagic installed.

The bluepill has some issues with wrong resistors (I had to change R3 on the bluepill from 100k to 10k ohm). The blackpill with stm32f103 processor does not have this problem, and is recommended. (Black Magic is not supported on blackpill 1.2 (stm32f401) or blackpill 2.0 (stm32f411) at this time.

* Connect the usb-to-uart converter to the bluemicro and set the bluemicro boot0 jumper to 1.
* Find the usb port that the converter is attached to
```
> dmesg | grep tty
[157210.247340] cp210x ttyUSB0: cp210x converter now disconnected from ttyUSB0
[157221.140041] usb 1-2: cp210x converter now attached to ttyUSB0
```
* Install the dfu. Run stm32loader.py on python2 with the pySerial package installed:
  `python2 stm32loader.py -p /dev/ttyUSB0 -ewv blackmagic_dfu.bin`
* Install the blackmagic firmware:
  `stm32flash -w blackmagic.bin /dev/ttyUSB0 -S 0x08002000`
* Set the jumper back to 0, disconnect the uart adapter, connect the bluepill to usb.
*Check if the blackmagic probe is recognized with lsusb.

## OTA updates

This bootloader can be used for OTA (Over The Air) wireless updates but I haven't tried that (it apparently would need a signed firmware package), see https://github.com/adafruit/Adafruit_nRF52_Bootloader

* `DFU = LOW and FRST = LOW`: Enter bootloader with OTA, to upgrade with a mobile application such as Nordic nrfConnect/Toolbox

You'd need to short two pins to ground, 0.12 is FRST and 0.11 is DFU in pca10056. Mind that 0.11 does not exist on E73 module so it would need recompiling the bootloader (look for BUTTON_1 in these files):

* https://github.com/adafruit/Adafruit_nRF52_Bootloader/src/boards/boards.h
* https://github.com/adafruit/Adafruit_nRF52_Bootloader/src/boards/pca10056/board.h

## Video

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

## References
* https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases
* https://mvdlande.wordpress.com/2015/10/05/cmsis-dap-on-a-cheap-st-link-v2-mini-adapter
* https://okke-formsma.github.io/blackmagic-on-a-bluepill.html
* https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/flashing-and-debugging-nrf5152-with-a-cheap-blackm