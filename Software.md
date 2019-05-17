## Adafruit bootloader

You have to get SWD programmer to flash bootloader before you could update userspace firmware via USB.
I recommend [Bluepill](https://www.aliexpress.com/item//32583160323.html) board with [Blackmagic](https://github.com/blacksphere/blackmagic) software and [Feather nRF52840 Express Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases).

### Unlocking nRF52

Modules arrive factory-locked, you have to unlock them first. You can use either standard J-Link, ST-Link with the latest OpenOCD (untested) or Blackmagic programmer (recommended).

#### J-Link

`nrfjprog --recover --log`

#### ST-Link

`openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"`

#### Blackmagic 

Considering COM5 is the first virtual port:
```
arm-none-eabi-gdb --batch -ex "target extended-remote \\.\COM5" -ex "mon swdp_scan" ^
-ex "att 2" -ex "mon erase_mass"
```

(Target 1 is protected and "mon erase_mass" is the only available command on target 2, after erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52.)

### Flashing bootloader

After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). See Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example. You don't need to flash Softdevice, it's already merged with the bootloader. You can also flash userspace firmware this way but now you can use USB updates.

### Firmware update via USB

After flashing the bootloader press reset button twice within 500ms interval to boot to the UF2 Mass Storage device. You have to convert standard .hex firmware to the UF2 format, using [uf2conv.py](https://github.com/Microsoft/uf2/blob/master/utils/uf2conv.py).

`uf2conv.py firmware.hex -c -f 0xADA52840`

Then just copy the resulting flash.uf2 file to the Mass Storage device. The module will automatically reboot after firmware update.

## Keyboard firmware

Keyboard firmware is based on sekigon's nrf52 QMK Fork:

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52

### Building keyboard firmware

You can build nrf52 QMK fork as so (paths are WSL-compatible):

```
make git-submodule
export NRFSDK15_ROOT=/mnt/c/SDK/nRF5_SDK_15.0.0_a53641a
make ergo42_ble/master
make ergo42_ble/slave
```

You might need to patch the makefile tmk_core/nrf.mk beforehand if you're using WSL:
```
-CC = arm-none-eabi-gcc
+CC = arm-none-eabi-gcc -std=c99
```

And get rid of wchar_t size warnings:
```
#  LDFLAGS += -L. $(NRFLIB)
+ LDFLAGS += -Wl,--no-wchar-size-warning
```

You have to flash Master and Slave firmwares separately, there's no unified firmware for both halves.

### Jian BLE

There's a separate [[Jian-BLE]] article about working firmware for nRFMicro and Jian keyboard.

## nRFMicro pinout

nRFMicro | ProMicro | Left | Right | ProMicro | nRFMicro
:----:|:----:|:----:|:----:|:----:|:----:
P0.6  |D3    |PIN1  |PIN24 |RAW   |RAW
P0.8  |D2    |PIN2  |PIN23 |GND   |GND
GND   |GND   |PIN3  |PIN22 |RST   |P0.18
GND   |GND   |PIN4  |PIN21 |VCC   |VCC
P0.15 |D1    |PIN5  |PIN20 |F4    |P0.30
P0.17 |D0    |PIN6  |PIN19 |F5    |P0.31
P0.20 |D4    |PIN7  |PIN18 |F6    |P0.29
P0.13 |C6    |PIN8  |PIN17 |F7    |P0.2
P0.24 |D7    |PIN9  |PIN16 |B1    |P1.13
P0.9  |E6    |PIN10 |PIN15 |B3    |P0.3
P0.10 |B4    |PIN11 |PIN14 |B2    |P0.28
P1.6  |B5    |PIN12 |PIN13 |B6    |P1.11

### nRFMicro service pins

* P1.10 - BLUE_LED
* P0.18 - RESET
* P1.00 - SWO
* P1.02 - DFU

## References

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)


