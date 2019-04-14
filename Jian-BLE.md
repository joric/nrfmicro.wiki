Jian BLE is in very early alpha stage but it [works](https://youtu.be/7cxeZ5oJXlo) on nRFMicro.
You might also need [nRFMicro pinout](https://github.com/joric/nrfmicro/wiki/Hardware).
Also please read [Software](https://github.com/joric/nrfmicro/wiki/Software) article about building and uploading the software. Jian BLE repository:

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble

## Default layout

Adjust layer is activated by holding <kbd>Raise</kbd> and <kbd>Lower</kbd> simultaneously.
See the original [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f).

BLE and USB are enabled by default. You would like to restart advertising first.

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>AdvAll</kbd> restart advertising without whitelist.
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>UF2</kbd> open USB drive for firmware update

See [Jian BLE layout](http://www.keyboard-layout-editor.com/#/gists/3a6600e58e6d2e0e38c1bfa9e30988ec) for BLE shortcuts.
See [keymap.c](https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble/keymaps/default/keymap.c) for reference.
All shortcuts are subject to change in the future.

![](https://kle-render.herokuapp.com/api/3a6600e58e6d2e0e38c1bfa9e30988ec?3)

Slave half is symmetrical but unfortunately it doesn't respond to shortcuts before pairing.

## Pairing

Pairing is a little bit weird. **The init sequence is to turn on slave keyboard, erase all bonds on the master, run advertising without whitelist on the master, then pair master keyboard with the computer.**

**To reconnect master to the computer you need to restart advertising without whitelist yet again, it doesn't connect automatically.** Each time you powering on the keyboard you need to press shortcut that runs advertising (recent nrf52 QMK revision introduced a define that fixes that, `ENABLE_STARTUP_ADV_NOLIST`).

**If you're having problems with the slave keyboard bonding with the master keyboard, you need to erase bonds on the slave keyboard as well.** Press 3 first keys on row 0 on the slave keyboard while powering it on (it's thumb keys on Jian).
When halves are bonded there's no preferred order of powering them on, they will connect to each other anyway.

## Debugging

Every nrf52 keyboard automatically creates two virtual interfaces on a single USB port - USB HID and USB Serial for debugging. Use terminal at 115200 baud to debug. You can debug Master and Slave simultaneously using two USB cables and two ports.

Example output:

```
<info> app: Erase all bonds!
<info> app: Fast advertising.
<info> app: Slave keyboard is disconnected
<info> app: Scanning slave keyboard...
<info> app: Connected to the slave keyboard
```

## Status

### Works

* Master and Slave via BLE (slave bonding is still funky, needs a few tries and resets).
* Master via USB (wired communication via i2c is yet not tested)

### TODO

* CapsLock and other indicator LEDs
* Backlighting (flashes on init sequence for now, 3 times - master, 2 times - slave)
* Advanced keymap features and DIP switches
* RGB underglow

### Bluetooth reception issues

There's a huge lag on the master keyboard. Must be hardware problems (Bluetooth antenna on the flipped module is [really](https://i.imgur.com/dWGVXNG.jpg) pretty much [blocked](https://i.imgur.com/mrwLPWA.jpg) from all sides). Check out my [reversible](https://github.com/joric/nrfmicro/tree/reversible/) design if your keyboard needs flipped module. You also might consider [soldering](https://i.imgur.com/pX2y39k.jpg) pigtail [antenna](https://i.imgur.com/GLDwP3F.jpg) to the module (it really helps). It does NOT depend on whether you're using an internal or external crystal (see [custom_board.h](https://github.com/joric/qmk_firmware/blob/nrf52-jian/keyboards/jian_ble/board/custom_board.h)).

## Pictures

![](https://i.imgur.com/5LyeVvp.jpg)

More pictures: https://imgur.com/a/zUSlpPi

## References

* https://github.com/joric/qmk_firmware/tree/nrf52-jian/keyboards/jian_ble
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (please read this)
* https://github.com/KGOH/qmk_firmware/tree/dev_branch/keyboards/jian
* https://github.com/joric/nrfmicro