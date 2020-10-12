With Circuitpython it's possible to make your keyboard configuration without recompiling, by editing text files on the USB drive.

Keyboard firmware is still in very early stages, there's no wireless split support just yet. Hope someone bridges the gap.

## Downloads

Download nRFMicro binary here (I forked the repository but haven't submitted the PR just yet), just drop it to the USB drive:

* https://github.com/joric/circuitpython/releases/download/nrfmicro/adafruit-circuitpython-nrfmicro-en_US-6.0.0-beta.1.uf2

Note that nice!nano already has its own binary hosted here: https://circuitpython.org/board/nice_nano (see [PR #3017](https://github.com/adafruit/circuitpython/pull/3017)), it was used as a base. The pinout is slightly different (see [[Pinout]]) e.g. SCL and SDA pins are 17/20 not 15/17 as on nRFMicro and LED is not 1.10. You may compare configurations side by side in pins.c files: [nice_nano/pins.c](https://github.com/adafruit/circuitpython/blob/master/ports/nrf/boards/nice_nano/pins.c), [nrfmicro/pins.c](https://github.com/joric/circuitpython/blob/nrfmicro/ports/nrf/boards/nrfmicro/pins.c).

## Building

(You don't really need to build anything, just download the appropriate circuitpython binary above.)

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
>>> import board
>>> dir(board)
['__class__', 'AIN0', 'AIN2', 'AIN5', 'AIN7', 'I2C', 'LED', 'MISO', 'MOSI', 'NFC1', 'NFC2', 'P0_01', 'P0_02',
'P0_03', 'P0_04', 'P0_05', 'P0_06', 'P0_07', 'P0_08', 'P0_09', 'P0_10', 'P0_11', 'P0_12', 'P0_13', 'P0_14',
'P0_15', 'P0_16', 'P0_17', 'P0_18', 'P0_19', 'P0_20', 'P0_21', 'P0_22', 'P0_23', 'P0_24', 'P0_25', 'P0_26',
'P0_28', 'P0_29', 'P0_30', 'P0_31', 'P1_00', 'P1_01', 'P1_02', 'P1_03', 'P1_04', 'P1_05', 'P1_06', 'P1_07',
'P1_08', 'P1_09', 'P1_10', 'P1_11', 'P1_12', 'P1_13', 'P1_14', 'P1_15', 'RX', 'SCK', 'SCL', 'SDA', 'SPI',
'TX', 'UART', 'VCC_OFF', 'VOLTAGE_MONITOR']
```

## Modules

To add modules, download 5.x bundle from https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases and copy files to internal USB drive (you can find font5x8.bin in the examples folder). Keyboard firmware needs a basic set of modules:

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

You can try the following (you will need OLED libraries in your /lib directory, see examples above).

Mind that the firmware is super slow (needs 10 seconds to boot) so be patient.

/kmk:
Put (compiled) kmk firmware files there in the kmk folder.

/main.py:

```python
from jorne import KMKKeyboard
from kmk.keys import KC, make_key

keyboard = KMKKeyboard()
keyboard.rgb_config['num_pixels'] = 6

_______ = KC.TRNS
XXXXXXX = KC.NO

LOWER = KC.MO(2)
RAISE = KC.MO(3)
ADJUST = KC.MO(4)


RGB_RST = KC.RGB_TOG
RGB_TOG = KC.RGB_TOG

rgb_modes = ['static','breathing','breathing_rainbow','rainbow','swirl','knight']
rgb_mode = 0

def next_rgb_mode(*args, **kwargs):
    global rgb_mode
    keyboard.pixels.animation_mode = rgb_modes[rgb_mode]
    rgb_mode = (rgb_mode + 1) % len(rgb_modes)

RGB_MOD = make_key(on_press=next_rgb_mode)

keyboard.keymap = [
  [  #QWERTY
      KC.TAB,  KC.Q,    KC.W,    KC.E,    KC.R,    KC.T,                         KC.Y,    KC.U,    KC.I,    KC.O,   KC.P,  KC.BSPC,\
      KC.LCTL, KC.A,    KC.S,    KC.D,    KC.F,    KC.G,                         KC.H,    KC.J,    KC.K,    KC.L, KC.SCLN, KC.QUOT,\
      KC.LSFT, KC.Z,    KC.X,    KC.C,    KC.V,    KC.B,                         KC.N,    KC.M, KC.COMM,  KC.DOT, KC.SLSH, KC.RSFT,\
                                          RAISE,   KC.SPC,  LOWER,      KC.ENT,  RAISE,  KC.RALT,
  ],
  [  #LOWER
      KC.ESC,  KC.N1,   KC.N2,   KC.N3,   KC.N4,   KC.N5,                        KC.N6,   KC.N7,   KC.N8,   KC.N9,   KC.N0, KC.BSPC,\
      KC.LCTL, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      KC.LEFT, KC.DOWN,   KC.UP,KC.RIGHT, XXXXXXX, XXXXXXX,\
      KC.LSFT, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,\
                                          RAISE,   KC.SPC,  LOWER,      KC.ENT,  RAISE, KC.RALT,
  ],
  [  #RAISE
      KC.ESC,  KC.EXLM,   KC.AT, KC.HASH,  KC.DLR, KC.PERC,                      KC.CIRC, KC.AMPR, KC.ASTR, KC.LPRN, KC.RPRN, KC.BSPC,\
      KC.LCTL, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      KC.MINS,  KC.EQL, KC.LCBR, KC.RCBR, KC.PIPE,  KC.GRV,\
      KC.LSFT, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      KC.UNDS, KC.PLUS, KC.LBRC, KC.RBRC, KC.BSLS, KC.TILD,\
                                          RAISE,   KC.SPC,  LOWER,      KC.ENT,  RAISE, KC.RALT,
  ],
  [  #ADJUST
      RGB_RST, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,\
      RGB_TOG, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,\
      RGB_MOD, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,                      XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX, XXXXXXX,\
                                             RAISE,   KC.SPC,  LOWER,   KC.ENT,  RAISE, KC.RALT,
  ]

]

import adafruit_ssd1306
import board
import busio as io
import time
from digitalio import DigitalInOut, Direction, Pull

if __name__ == '__main__':

    led = DigitalInOut(board.P1_10) # blue led
    led.direction = Direction.OUTPUT
    for i in range(4):
        led.value = False if i%2 else True
        time.sleep(0.2)

    i2c = io.I2C(board.SCL, board.SDA)
    oled = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

    oled.fill(0)
    oled.text("Hello from KMK!", 0, 0, 1)
    oled.show()

    keyboard.go()


```

/jorne.py:

```python
import board

from kmk.kmk_keyboard import KMKKeyboard as _KMKKeyboard
from kmk.matrix import DiodeOrientation
from kmk.matrix import intify_coordinate as ic

class KMKKeyboard(_KMKKeyboard):
    #col_pins = (board.P0_31, board.P0_29, board.P0_02, board.P1_15, board.P1_13, board.P1_11)
    #row_pins = (board.P0_22, board.P0_24, board.P1_00, board.P0_11)

    col_pins = (board.P0_30, board.P0_31, board.P0_29, board.P0_02, board.P1_13, board.P0_03)
    row_pins = (board.P0_20, board.P0_13, board.P0_24, board.P0_09)

    diode_orientation = DiodeOrientation.COLUMNS

    split_type = 'UART'  #TODO add bluetooth support as well
    split_flip = True
    split_offsets = [6, 6, 6, 6, 6]
    uart_pin = board.P0_08
    rgb_pixel_pin = board.P0_06
    extra_data_pin = board.SDA  #TODO This is incorrect. Find better solution

    coord_mapping = []
    coord_mapping.extend(ic(0, x) for x in range(12))
    coord_mapping.extend(ic(1, x) for x in range(12))
    coord_mapping.extend(ic(2, x) for x in range(12))

    # And now, to handle R3, which at this point is down to just six keys
    coord_mapping.extend(ic(3, x) for x in range(3, 9))
```

![](https://i.imgur.com/4VwBCxg.jpg)

Upd. As of 12 Oct. 2020 there's a branch that runs wireless split halves (connected with TRRS cable) over bluetooth HID:

* https://github.com/KMKfw/kmk_firmware/tree/topic-splits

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