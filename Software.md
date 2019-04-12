## Flashing Adafruit bootloader

You have to flash bootloader first, using SWD programmer before you could update userspace firmware via USB.

I'm using [feather_nrf52840_express_bootloader-0.2.10_s140_6.1.1.hex](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases).

### Unlocking nRF52

Modules arrive factory-locked, you have to unlock them first. You can use either standard J-Link or Blackmagic programmer. After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). You may refer to the Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example.

#### J-Link

`nrfjprog --recover`

#### Blackmagic 

`arm-none-eabi-gdb --batch -ex "target extended-remote <COM-port>" -ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"`

The magic behind it is that target 1 is protected and "mon erase_mass" is the only available command on target 2. And after erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52.

## Firmware update via USB

After flashing the bootloader press reset button twice within 500ms interval to boot to the UF2 Mass Storage device. You have to convert standard .hex firmware to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py).

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uc2 file to the Mass Storage device. The module will automatically reboot after firmware update.]

## Working firmware

This is very early alpha but it works:

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble
* https://youtu.be/7cxeZ5oJXlo

## References

* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)


