Welcome to the nrfmicro wiki!

See project development status on the [[Status]] page.

## Disclaimer

There's almost no wiggle room on a double-layer board this size so I had to remap GPIO pins to the closest physical positions. I'm still figuring out the best layout and pin options. The rest of the schematic is taken from Adafruit Feather almost verbatim (it uses another module with another set of GPIO pins, see [[Alternatives]]):

* [Adafruit Feather schematic](https://cdn-learn.adafruit.com/assets/assets/000/068/545/original/circuitpython_nRF52840_Schematic_REV-D.png)

### Bluetooth reception issues

There are huge lag spikes on the upside-down mounted modules. Must be design and layout problems (Bluetooth antenna on the flipped module is [really](https://i.imgur.com/dWGVXNG.jpg) pretty much [blocked](https://i.imgur.com/mrwLPWA.jpg) from all sides), also there are no keepout areas. Check out my [reversible](https://github.com/joric/nrfmicro/tree/reversible/) design if your keyboard needs flipped module. You also might consider [soldering](https://i.imgur.com/pX2y39k.jpg) pigtail [antenna](https://i.imgur.com/GLDwP3F.jpg) to the module (it really helps). It does NOT depend on whether you're using an internal or external crystal (see [custom_board.h](https://github.com/joric/qmk_firmware/blob/nrf52-jian/keyboards/jian_ble/board/custom_board.h)).

## Pictures

![](https://i.imgur.com/PFd7AP7.jpg)

More pictures: https://imgur.com/a/zUSlpPi

## References

* https://github.com/sekigon-gonnoc/BLE-Micro-Pro (everything in Japanese, but check this out!)
* https://github.com/adafruit/Adafruit_nRF52_Bootloader
* [Adafruit Feather nRF52840 Express module reference schematics](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/downloads)
* [Adafruit Feather nRF52840 Express pinout (read carefully)](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/pinouts)
* https://github.com/jpconstantineau/BlueMicro_BLE (NRF52-Board firmware)
* https://github.com/jpconstantineau/NRF52-Board (NRF52-Board hardware)
* https://youtu.be/KDUTHB6yIeg


