Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now.

* https://zmkfirmware.dev (official site)

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)

## Building

Note that nRFMicro and Jorne are officially supported now. Read official documentation here:

* https://zmkfirmware.dev/docs

There were some issues up to date (probably fixed):

* Flipped nRFMicro configuration doesn't seem to work, needs copying to the default definition file
* OLED screen in Jorne needs to be explicitly enabled with CONFIG_ZMK_DISPLAY=y

## Power profiler

See https://github.com/joric/nrfmicro/wiki/Batteries#zmk

## Jorne keyboard

You may download firmware binaries here (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual):

* https://github.com/joric/zmk/releases

### Shortcuts

ZMK doesn't turn off VCC on timeout so use RGB shortcut (OLED turns off too, because it's powered by the same VCC). To check if OLEDs work, enable RGB+VCC using a key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset (press reset to check if both RGB and OLED work at startup). OLED initialization is static in Zephyr so it only works on startup.

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

I used `CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y` setting to toggle VCC with RGB. See full keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap


![](https://kle-render.herokuapp.com/api/df19fba80500d1179dfda8c41b9f221a?zmk)

### Issues

There is also an open PR that'll tie both OLED and RGB underglow LEDs to sleep/idle but the moment ext power is cut the only way the oled is coming back it to reboot the board. So until the ssd1306 driver in Zephyr gets power management features that PR isn't likely going to be merged.

* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses (not merged)
* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys (merged locally):
* https://github.com/zmkfirmware/zmk/pull/547 global shorcut, helps with RGB sync (merged locally):

Build as (also see https://zmkfirmware.dev/docs/development/setup):

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_right
```

Video:

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

