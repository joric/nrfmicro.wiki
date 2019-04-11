nRFMicro supposed to work with a modified Adafruit bootloader and BlueMicro firmware.
There's also QMK fork in progress.

## Flashing Adafruit bootloader

You have to flash bootloader first, using SWD programmer before you could update userspace firmware via USB.

### Unlocking the module

Module arrives factory-locked, you have to unlock it first to get access to it. You could use either standard J-Link and nrfjprog or [Blackmagic](https://github.com/joric/bluetosis/wiki/Uploading) programmer (Bluepill-based) and GDB 

#### J-Link

`nrfjprog --recover`

#### Blackmagic 

`arm-none-eabi-gdb.exe --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"`

(Considering COM5 is the first virtual COM-port.) The magic behind it is that "mon erase_mass" is the only available command on target 2. And after erasing with "mon erase_mass" on target 2, the next scan should recognise target 1 as Nordic nRF52.

## Uploading userspace firmware

Press reset button twice within 500ms interval to boot to the UF2 bootloader and start USB Mass Storage device.
You have to convert standard .hex firmware to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py).

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uc2 file to the USB Mass Storage device. The module will automatically reboot after firmware update update.

## References

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)


