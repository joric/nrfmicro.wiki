## Flashing Adafruit bootloader

You have to get SWD programmer to flash bootloader before you could update userspace firmware via USB.
I recommend [Bluepill Blackmagic board](https://github.com/joric/bluetosis/wiki/Uploading) and [Feather nRF52840 Express Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases).

### Unlocking nRF52

Modules arrive factory-locked, you have to unlock them first. You can use either standard J-Link, ST-Link with the latest OpenOCD (untested) or Blackmagic programmer.

#### J-Link

`nrfjprog --recover`

#### ST-Link

`openocd -d2 -f interface/cmsis-dap.cfg -f target/nrf52.cfg -c "nrf52.dap apreg 1 0x04 0x01"`

#### Blackmagic 

`arm-none-eabi-gdb --batch -ex "target extended-remote <COM-port>" -ex "mon swdp_scan" -ex "att 2" -ex "mon erase_mass"`

(Target 1 is protected and "mon erase_mass" is the only available command on target 2, after erasing with "mon erase_mass" on target 2, the next scan should recognize target 1 as Nordic nRF52.)


### Flashing bootloader

After unlocking the module you can flash Adafruit bootloader the standard way (via SWD). See Bluetosis [Uploading](https://github.com/joric/bluetosis/wiki/Uploading) article for example. You don't need to flash Softdevice, it's already merged with the bootloader. You can also flash userspace firmware this way but now you can use USB updates.

## Firmware update via USB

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

You have to flash Master and Slave firmwares separately, there's no unified firmware for both halves.

### Jian BLE

This is very early alpha but it [works](https://youtu.be/7cxeZ5oJXlo) on nRFMicro:

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble

You might also need nRFMicro pinout:

* https://github.com/joric/nrfmicro/wiki/Hardware

### Pairing

Pairing is a little bit weird. The init sequence is to erase all bonds first, then run advertising without whitelist.

**To reconnect master you need to run advertising without whitelist yet again, it doesn't connect automatically.**
So, every time you powering on the keyboard or the computer you need to press shortcut that runs advertising.
**Upd.** There's a define that helps, `#define ENABLE_STARTUP_ADV_NOLIST` but it probably doesn't help on powering on the computer.

Also there's a huge lag on the master keyboard. Must be hardware problems (Bluetooth antenna on the flipped module is really pretty much [blocked](https://i.imgur.com/5LyeVvp.jpg) from all sides). Check out my [reversible](https://github.com/joric/nrfmicro/tree/reversible/) design if your keyboard need the module flipped. You also might consider soldering pigtail antenna to the module.

**If you're having problems with pairing to the slave keyboard, you need to erase bonds on the slave keyboard as well.**
To reset bonds on the slave keyboard, press all 3 first keys on row 0 while powering on (it's modifier keys on Jian).
When halves are bonded there's no preferred order of powering them on, they will connect to each other anyway.

### Default layout

Adjust layer is activated by holding <kbd>Raise</kbd> and <kbd>Lower</kbd> simultaneously.
See original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f).

BLE and USB are enabled by default. You would like to restart advertising first.

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>AdvAll</kbd> restart advertising without whitelist.
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>UF2</kbd> open USB drive for firmware update

See [Jian BLE layout](http://www.keyboard-layout-editor.com/#/gists/3a6600e58e6d2e0e38c1bfa9e30988ec) for BLE shortcuts.
See [keymap.c](https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble/keymaps/default/keymap.c) for reference.
All shortcuts are subject to change in the future.

![](https://kle-render.herokuapp.com/api/3a6600e58e6d2e0e38c1bfa9e30988ec?3)

### Debugging

Every nrf52 keyboard creates two USB interfaces - USB HID and USB Serial for debugging.
Use terminal at 115200 baud to debug. You can debug Master and Slave simultaneously using two USB cables and two ports.

Example output:

```
<info> app: Erase all bonds!
<info> app: Fast advertising.
<info> app: Slave keyboard is disconnected
<info> app: Scanning slave keyboard...
<info> app: Connected to the slave keyboard
```

### Status

#### Works

* Master and Slave via BLE (slave bonding is still funky, needs a few tries and resets).
* Master via USB (wired communication via i2c is yet not tested)

#### TODO

* CapsLock and other indicator LEDs
* Backlighting (flashes on init sequence for now, 3 times - master, 2 times - slave)
* Advanced keymap features and DIP switches
* RGB underglow

## References

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52 (nRF5x QMK platform)
* https://github.com/joric/qmk_firmware/tree/nrf52 (my fork, working on it!)
* https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)


