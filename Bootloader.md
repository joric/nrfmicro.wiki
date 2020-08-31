New E73 modules come clean without any bootloader and also write-protection locked. I'm using a standard [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases). You don't need to flash Nordic softdevice separately, it's already merged into the .hex file:

* [pca10056_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.2.11/pca10056_bootloader-0.2.11_s140_6.1.1.hex) for nRFMicro 0.01+ (all nRF52840-based boards)

You have to buy or make an SWD programmer to flash the bootloader. I use [Bluepill](https://www.aliexpress.com/item//32583160323.html) board with [Blackmagic](https://github.com/blacksphere/blackmagic) software but it's probably easier to get ST-LINK/V2 ([still needs upgrade](https://mvdlande.wordpress.com/2015/10/05/cmsis-dap-on-a-cheap-st-link-v2-mini-adapter)) or J-Link (e.g. Segger clone).

With this bootloader you can just press reset button twice (within 500ms interval), and copy firmware (.uf2) to the USB drive.

### SWD Programmer

To flash the bootloader you may need either J-Link or ST-LINK/V2 or the Bluepill board. Original J-Link is pretty expensive, generic ST-LINK/V2 [can't unlock nRF52](https://stackoverflow.com/a/52723152/1191438) so the only option left is Bluepill. Bluepill needs a one-time upgrade to the Blackmagic firmware (needs an external UART for that), but it's cheap and provides an additional virtual COM port for debugging.

* [Bluepill - STM32F103C8T6 ARM STM32 Minimum System Development Board](https://www.aliexpress.com/wholesale?catId=0&SearchText=STM32F103C8T6+ARM+STM32+board) ($1.56)
* [CP2102-based Micro USB to UART TTL Module](https://www.aliexpress.com/item//32650897782.html) ($0.98, if you don't have an UART adapter)

![](https://i.imgur.com/ds9N8w1.jpg)

To upgrade Bluepill, hook up an UART adapter first (A9 - RX, A10 - TX). Set Bluepill jumpers to bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0). Run STM32 Flash loader demonstrator, flash blackmagic_dfu.bin at offset 0x08000000 with "Erase all" option then flash blackmagic.bin at 0x08002000 with "Erase necessary pages" option. Don't forget to put jumpers back. Then unplug UART, plug in USB and update USB drivers with libusb from [Zadig](https://zadig.akeo.ie/) to get the ID mapped to the USB driver.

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

Target 1 is protected and "mon erase_mass" is the only available command on target 2. After erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52. COM5 in this example is the first virtual port in the device manager (the second port is UART for debugging).
Some Blackmagic versions mess up targets, try "att 1" instead of "att 2".

* Unlock: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"`
* Flash: `arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 1" –ex "load bootloader.hex"`
