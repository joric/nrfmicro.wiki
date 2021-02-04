Modern, open source [Zephyr](https://www.zephyrproject.org)-based wireless keyboard firmware. Probaby the best choice for now.

* https://zmkfirmware.dev (official site)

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

You may download firmware binaries here (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual):

* https://github.com/joric/zmk/releases

### Shortcuts

ZMK doesn't turn off VCC on timeout so use RGB shortcut (OLED turns off too, because it's powered by the same VCC). To check if OLEDs work, enable RGB+VCC using a key binding, then wait at least a minute. After that, that'd be stored to settings and restored at startup/reset (press reset to check). OLED initialization is static in Zephyr so it only works on startup.

RGBTOG currently toggles VCC as well. There's no sleep mode or lock shortcuts in ZMK just yet, sleep mode as automatic (15 minutes).

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

I used `CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y` setting to toggle VCC with RGB. See full keymap here:

* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

```cpp
/*
 * Copyright (c) 2020 The ZMK Contributors
 *
 * SPDX-License-Identifier: MIT
 */

#include <behaviors.dtsi>
#include <dt-bindings/zmk/keys.h>
#include <dt-bindings/zmk/bt.h>
#include <dt-bindings/zmk/rgb.h>

#define DEF 0
#define LWR 1
#define RSE 2
#define ADJ 3

&mt { quick_tap_ms=<200>; };

/ {
        keymap {
                compatible = "zmk,keymap";

                default_layer {
// -----------------------------------------------------------------------------------------
// |  GUI |   ~  |  Q  |  W  |  E  |  R  |  T  |   |  Y  |  U   |  I  |  O  |  P  |  [   | GUI/] |
//        | CTRL |  A  |  S  |  D  |  F  |  G  |   |  H  |  J   |  K  |  L  |  ;  |CTRL/'|
//        | LALT |  Z  |  X  |  C  |  V  |  B  |   |  N  |  M   |  ,  |  .  |  /  | RALT |
//                           | RSE | SPC | LWR |   | LWR | BKSP | RSE |
                        bindings = <
   &kp LWIN &kp GRAVE &kp Q &kp W &kp E &kp R &kp T &kp Y         &kp U  &kp I     &kp O   &kp P    &kp LBKT &mt RWIN RBKT
            &kp LCTRL &kp A &kp S &kp D &kp F &kp G &kp H         &kp J  &kp K     &kp L   &kp SEMI &mt RCTRL SQT
            &kp LALT  &kp Z &kp X &kp C &kp V &kp B &kp N         &kp M  &kp COMMA &kp DOT &kp FSLH &kp BSLH
                         &lt RSE TAB &mt LSHFT SPACE &lt LWR RET &mt LWR ESC &mt RSHFT BSPC &lt RSE DEL
                        >;
                };
                lower_layer {
// -----------------------------------------------------------------------------------------
// |     |  _  |  F1 |  F2 |  F3 |  F4 |  F5 |   |  F6 |  F7 |  F8 |  F9 | F10 | F11 | F12 |
//       |  +  |  !  |  @  |  #  |  $  |  %  |   |  ^  |  &  |  *  |  (  |  )  |  -  |
//       |  =  |  1  |  2  |  3  |  4  |  5  |   |  6  |  7  |  8  |  9  |  0  |     |
//                    | GUI |     | SPC |   | ENT |     | ALT |
                        bindings = <
   &trans &kp UNDER      &kp F1   &kp F2 &kp F3   &kp F4   &kp F5           &kp F6    &kp F7   &kp F8   &kp F9   &kp F10  &kp F11 &mt RGUI F12
          &mt LCTRL PLUS &kp EXCL &kp AT &kp HASH &kp DLLR &kp PRCNT        &kp CARET &kp AMPS &kp STAR &kp LPAR &kp RPAR &mt RCTRL MINUS
          &mt LALT EQUAL &kp N1   &kp N2 &kp N3   &kp N4   &kp N5           &kp N6    &kp N7   &kp N8   &kp N9   &kp N0   &trans
                                              &lt ADJ TAB &trans &trans   &trans &trans &lt ADJ DEL
                        >;
                };

                raise_layer {
// -----------------------------------------------------------------------------------------
// |     | NMLK |  /  |  7  |  8  |  9  |  -  |   | VOLU| HOME| PRSC| PGUP| SCLK| CLCK|     |
//       | CTRL |  *  |  4  |  5  |  6  |  +  |   | MUT | LEFT|  UP | RGHT| INS | APP |
//       |      |  0  |  1  |  2  |  3  |  .  |   | VOLD| END | DOWN| PGDN| PAUS|     |
//                          |     |     | ADJ |   | ADJ |     |     |
                        bindings = <
   &trans &kp KP_NUM      &kp KP_SLASH    &kp KP_N7 &kp KP_N8 &kp KP_N9 &kp KP_MINUS        &kp C_VOL_UP &kp HOME &kp PSCRN &kp PG_UP &kp SLCK &kp CAPS &trans
          &mt LCTRL EQUAL &kp KP_MULTIPLY &kp KP_N4 &kp KP_N5 &kp KP_N6 &kp KP_PLUS         &kp C_MUTE   &kp LEFT &kp UP    &kp RIGHT &kp INS  &mt RCTRL K_APP
          &trans          &kp KP_N0       &kp KP_N1 &kp KP_N2 &kp KP_N3 &kp KP_DOT          &kp C_VOL_DN &kp END  &kp DOWN  &kp PG_DN &kp PAUSE_BREAK &trans
                                                           &trans &trans &lt ADJ RET   &lt ADJ ESC &trans &trans
                        >;
                };
                adjust_layer {
// -----------------------------------------------------------------------------------------
// | RST | BLDR |     |     |     |     |     |   |     |     |     |     |     | BLDR | RST |
//       | BTCLR| BT0 | BT1 | BT2 | BT3 | BT4 |   | BT4 | BT3 | BT2 | BT1 | BT0 | BTCLR|
//       |      |     |     |     |     |     |   |     |     |     |     |     |      |
//                          |     |     |     |   |     |     |     |
                        bindings = <
   &reset &rgb_ug RGB_TOG  &bt BT_SEL 0    &bt BT_SEL 1    &bt BT_SEL 2    &bt BT_SEL 3 &bt BT_SEL 4   &bt BT_SEL 4 &bt BT_SEL 3 &bt BT_SEL 2    &bt BT_SEL 1    &bt BT_SEL 0    &rgb_ug RGB_TOG &reset
          &rgb_ug RGB_EFF  &rgb_ug RGB_HUI &rgb_ug RGB_SAI &rgb_ug RGB_BRI &none        &bootloader    &bootloader  &none        &rgb_ug RGB_BRI &rgb_ug RGB_SAI &rgb_ug RGB_HUI &rgb_ug RGB_EFF
          &rgb_ug RGB_EFR  &rgb_ug RGB_HUD &rgb_ug RGB_SAD &rgb_ug RGB_BRD &none        &none          &none        &none        &rgb_ug RGB_BRD &rgb_ug RGB_SAD &rgb_ug RGB_HUD &rgb_ug RGB_EFR
                                                                        &trans &bt BT_CLR &trans         &trans &bt BT_CLR &trans
                        >;
                };
        };
};
```

### Issues

There is also an open PR that'll tie both OLED and RGB underglow LEDs to sleep/idle but the moment ext power is cut the only way the oled is coming back it to reboot the board. So until the ssd1306 driver in Zephyr gets power management features that PR isn't likely going to be merged.

* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses (not merged)
* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys (merged locally):
* https://github.com/zmkfirmware/zmk/pull/547 global shorcut, helps with RGB sync (merged locally):

Build as (also see https://zmkfirmware.dev/docs/development/setup):

```bash
git clone https://github.com/joric/zmk
cd zmk && git checkout jorne
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_left
west build -p -b nrfmicro_13 -- -DSHIELD=jorne_right
```

Video:

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

