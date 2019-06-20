## Disclaimer

HHKB-BLE firmware is still in progress, the whole work is based on the discovery by [yangdigi](https://geekhack.org/index.php?action=profile;u=52578) from geekhack ("[I found it could work with 3.3v while the working current 18ma](https://geekhack.org/index.php?topic=100285.0)"). HHKB JP apparently still will need a capacitor to handle [inrush current](https://en.wikipedia.org/wiki/Inrush_current). 

Also nRFMicro revision 0.03 lacks an extra mosfet for power saving (to cut HHKB switchboard off the power source on demand). I'm working on a [hhkb-ble branch](https://github.com/joric/nrfmicro/tree/hhkb-ble) with an extra mosfet to switch off HHKB power, it may be eventually merged to the master branch. You can try soldering your own mosfet to the GND line for now (see [Hasu Alt controller](https://github.com/tmk/HHKB_controller) schematic, it uses PD4 in combination with N-MOSFET to disconnect external GND).

## Firmware

Wireless HHKB firmware (nRFMicro-compatible alpha version, **does not work yet!!!**):
* https://github.com/joric/qmk_firmware/tree/nrf52-hhkb/keyboards/hhkb_ble

Wired HHKB firmware (works with regular Pro Micro and pinout described below):
* https://github.com/joric/qmk_firmware/tree/joric-hhkb-promicro/keyboards/hhkb

## HHKB Pro 2 - Pro Micro wiring and JST connector

I am using a [specific pinout](https://geekhack.org/index.php?topic=57008.msg2464033#msg2464033) coined by Hbar from Geekhack (Hbar pinout for short). I've decided to use it because it's tidy and allows soldering JST connector [directly to the side](https://i.imgur.com/IlqgSbM.jpg) of Pro Micro.

JST 13  |Hasu | Hbar | Usage
:----:|:----:|:--------:|:-------
1     |5V    |5V        |5V
2     |5V    |5V        |5V
3     |PD7   |B2        |KEY
4     |PB7*  |B3       |HYS
5     |PB0*  |D7       |ROW_BIT0
6     |PB1   |B1        |ROW_BIT1
7     |PB2   |C6        |ROW_BIT2
8     |PB3   |F7        |COL_BIT0
9     |PB4   |D4        |COL_BIT1
10    |PB5   |F6        |COL_BIT2
11    |PB6   |F5        |COL_SELECT
12    |GND   |GND       |GND
13    |GND   |GND       |GND

* PB7 is not supported on Pro Micro
* PB0 is occupied by Pro Micro RX LED

```
controller (top view)
(VCC) 1 [ ... ] 13 (GND)
switchboard
```

## Pictures

![](https://i.imgur.com/DrgcnEi.jpg)
![](https://i.imgur.com/IlqgSbM.jpg)
![](https://i.imgur.com/EBCDrxN.jpg)
![](https://i.imgur.com/YZFpNpL.jpg)
![](https://i.imgur.com/b36l943.jpg)
![](https://i.imgur.com/8zpIblY.jpg)

## HHKB Pinout

```
HHKB connector lines:
Pro2   Function    Description                               TMK pin usage
-------------------------------------------------------------------------------
       Vcc(5V)                                               5V
 1     Vcc(5V)                                               5V
 2     Vcc(5V)                                               5V
 3     TP1684      ~KEY: Low(0) when key is pressed          PD7 input(with pullup)
 4     TP1684      HYS: High(1) when key is pressed          PB7 output
 5     HC4051      A(bit0)\                                  PB0 output
 6     HC4051      B(bit1) > select row 0-7                  PB1 output
 7     HC4051      C(bit2)/                                  PB2 output
 8     LS145       A(bit0)\                                  PB3 output
 9     LS145       B(bit1) > select column 0-7               PB4 output
10     LS145       C(bit2)/                                  PB5 output
11     LS145       ~D(enable) Low(0) enables selected column PB6 output
12     GND                                                   GND
13     GND                                                   GND
       GND
       HC4051(Z2)  ~Enable of Z2   row0-7                    PC6
       HC4051(Z3)  ~Enable of Z3   row8-15                   PC7

NOTE: Probably HYS changes threshold for upstroke and makes hysteresis in the result.
NOTE: HYS should be given High(1) when previous KEY state is Low(0).
NOTE: 1KOhm didn't work as pullup resistor on KEY. AVR internal pullup or 10KOhm is OK.
NOTE: JP has two HC4051(Z2,Z3) and line 5, 6 and 7 are connected to both of them.
```

See https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hhkb/doc/HHKB.txt

## References

* [Teensy HHKB Controller (Write up) (Geekhack)](https://geekhack.org/index.php?topic=57008.msg1292217#msg1292217)
* [Hardware dvorak HHKB (Deskthority)](https://deskthority.net/viewtopic.php?f=7&t=3415&start=)
* [Modding the Happy Hacking Keyboard (nathankot.com)](http://nathankot.com/blog/2013/09/05/modding-the-happy-hacking-keyboard/)
* [Alternative Controller for HHKB (Geekhack)](https://geekhack.org/index.php?topic=12047.0)
* [My new HHKB pro 2 (Reddit)](https://www.reddit.com/r/MechanicalKeyboards/comments/ahpisg/my_new_hhkb_pro_2/)
* [(New!) HHKB USB/BLE Controller with USB HUB by yangdigi (Reddit)](https://www.reddit.com/r/MechanicalKeyboards/comments/be71vx/hhkb_bleusb_mod_no_big_ass_nice_look_as_original)