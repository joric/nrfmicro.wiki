Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now.

* https://zmkfirmware.dev (official site)

## Repositories

* https://github.com/zmkfirmware/zmk (official ZMK repository)

## Building

Note that nRFMicro and Jorne are officially supported now. Read official documentation here:

* https://zmkfirmware.dev/docs

## Power profiler

See https://github.com/joric/nrfmicro/wiki/Batteries#zmk

## Jorne keyboard

### Downloads

You may download firmware binaries here (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual)

* https://github.com/joric/zmk/releases (last update 5 Feb. 2020)

### Shortcuts

RGBTOG currently toggles VCC as well (`CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y`). There's no sleep mode or lock shortcuts in ZMK just yet, sleep mode as automatic (15 minutes). 

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

See full keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

### Issues

* VCC management seems fine with the latest ZMK, no leak, checked with 26 LEDs per each half, but it needs manual turning off with a shortcut (currently it's tied to RGBTOG). Key matrix still works even with VCC off, it only turns off OLED and RGB.
* If keyboard hangs up and does not reconnect try waking it up with a hardware or software reset (Adjust + WinKey).
* OLED initialization is static in Zephyr so it only works if VCC is enabled on startup. To check if OLEDs work, enable RGB+VCC using RGBTOG key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset.
* Sometimes it hangs on wake up from deep sleep. This PR should fix that: https://github.com/zmkfirmware/zmk/pull/675
* It's hard to tell if RGB is off or set to min brightness, related PR: https://github.com/zmkfirmware/zmk/pull/669
* RGB is sometimes out of sync, the latest locality work fixes that: https://github.com/zmkfirmware/zmk/pull/547

### Patches

Jorne RGB fork:

* https://github.com/joric/zmk/tree/jorne

Merged patches:

* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys, e.g. shift + backspace
* https://github.com/zmkfirmware/zmk/pull/547 "locality patch", helps with RGB sync on both halves

There's also a PR that ties VCC into sleep status but the only way the OLED is coming back after turning off is to reboot the board. So until the ssd1306 driver in Zephyr gets power management features that PR isn't likely going to be merged.

* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses (not merged)

There's still a problem with OLED re-initialization, wait for the updated Zephyr ssd1306 driver.

Build as so:

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_right
```

Also see https://zmkfirmware.dev/docs/development/setup for how to set up Zephyr.

### Video

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

