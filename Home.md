Welcome to the nrfmicro wiki!

See project development status on the [[Status]] page.

## Disclaimer

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. The rest is taken from [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png) almost verbatim (see [[Alternatives]]), considering that E73-2G4M08S1C and MDBT50Q modules have different sets of pins.

## Issues

### Bluetooth reception issues

There is a huge lag on the upside-down mounted modules. Must be design and layout problems, there are no keepout areas and the Bluetooth antenna on the flipped module is [really](https://i.imgur.com/dWGVXNG.jpg) pretty much [blocked](https://i.imgur.com/mrwLPWA.jpg) from all sides. Check out my [reversible](https://github.com/joric/nrfmicro/tree/reversible/) design if your keyboard needs flipped module. You also might consider [soldering](https://i.imgur.com/pX2y39k.jpg) pigtail [antenna](https://i.imgur.com/GLDwP3F.jpg) to the module (it really helps). It does NOT depend on whether you're using an external crystal or [internal oscillator](https://github.com/joric/qmk_firmware/blob/nrf52-jian/keyboards/jian_ble/board/custom_board.h).

### No hardware USB/BT switch in the latest revision

You can hook up signal pin [P0.26 to SW1 via 10K resistor](https://i.imgur.com/TUCRSRN.jpg). See [[Jian-BLE]] firmware for the details.

## Pictures

![](https://i.imgur.com/PFd7AP7.jpg)

More pictures: https://imgur.com/a/zUSlpPi

## Video

[![](http://img.youtube.com/vi/KDUTHB6yIeg/0.jpg)](https://youtu.be/KDUTHB6yIeg)

## References

* [Adafruit Feather nRF52840 Express module reference schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/jpconstantineau/NRF52-Board (NRF52-Board hardware)
* https://redd.it/bby5y4 (Reddit post about nRFMicro)


