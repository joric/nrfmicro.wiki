These boards do not need a hot air station and can be done entirely with a soldering iron.

## USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them. You don't even really need to drag, just touch them up a little, it's better to not apply lateral force to the USB-C pins, they are super flimsy.

## Bluetooth module

Inner pads were made through-hole for hand soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, scrape the pad with a thin wire through the hole and add more solder and flux if needed.

## External Crystal

See the [[Crystal]] article.

## Unshielding the module

Even with the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)). Shelding is soldered in four points and it's pretty tricky to desolder. The best way to do it is to stick tweezers into a corner of the shield and use them as a tension wrench, heat all the solder joints one by one and remove the shielding. See [[Home]] for height comparison.


## Testing

You need to flash the bootloader first, see [[Bootloader]] article. Then use this firmware file to check continuity:

* [blink.uf2](https://github.com/joric/qmk_firmware/raw/nrf52-jorne/keyboards/jorne_ble/precompiled/blink.uf2) (precompiled binary from [blink.c](https://github.com/joric/qmk_firmware/blob/nrf52-jorne/keyboards/jorne_ble/slave/blink.c) source code, double reset and copy to the internal USB drive)

Use any spare through-hole LED for testing. Connect LED+ to VCC pin and test all the Pro Micro GPIO pins consequently via 1K resistor. If it doesn't blink, it's mostly bad soldering on the underside pads. To fix underside pads, scrape them with a thin wire via the hole on the other side, add more flux, add more solder and heat them well to fill the gaps.

## Part codes

See [[Components]].

## Stencil

For the heat gun you can either order a stencil (JLCPCB charges additional $7) or you can etch your own. To make SVG for a stencil, open PCB file, click "File" - "Export" - "SVG..." select "F.Paste" layer only and "Export". Then open SVG in Inkscape, set fill to white, add a black rectangle for the background and use laser transfer. I recommend contracting pads a little (select all groups, ungroup, scale to 85% with "Apply to each object separately"). See https://youtu.be/JWUJtmgh55M for details (there's a problem with overetchng through scotch tape bubbles so maybe leave back side laquered and clean it later). Latest revisions have hand made SVG stencil files in the [releases](https://github.com/joric/nrfmicro/releases) section (JLCPCB and other fabs just uses F.Paste layer from gerbers).

