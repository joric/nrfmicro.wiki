With Circuitpython it's possible to make your keyboard configuration without recompiling, by editing text files on the USB drive.

## Downloads

Download nRFMicro binary here (I [forked](https://github.com/joric/circuitpython) the repository but haven't submitted the PR just yet), just drop it to the USB drive:

* [adafruit-circuitpython-nrfmicro-en_US-6.0.0-beta.2.uf2](https://github.com/joric/circuitpython/releases/download/nrfmicro/adafruit-circuitpython-nrfmicro-en_US-6.0.0-beta.2.uf2) (includes precompiled BLE/HID/OLED/Neopixel modules)

You will also need the font file for the OLED screen (put it into the root directory after the firmware update):

* https://github.com/adafruit/Adafruit_CircuitPython_framebuf/raw/master/examples/font5x8.bin

## Building

### nRFMicro

(You don't really need to build anything, just download the circuitpython binary above.)

```bash
git clone https://github.com/joric/circuitpython
cd circuitpython
git checkout nrfmicro
git submodule sync
git submodule update --init
sudo apt install gettext
make -C mpy-cross
cd ports/nrf
make BOARD=nrfmicro
```

Binary is saved to `ports/nrf/build-nrfmicro/firmware.uf2`. Configuration is in `ports/nrf/boards/nrfmicro` (I added more pins and removed XTAL requirement). This binary is basically chip-agnostic for all nRF52840-based boards, all pins are available.

```python
Adafruit CircuitPython 6.0.0-beta.2-dirty on 2020-10-14; nrfmicro with nRF52840
>>> import board
>>> dir(board)
['__class__', 'AIN0', 'AIN2', 'AIN5', 'AIN7', 'I2C', 'LED', 'MISO', 'MOSI', 'NFC1', 'NFC2', 'P0_01', 'P0_02',
'P0_03', 'P0_04', 'P0_05', 'P0_06', 'P0_07', 'P0_08', 'P0_09', 'P0_10', 'P0_11', 'P0_12', 'P0_13', 'P0_14',
'P0_15', 'P0_16', 'P0_17', 'P0_18', 'P0_19', 'P0_20', 'P0_21', 'P0_22', 'P0_23', 'P0_24', 'P0_25', 'P0_26',
'P0_28', 'P0_29', 'P0_30', 'P0_31', 'P1_00', 'P1_01', 'P1_02', 'P1_03', 'P1_04', 'P1_05', 'P1_06', 'P1_07',
'P1_08', 'P1_09', 'P1_10', 'P1_11', 'P1_12', 'P1_13', 'P1_14', 'P1_15', 'RX', 'SCK', 'SCL', 'SDA', 'SPI',
'TX', 'UART', 'VCC_OFF', 'VOLTAGE_MONITOR']

>>> help('modules')
__main__          adafruit_ble/services/standard/device_info            audiopwmio        pwmio
_bleio            adafruit_ble/services/standard/hid  binascii          random
_os               adafruit_ble/uuid/__init__          bitbangio         re
_pixelbuf         adafruit_bus_device/__init__        board             rgbmatrix
_time             adafruit_bus_device/i2c_device      builtins          rotaryio
adafruit_ble/__init__               adafruit_bus_device/spi_device      busio             rtc
adafruit_ble/advertising/__init__   adafruit_framebuf collections       sdcardio
adafruit_ble/advertising/adafruit   adafruit_hid/__init__               digitalio         sharpdisplay
adafruit_ble/advertising/apple      adafruit_hid/consumer_control       displayio         storage
adafruit_ble/advertising/standard   adafruit_hid/consumer_control_code  errno             struct
adafruit_ble/attributes/__init__    adafruit_hid/gamepad                fontio            supervisor
adafruit_ble/characteristics/__init__                 adafruit_hid/keyboard               framebufferio     sys
adafruit_ble/characteristics/float  adafruit_hid/keyboard_layout_us     gamepad           terminalio
adafruit_ble/characteristics/int    adafruit_hid/keycode                gc                time
adafruit_ble/characteristics/stream adafruit_hid/mouse                  io                touchio
adafruit_ble/characteristics/string adafruit_ssd1306  json              ulab
adafruit_ble/services/__init__      aesio             math              usb_hid
adafruit_ble/services/circuitpython analogio          microcontroller   usb_midi
adafruit_ble/services/microbit      array             micropython       utils/font_to_bin
adafruit_ble/services/midi          audiobusio        neopixel          vectorio
adafruit_ble/services/nordic        audiocore         neopixel_write    watchdog
adafruit_ble/services/sphero        audiomixer        os
adafruit_ble/services/standard/__init__               audiomp3          pulseio
Plus any modules on the filesystem
```

### nice!nano

Note that nice!nano already has its own binary hosted here: https://circuitpython.org/board/nice_nano (see [PR #3017](https://github.com/adafruit/circuitpython/pull/3017)). The pinout is slightly different (see [[Pinout]]) e.g. SCL and SDA pins are 17/20 not 15/17 as on nRFMicro and LED is not 1.10. You may compare configurations side by side in pins.c files: [nice_nano/pins.c](https://github.com/adafruit/circuitpython/blob/master/ports/nrf/boards/nice_nano/pins.c), [nrfmicro/pins.c](https://github.com/joric/circuitpython/blob/nrfmicro/ports/nrf/boards/nrfmicro/pins.c).

```python
Adafruit CircuitPython 6.0.0-beta.2 on 2020-10-05; nice!nano with nRF52840
>>> import board
>>> dir(board)
['__class__', 'AIN0', 'AIN2', 'AIN5', 'AIN7', 'BAT_VOLT', 'I2C', 'LED', 'MISO', 'MOSI', 'NFC1', 'NFC2', 'P0_02',
'P0_04', 'P0_06', 'P0_08', 'P0_09', 'P0_10', 'P0_11', 'P0_12', 'P0_13', 'P0_15', 'P0_17', 'P0_20', 'P0_22', 'P0_24',
'P0_26', 'P0_29', 'P0_31', 'P1_00', 'P1_01', 'P1_02', 'P1_04', 'P1_06', 'P1_07', 'P1_11', 'P1_13', 'P1_15',
'RX', 'SCK', 'SCL', 'SDA', 'SPI', 'TX', 'UART', 'VCC_OFF']

>>> help('modules')
__main__          bitbangio         math              storage
_bleio            board             microcontroller   struct
_os               builtins          micropython       supervisor
_pixelbuf         busio             neopixel_write    sys
_time             collections       os                terminalio
aesio             digitalio         pulseio           time
analogio          displayio         pwmio             touchio
array             errno             random            ulab
audiobusio        fontio            re                usb_hid
audiocore         framebufferio     rgbmatrix         usb_midi
audiomixer        gamepad           rotaryio          vectorio
audiomp3          gc                rtc               watchdog
audiopwmio        io                sdcardio
binascii          json              sharpdisplay
Plus any modules on the filesystem
```

### Frozen modules

It's MUCH faster to run your modules from the Circuitpython binary rather than from the filesystem.
They also require MUCH less RAM.

* https://learn.adafruit.com/building-circuitpython/adding-frozen-modules

Basically what I did is modified `mpconfigboard.mk`:
```mk
USB_VID = 0x239A
USB_PID = 0x80B4
USB_PRODUCT = "nrfmicro"
USB_MANUFACTURER = "joric"

MCU_CHIP = nrf52840

INTERNAL_FLASH_FILESYSTEM = 1

FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_BLE
FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_HID
FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_BusDevice
FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_NeoPixel
FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_SSD1306
FROZEN_MPY_DIRS += $(TOP)/frozen/Adafruit_CircuitPython_framebuf
```
And cloned a couple of missing repositories into the /frozen folder:

```bash
cd ~/circuitpython/frozen
git submodule add https://github.com/adafruit/Adafruit_CircuitPython_SSD1306
git submodule add https://github.com/adafruit/Adafruit_CircuitPython_framebuf
```
Then build as usual and you would have a build that doesn't need external modules.

You can also precompile your keyboard-related code this way (KMK firmware does that already).

## Modules

You can use `help('modules')` in the python prompt to list all the available modules.

To add external modules, download 6.x bundle from https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases and copy files to internal USB drive (you can find font5x8.bin in the examples folder). You could also use [Circup](https://github.com/adafruit/circup).

(nRFMicro build already includes those modules, no need to add them.)

* /lib/adafruit_ble
* /lib/adafruit_hid
* /lib/adafruit_bus_device
* /lib/adafruit_framebuf.mpy
* /lib/adafruit_ssd1306.mpy
* /lib/neopixel.mpy
* /font5x8.bin

![disk structure](https://i.imgur.com/VszhdzD.png)

## Debugging

Put the main code into `code.py` file on the USB drive root. All changes apply instantly after saving the file, no reset needed.
To debug you just connect to virtual COM port at 115200, and use Ctrl+C to break and/or Ctrl+D to reload and read the messages.

![debugging](https://i.imgur.com/dR5yw2C.png)

## Examples

### Keyboard example

A minimal code that runs OLED, RGB, BLE, USB and key matrix and doesn't weight a ton:

* https://gist.github.com/joric/327fafcf40a8a8ccb93c9b7eb631100b

### Blink
```python
import time
import board
from digitalio import DigitalInOut, Direction, Pull

led = DigitalInOut(board.P1_10) # blue led
led.direction = Direction.OUTPUT

while True:
    led.value = True
    time.sleep(0.5)
    led.value = False
    time.sleep(0.5)
```

### OLED

```python
import adafruit_ssd1306
import board
import busio

i2c = busio.I2C(board.SCL, board.SDA)
oled = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

oled.fill(0)
oled.text("hello world", 0, 0, 1)
oled.show()
```

### RGB
```python
import neopixel
import time

leds = 6
pixels = neopixel.NeoPixel(board.P0_06, leds, auto_write=False)
for i in range(leds):
    pixels[i] = (0, 0, 32)
    time.sleep(0.1)
    pixels.show()
for i in range(leds):
    pixels[i] = (0, 0, 0)
    time.sleep(0.1)
    pixels.show()
```

## Keyboard firmware

### python-keyboard firmware

There's a lightweight firmware that boots relatively fast:

* https://github.com/makerdiary/python-keyboard

I've made a branch that runs on nrfmicro, working on it (you can copypaste pieces from there):

* https://github.com/joric/python-keyboard/tree/nrfmicro

### KMK firmware

There's keyboard firmware (in progress) that uses Circuitpython (no BLE support at the moment, just USB and UART via TRRS):

* https://github.com/KMKfw/kmk_firmware

Unfortunately bluetooth version eats through 256K of RAM now and doesn't seem to work. You can try editing .py files on the USB drive but it's better to compile to save some RAM. Use `make compile` to build it (you will need circuitpython compiler from circuitpython package, built in the make -C mpy-cross stage). If you see `maximum recursion depth exceeded` that means you ran out of RAM. Try editing boot.py or something (e.g 2048+2048).

There's a new branch that runs wireless split keyboards over a single bluetooth HID:

* https://github.com/KMKfw/kmk_firmware/tree/topic-splits

You can also try the following (you will need OLED libraries in your /lib directory, see examples above).

Mind that the firmware is super slow (needs 10 seconds to boot) so be patient.

* kmk (put compiled kmk firmware files from the repository to the kmk folder)
* [main.py](https://gist.github.com/joric/ee3e218332378fcde17bace25f0a78a7) (put to the root folder)
* [jorne.py](https://gist.github.com/joric/62ebb43e18a79edde545121d669130aa) (put to the root folder)

The result looks like this:

![](https://i.imgur.com/4VwBCxg.jpg)

## Hiding USB drive on boot

Looks like it's still a feature in progress. Micropython has pyb module that you can use in `boot.py` to hide MSC:

```python
import pyb
#pyb.usb_mode('VCP+MSC') # act as a serial and a storage device
pyb.usb_mode('VCP+HID') # act as a serial device and a mouse
```

Circuitpython has no pyb or machine modules. This feature while useful is not critical because wireless keyboards are usually not connected to USB.

* https://github.com/adafruit/circuitpython/issues/1015 (enable/disable msc on boot, in progress)
* https://learn.adafruit.com/circuitpython-essentials/circuitpython-storage (how to use boot.py)
* https://forums.adafruit.com/viewtopic.php?f=60&t=163825 (how to hide msc on boot)

## References

* https://github.com/adafruit/circuitpython/
* https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases
* https://circuitpython.org/board/nice_nano/
* https://github.com/KMKfw/kmk_firmware
* https://github.com/makerdiary/python-keyboard