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

## Jorne keyboard

I've fixed and built new Jorne firmware with RGB enabled by default.

You may download firmware here (this is for nRFMicro 1.3+):

* https://github.com/joric/zmk/releases/download/jorne/jorne_left_nrfmicro_13_rgb.uf2
* https://github.com/joric/zmk/releases/download/jorne/jorne_right_nrfmicro_13_rgb.uf2

See keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

You may also download standard firmware with RGB and OLED disabled by default:

* https://github.com/joric/zmk/releases/download/jorne/jorne_left_nrfmicro_13.uf2
* https://github.com/joric/zmk/releases/download/jorne/jorne_right_nrfmicro_13.uf2

There's no VCC power saving at the moment so I used CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y to toggle VCC with RGB.

Build as so:

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
```

![](https://i.imgur.com/YyiTa67.jpg)

## Power profiler

See https://github.com/joric/nrfmicro/wiki/Batteries#zmk
