These boards can be done entirely with a soldering iron and do not need a hot air station (though it's preferable to have it).

## USB connector

USB connector solders just fine with a drag-soldering technique. Spread a small amount of flux paste over the pins and slowly drag the solder tip with a small amount of solder over them. You don't even really need to drag, just touch them up a little, it's better to not apply lateral force to the USB-C pins, they are super flimsy.

## Bluetooth module

Inner pads were made through-hole for hand-soldering. Pre-tin and flux all the pads both on the module and the PCB. Use solder wick to remove excess solder and level the module. After soldering the outer pads, add solder to the inner pads from the other side. If there's no connection, reach the pad with a fine soldering tip (e.g. T12-ILS) through the hole and add more solder and flux if needed (you can also use a thin wire, e.g. diode leg to scrape the pad surface via the hole, it usually helps).

### Unshielding the module

Bluetooth module shielding is taller than everything else on the board, except top-mount USB-C. With the midmount USB-C, shielding adds about 1.15 mm overall, that's quite a lot ([picture](https://i.imgur.com/RJkMWJZ.jpg)), see [[Home]] for height comparison. I usually stick tweezers into one of the corners and use them as a tension wrench, then heat shielding with a hot air gun and remove it from the board.

## Other components

See the [[Crystal]] article and the [[Components]] article.


## Testing

See [[Testing]] article.

## Stencil

If you use heat gun and soldering paste you can order a stencil (JLCPCB charges additional $7) or try etching your own stencil. You can download .svg files for the handmade stencil in the [releases](https://github.com/joric/nrfmicro/releases) section. JLCPCB and other fabs just take F.Paste layer from the gerber files and don't need .svg files. There are also .stl ones (made with [KiKit](https://github.com/yaqwsx/KiKit/blob/master/doc/stencil.md)), you can try printing them in 3d but it doesn't always end well even on [DLP printers with layer 0.15](https://i.imgur.com/J16EGSi.jpg).

* https://lowpowerlab.com/2013/02/11/diy-smd-metal-stencils-the-definitive-tutorial DIY stencil tutorial (text)
* https://youtu.be/JWUJtmgh55M DIY stencil tutorial (video)

## Videos

Soldering the module with a soldering iron:

[![](http://img.youtube.com/vi/hTTLyR1nII0/hqdefault.jpg)](https://youtu.be/hTTLyR1nII0)

Soldering the module with a stencil:

[![](http://img.youtube.com/vi/HHN1oMOVxyI/hqdefault.jpg)](https://youtu.be/HHN1oMOVxyI)

## Equipment

* https://www.aliexpress.com/item/1005001323205364.html Bakon 950d I use (tips are T12-K, T12-ILS and T12-D24)
* https://www.aliexpress.com/item/32921622250.html Kaisi 8858 (PSU + built in stand), also search for 8858 sort by price
* https://www.aliexpress.com/item/1005002074028476.html "BGA Demolition plate", 220V/50Hz, 260+/-10 C, untested
* https://www.aliexpress.com/item/32629603875.html GJ-8018LCD, cheap alternative fan, built in PSU (real bad)
* https://www.aliexpress.com/item/1005001868376803.html SH72, cheap $11 soldering iron (T13 tips, needs 12-24V PSU)
* https://www.aliexpress.com/item/1005002253807041.html Chinese JBC clone (uses T245 tips)
* https://www.aliexpress.com/item/4001275345199.html T245 JBC soldering tips ($9 a pcs)

