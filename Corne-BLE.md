## Status

Got [Jorne](https://github.com/joric/crkbd/tree/jorne) (Corne with an extra key) PCBs from JLCPCB, assembled wired version, everything seems to work fine. BLE firmware (compatible with original Corne) in progress:

* https://github.com/joric/qmk_firmware/tree/nrf52-jorne/keyboards/jorne_ble

I've also spent about 20 minutes to make a Crkbd logo changer script, can be useful:

* https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/lib/crkbd_logo_converter.py

### Works

* Bluetooth master/slave, pairing, resetting bonds (hold 3 thumb keys on power on)
* OLED (see https://github.com/sekigon-gonnoc/qmk_firmware/pull/13)

### TODO

* Underglow (only works on master and no eeprom, press LRST and then LSMOD for RGB modes)

## Debugging

You can use QMK nRF52 virtual serial port for debugging nRFMicros. It runs when you plug in the USB cable (see device manager for the list of COM ports), prints debug commands, runs interactive microshell and generally makes your life easier. Send "dfu\n" to reboot into a bootloader mode and upload new firmware (you may override `bootloader_jump()` with `sd_power_gpregret_set(0, DFU_MAGIC_UF2_RESET)` to run UF2 drive). Send "help\n" for the list of available commands.

```
>help
reset   Reset system
adv     Start advertising
dfu     Jump to bootloader
show    Show bonded devices
del     Delete bond information
help    Show this message
```

## Video

[![](http://img.youtube.com/vi/JKPftgYVeUQ/0.jpg)](https://youtu.be/JKPftgYVeUQ)

## Pictures

* https://imgur.com/a/T2GXaLw

## References

* https://github.com/foostan/crkbd (original Corne keyboard)
* https://github.com/joric/crkbd/tree/jorne (debug version - no firmware, no plates, no cases)