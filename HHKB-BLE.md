## Disclaimer

HHKB-BLE firmware is still in progress. I've managed to run 5V Pro Micro, nRFMicro 0.01 (and 0.03) will need an extra mosfet for power saving (to turn off the HHKB switchboard). Apparently HHKB Pro 2 switchboard [can work from 3.3V](https://geekhack.org/index.php?topic=100285.0) (HHKB JP still needs capacitor to handle the initial power spike).

## Firmware

* https://github.com/joric/qmk_firmware/tree/joric-hhkb-promicro/keyboards/hhkb
* https://github.com/joric/qmk_firmware/tree/nrf52-hhkb/keyboards/hhkb_ble

## HHKB Pro 2 Connector and Pro Micro pinout

Pro 2 |Hasu  | Pro Micro | Comment
:----:|:----:|:--------:|:-------
1     |5V    |5V        |5V
2     |5V    |5V        |5V
3     |PD7   |B2        |low on keypress
4     |PB7   |B3        |high on keypress *
5     |PB0   |D7        |row bit 0 *
6     |PB1   |B1        |row bit 1
7     |PB2   |C6        |row bit 2
8     |PB3   |F7        |col bit 0
9     |PB4   |D4        |col bit 1
10    |PB5   |F6        |col bit 2
11    |PB6   |F5        |low on selected column
12    |GND   |GND       |GND
13    |GND   |GND       |GND

* PB7 is not supported
* PB0 is occupied by RX LED

## Pictures

![](https://i.imgur.com/DrgcnEi.jpg)

![](https://i.imgur.com/b36l943.jpg)

![](https://i.imgur.com/yXyeiRJ.jpg)

![](https://i.imgur.com/8zpIblY.jpg)

```
controller (top view)
(VCC) 1 [ ... ] 13 (GND)
switchboard
```

Also see [teensy](https://i.imgur.com/NH6cq2m.jpg) pinout for [reference](https://i.imgur.com/oFnWWRB.png).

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
```


## References

* https://geekhack.org/index.php?topic=57008.msg1292217#msg1292217 (Teensy HHKB controller)
* https://deskthority.net/viewtopic.php?f=7&t=3415&start= (Hardware Dvorak HHKB, Teensy)
* http://nathankot.com/blog/2013/09/05/modding-the-happy-hacking-keyboard/
* https://geekhack.org/index.php?topic=12047.0 (hasu controller, links to DIY)
* https://www.reddit.com/r/MechanicalKeyboards/comments/ahpisg/my_new_hhkb_pro_2/ (about Pro Micro)
* https://geekhack.org/index.php?topic=57008.msg2464033#msg2464033 wiring JST to Pro Micro
* https://www.reddit.com/r/MechanicalKeyboards/comments/be71vx/hhkb_bleusb_mod_no_big_ass_nice_look_as_original/