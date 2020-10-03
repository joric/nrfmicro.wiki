With Circuitpython it's possible to edit keyboard configuration without recompiling, only with editing text files on the USB drive.

There's no working keyboard firmware yet.

## Downloads

I forked the repository but haven't submitted the PR just yet, so download the binary here:

* https://github.com/joric/circuitpython/releases/download/nrfmicro/adafruit-circuitpython-nrfmicro-en_US-6.0.0-beta.1.uf2

(Just drag and drop the .uf2 file on the USB drive.)

## Building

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

Binary is saved to ports/nrf/build-nrfmicro/firmware.uf2. Configuration is in ports/nrf/boards/nrfmicro (I added more pins and removed XTAL requirement).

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

## Examples

You just edit `code.py` file on the USB drive. All changes apply instantly after saving the file, no reset needed.

### Blink
```python
import time
import board
from digitalio import DigitalInOut, Direction, Pull

led = DigitalInOut(board.P1_10) # blue led
led.direction = Direction.OUTPUT

while True:
    led.value = False
    time.sleep(0.5)
    led.value = True
    time.sleep(0.5)
```

### OLED

To add modules to your board, download 6.x bundle from https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases and put files to your USB drive (you can find font5x8.bin in the examples folder).

* /lib/adafruit_bus_device
* /lib/adafruit_framebuf.mpy
* /lib/adafruit_ssd1306.mpy
* /font5x8.bin

```python
import adafruit_ssd1306
import board
import busio as io

i2c = io.I2C(board.SCL, board.SDA)
oled = adafruit_ssd1306.SSD1306_I2C(128, 32, i2c)

oled.fill(0)
oled.text("hello world", 0, 0, 1)
oled.show()
```

### RGB

You will need neopixel.mpy from the bundle, put it to the lib folder.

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

## nice!nano

Nicenano has its own binary hosted here: https://circuitpython.org/board/nice_nano (see [PR #3017](https://github.com/adafruit/circuitpython/pull/3017)):

* https://downloads.circuitpython.org/bin/nice_nano/en_US/adafruit-circuitpython-nice_nano-en_US-6.0.0-beta.1.uf2

Everything seem to work, USB drive appears fine and so on. Not sure it works without external XTAL I only used it with a crystal. I tried other precompiled versions (DK and Feather) with no luck. You can also open python console at CDC port at 115200 baud:

Looks like nicenano circuitpython version is hardwired to its pins:

```python
>>> import board
>>> dir(board)
['__class__', 'AIN0', 'AIN2', 'AIN5', 'AIN7', 'BAT_VOLT', 'I2C', 'LED', 'MISO', 'MOSI', 'NFC1', 'NFC2', 'P0_02',
'P0_04', 'P0_06', 'P0_08', 'P0_09', 'P0_10', 'P0_11', 'P0_12', 'P0_13', 'P0_15', 'P0_17', 'P0_20', 'P0_22',
'P0_24', 'P0_26', 'P0_29', 'P0_31', 'P1_00', 'P1_01', 'P1_02', 'P1_04', 'P1_06', 'P1_07', 'P1_11', 'P1_13',
'P1_15', 'RX', 'SCK', 'SCL', 'SDA', 'SPI', 'TX', 'UART', 'VCC_OFF']
```

Also the pinout is slightly different (see [[Pinout]]) e.g. SCL and SDA pins are 17/20 not 15/17 as on nRFMicro and LED is not 1.10.
You may compare configurations side by side here:

* https://github.com/adafruit/circuitpython/blob/master/ports/nrf/boards/nice_nano/pins.c
* https://github.com/joric/circuitpython/blob/nrfmicro/ports/nrf/boards/nrfmicro/pins.c

## References

* https://github.com/adafruit/circuitpython/
* https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases
* https://circuitpython.org/board/nice_nano/
* https://github.com/KMKfw/kmk_firmware