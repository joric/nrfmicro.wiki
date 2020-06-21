My take on open-sourcing the BLE-Micro-Pro "Default Firmware" bootloader

* https://github.com/joric/qmk_bmpapi (monolithic experimental version, will be deleted eventually)
* https://github.com/joric/bmpapi (closed source for now)

This firmware is based on the [dev/ble_micro_pro](https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro)
branch and my version of the BLE-Micro-Pro "Default Firmware" binary blob (BMPAPI) ported from [nrf52 branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52), but instead of using a separate
binary blob I'm building everything as a single uf2 file, at least for now, it's much easier
to test and debug on initial stages. What it currently does:

* adds [bmpapi](https://github.com/joric/qmk_bmpapi/tree/master/tmk_core/protocol/nrf/bmpapi) folder with all the Nordic SDK-dependent code
* modifies [nrf.mk](https://github.com/joric/qmk_bmpapi/blob/master/tmk_core/nrf.mk) to add Nordic SDK files to the compilation
* modifies [apidef.h](https://github.com/joric/qmk_bmpapi/blob/master/tmk_core/protocol/nrf/sdk15/apidef.h) so `BMPAPI` is an extern symbol and not `0xFDE00`
* modifies [bmp.c](https://github.com/joric/qmk_bmpapi/blob/master/tmk_core/protocol/nrf/bmp.c) to add `bmpapi_init()` call, filling the `BMPAPI` structure

### Works

Almost nothing works so far, except very basic things:

* Pointers to functions are filled, firmware compiles and runs, doesn't crash
* ws2812-based RGB strip, built in [nRFMicro](https://github.com/joric/nrfmicro/wiki) status LED
* virtual COM port via USB, microshell and dfu handler

### Todo

Almost everything, starting from BLE transport and JSON configs on the USB drive

### Build

```cmd
make git-submodule
export NRFSDK15_ROOT=/mnt/c/SDK/nRF5_SDK_15.0.0_a53641a && make ble_micro_pro:default
python uf2conv.py ./build/ble_micro_pro_default.hex -c -f 0xADA52840
```

## BLE-Micro-Pro "Default Firmware" blob

There's a [dev/ble_micro_pro](https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro) QMK branch 
(based on [nRF52 branch](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52)) that
reads json layouts from the USB drive.
It looks like an attempt to weasel out of the Nordic/QMK licensing issues (are there any?) by packing everything nRF52-related into 
a binary blob that exposes a set of wireless API functions at address 0xFDE00
(see [apidef.h](https://github.com/sekigon-gonnoc/qmk_firmware/blob/4d087223b43653d2557e59f4afbc356201e9d2b9/tmk_core/protocol/nrf/sdk15/apidef.h#L379-L398)).
This branch has slightly better chances for merging into QMK than nrf52 branch.
Zvekr@QMK said [it's totally one way to do it](https://discord.com/channels/440868230475677696/473506116718952450/689251337149481071).

The binary blob is distributed as UF2 and it's called "[BLE Micro Pro Bootloader](https://github.com/sekigon-gonnoc/BLE-Micro-Pro/releases)".
Unfortunately it was closed source last time I checked and it's almost impossible to proxy
because it works with a fixed set of [BLE-Micro-Pro](https://github.com/sekigon-gonnoc/BLE-Micro-Pro) pins, so you'd need to reimplement it from scratch.
If you want it opensourced, bug sekigon here: https://discord.gg/MqufYtS.

As of May 2020 I have no idea if sekigon is going to opensource this closed source blob. I can't even tell if he has slightest intention to do so or not. As a speculation there could be another QMK inside it. It duplicates so much stuff it ends up with its own matrix/encoder/etc implementation.


## References

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro (BMPAPI branch)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (original nRF52 branch)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (Documentation in Japanese)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro/releases ("bootloader" releases)
* https://github.com/joric/nrfmicro/wiki/Software (nRFMicro documentation)
