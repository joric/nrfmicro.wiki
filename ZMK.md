Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now.

* https://zmkfirmware.dev (official site)
* https://i.imgur.com/MejLW5f.jpg ([Jorne keyboard](https://github.com/joric/jorne/wiki) running ZMK on nRFMicro 1.3)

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

I've fixed and built new Jorne firmware with RGB enabled by default.

* https://github.com/joric/zmk/tree/jorne

ZMK does not support VCC power off on timeout so use RGB keyboard shortcut. I used CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y to toggle VCC along with RGB.
Toggle it using a key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset. Note that OLED turns off along with VCC bus so you'd need to enable RGB to turn OLED on. OLED only turns on on startup so VCC should be enabled in settings.

Build as so:

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
```

You may download firmware binaries here (this is for nRFMicro 1.3+):

* https://github.com/joric/zmk/releases

See keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

![](https://i.imgur.com/YyiTa67.jpg)

