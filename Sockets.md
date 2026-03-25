This article is about nRFMicro socketing. Read the [[Batteries]] article about specific batteries.

* I recommend Dupont-style 3.5 mm tall headers, namely PBS (Pin-Blade Socket) sockets and PLS (Pin-Lug Socket) pins.

## Dupont

### PBS Sockets

Regular PBS Sockets are 8.5 mm tall, so you need the low-height ones. They use default Arduino square PLS pins.

* https://aliexpress.com/wholesale?SearchText=2.54mm+Female+Header+3.5mm Standard are 8.5, you need 3.5 or 5.0

![](https://ae01.alicdn.com/kf/HTB1_JLevbZnBKNjSZFhq6A.oXXa4/10PCS-2-54mm-1X40P-Female-Header-Single-Row-Straight-0-1-Pitch-40-Pin-3-5mm.jpg)
<br>_3.5 mm clearance is needed to fit the 3 mm battery under the controller. Low-profile headers are compatible with the PLS pins._

![mriya3](https://github.com/user-attachments/assets/30446252-e5e9-493d-bbcf-d31a9c2f4516)
<br>_5.0 mm PBS (Dupont) sockets installed on [MRIYA](https://github.com/themaxbang/MRIYA), allowing for the SuperMini SMD parts and the 4+ mm battery underneath._

### PLS Pins

![31ei37GO6iL _AC_UF1000,1000_QL80_](https://github.com/user-attachments/assets/30991804-0e8d-44d5-9425-b3a5a3e4c9bd)
<br>_The pins are the regular PLS pins, they come with the board. The 2.5mm plastic spacer can be removed after soldering._

![supermini-pls](https://github.com/user-attachments/assets/bc944931-0465-4924-b878-934db47f8def)
<br>_SuperMini with PLS pins soldered and plastic spacer removed, ready for the low-height PBS sockets._

Also see this video: https://youtu.be/CsANtp6a3YU?t=166 (features 3.5mm sockets).

[![](https://user-images.githubusercontent.com/852547/201523777-36937d42-88ae-4757-9ef9-662cd2d26308.jpg)](https://youtu.be/CsANtp6a3YU?t=166)
<br>_3.5mm PBS sockets, 301230 batteries and nRFMicro 1.1_

## Machine Pin Socket

I used these for most of my keyboard builds. They are 4.5mm tall sockets, perfect for [[301230 Batteries|Batteries#301230]] and SMD parts. They use 0.5-0.6mm ROUND pins.

* https://aliexpress.com/wholesale?SearchText=round+female+pin+header (search) they cost about $1.75 for 10 pcs

![68747470733a2f2f616530312e616c6963646e2e636f6d2f6b662f4854423153744f554a7748714b31526a535a4a6e71367a4e4c7058614f2e6a7067](https://user-images.githubusercontent.com/852547/183314329-c62200b5-9e37-4fb6-916b-d72637d136d5.jpeg)

### Machine Pins

With these sockets I use RGBW 4-pin or 5-pin headers that you can loot for pins and they're very cheap (cheaper than wire):

![](https://i.imgur.com/I1IknvY.jpg)

The pins are 10.0 x 0.6mm, gold plated, very sturdy and fit snugly. Cut them in half to get 5mm long pins for machined sockets.

* https://aliexpress.com/wholesale?SearchText=RGBW+pins (search) They cost about $3 for 100 pcs or $0.6 for 20 pcs.

![](https://i.imgur.com/kOk95gV.jpg)

Don't use the plastic headers, pull out the pins and throw the rest out. I usually cut pins in half to 5 mm and solder them flush.

![pins](https://user-images.githubusercontent.com/852547/134752770-df31e2d4-cf82-4b01-af16-f50cb5e5af5f.jpg)

Solder like this to use 10mm standoffs for the OLED cover (picture is [not mine](https://discord.com/channels/719497620560543766/785533287049330729/978830443526881290), insert fully without a gap, you get the idea):

![corne-solder](https://user-images.githubusercontent.com/852547/174740492-32fb7888-8eab-4471-bb17-55e966312ed4.jpg)

Most 40-pin headers have thick barrel-like profile machined pins (the thinnest part of the barrel is 1.5mm) so they don't fit.

#### Do Not Buy

**DO NOT BUY THOSE MACHINED PINS! THEY ARE WAY TOO TALL TO USE AS IS AND THEY CANNOT BE CUT IN HALF.**

![do_not_buy](https://github.com/user-attachments/assets/2687f5f6-f448-4e3d-b781-39f70d0934dc)

You may also use diode legs as in this video: https://youtu.be/l7OQ1A3-x5I (make sure they are thick enough, most of them are flimsy).

You can cut your own needle pins from 0.5-0.6 mm brass wire (0.6mm pins hold a little bit better).

#### Gold Color

Careful about buying the "Gold Color" decorative wire ([this one](https://www.aliexpress.com/item/32757090678.html)), it's lacquered aluminum and it's non-conductive until you scrape the gold paint off it. Search for H62 brass wire or phosphor bronze wire. But it's still more expensive than RGBW pins.

#### Brass Wire

* https://www.aliexpress.com/item/32826904328.html 0.5mm industrial H62 brass wire, tested, good quality, $1 per meter

![image](https://user-images.githubusercontent.com/852547/124357482-0dedd580-dc35-11eb-9eb4-4f0580bc63d2.png)

There are also 0.6x15mm pins on TaoBao (untested):

* https://item.taobao.com/item.htm?id=589838076159

![](https://gd3.alicdn.com/imgextra/i3/2811251322/O1CN01Stds8D1LdW6gRwx8J_!!2811251322.jpg)

#### Midmount

Machine pin sockets can also be stripped of plastic casing and used as a super-low profile midmount sockets. You will need PCB with larger (1.5-1.6 mm) pin holes. See https://t.me/inpudiy/142

![photo_2025-05-07_00-50-11](https://github.com/user-attachments/assets/a5163281-1935-4dce-8a23-33b2d5b13b9e)
<br>_KOMETA PCB, featuring slightly larger (1.5mm) holes for the hotswap sockets https://t.me/inpudiy/144_

![side-view](https://github.com/user-attachments/assets/bbccb86a-7994-43e1-b19f-127f3c11452a)
<br>_Side view. Uses standard machine pin sockets later cut to length (also supports holtities) https://t.me/inpudiy/143_

![photo_2025-06-12_20-02-36](https://github.com/user-attachments/assets/cc12e58b-531f-4964-945f-695d36bb6e47)
<br>_Machine pin socket specs. Officially support 0.40-0.56 mm mating pins (0.6 also fit but really snug)._

* https://github.com/inpudiy/KOMETA/
* https://www.harwin.com/products/D01-9973242 (sockets)
* https://www.mill-max.com/products/printed-circuit-board-pcb-pin/straight-pin/3320 (0.51 mm diameter, 6.35/12.70 length for 3320-0/3320-1)
* https://www.mouser.ca/ProductDetail/Mill-Max/3320-0-00-15-00-00-03-0 (6.35 mm)
* https://www.digikey.ca/en/products/detail/mill-max-manufacturing-corp/3320-0-00-15-00-00-03-0/4147392 (6.35 mm)
* https://www.mouser.ca/ProductDetail/Mill-Max/3320-1-00-15-00-00-03-0 (12.70 mm)
* https://www.digikey.ca/en/products/detail/mill-max-manufacturing-corp/3320-1-00-15-00-00-03-0/4147393 (12.70 mm)


### Millmax Low Profile

Those are really expensive and may be too low profile (301230 battery needs more clearance).

* https://keycapsss.com/keyboard-parts/parts/100/single-row-socket-headers-pins-mill-max-series-315

![through-hole-connector-single-row-socket-headers-series-315-1](https://github.com/user-attachments/assets/3a2651ff-6db3-432e-ad9a-13425542fa62)

Mill max pins are pretty expensive (about $5 for 50 pins, shipping is not included). Pins are 0.51 x 6.35 mm:

* https://www.digikey.com/product-detail/en/3320-0-00-15-00-00-03-0/ED1134-ND/4147392

![](https://keycapsss.com/media/image/53/3e/23/through-hole-connector-single-row-socket-headers-series-315-0.jpg)

![](https://i.imgur.com/O1C84cu.png)

Specifications: [Mill-Max Printed Circuit Board (PCB) Pins](https://www.mill-max.com/products/results?q=pcbp:13526,13556;26841:311&r=pcbp:13526,13556;26841:13566,286,361,181,14693,176,166,221,311,226,331,216,251,161,211,191;26711:3651,3691,3721,3811,3956,14298)

### EZ-Solder

EZ-Solder Machine Sockets and Headers

_New and improved! Our EZ-Solders now have gold-plated headers and a socket designed for easier removal._

_These machine sockets and headers are just a hair taller than our [Mill-Max Sockets and Pins](https://typeractive.xyz/products/machine-sockets-and-pins) when stacked. Solder the headers to your nice!nano, the sockets to your PCB, and slot them together!_

_This is made to socket one nice!nano. Purchase one for each._

_They're tall enough for our 301230 batteries to fit underneath while being short enough for the nice!view to sit atop._

They are rather expensive though ($9 a set).

* https://typeractive.xyz/products/ez-machine-sockets-and-headers

![ez-solder-new_1_990x](https://github.com/user-attachments/assets/d25fa5e5-2f75-4c8c-8505-0e2b35121a79)

## Peel-A-Way

Super-low-profile sockets for 0.45 - 0.51mm pins max, min outer diameter is 1mm. They DON'T fit Corne boards.

* https://keeb.io/products/peel-a-way-sockets-for-pro-micros ($2.49 a strip of 82 pins)

Peel-A-Way are NOT Corne PCBs compatible. They need 1mm holes, but Corne v2 and v3 have 0.85mm holes.

They are NOT RGBW pins compatible as well. They need 0.51 mm pins max, RGBW pins are 0.6 mm.

![peel-a-way](https://user-images.githubusercontent.com/852547/166153912-e11fb88a-720a-41f9-a8a5-9add0ff6d9ea.jpg)

## Spring Pin Headers

Solderless "Con-through" also known as "Spring pin header", made by Mac8, a Japan company, they sell mostly in Japan.

![spring-loaded-pin-headers-12-pin-conthrough-1](https://github.com/user-attachments/assets/81f82d2c-c411-478a-a34d-f9249b987f54)

Keycapsss.com sells 2 pieces for 6.90 EUR, so it's probably the cheapest option up to date, considering European shipping.

* https://keycapsss.com/keyboard-parts/parts/91/spring-loaded-pin-headers-12-pin-2pcs-conthrough (2 pcs for 6.90 EUR)
* https://yushakobo.jp/shop/a01mc-00 (yushakobo store, usually in stock)
* https://talpkeyboard.stores.jp/items/5e056626d790db16e2889233 (less taxes than on yushakobo)
* https://www.littlekeyboards.com/products/spring-header-12-pin ($7.99 for 2 pcs)

Getting 4 pieces from yushakobo via [zenmarket.jp](https://zenmarket.jp) costed ~$20 (220*4+300+300+560=2040 JPY), it's about $30 now.

They are 2.5mm tall and support 0.85 mm holes max, won't hold in blue Pro Micros, barely hold in black Pro Micros, but work well with nRFMicro, BLE Micro Pro and nice!nano (you will also need counterpart PCBs with 0.85mm holes, i.e. Corne).

Specifications:

* https://www.reddit.com/r/MechanicalKeyboards/comments/as3cdh/spring_pin_headers_from_japan_way_too_thin_do_not/
* https://www.mac8sdk.co.jp/uploads/entry_meta/file_value/1117/mac8_2018a_jp-xb2.pdf
* https://www.mac8sdk.co.jp/mac8/parts/XXX/xb.html
* https://www.systemgear.net/products/detail/en?maker_id=27&products_id=46160
* https://shop.yushakobo.jp/products/31

All prope nRFMicro and Nice!nano boards have 0.85 holes for compatibility with those pins, allowing them to fit snugly.

Systemgear [recommends 0.85 mm](https://www.systemgear.net/products/detail/en?maker_id=27&products_id=46160) for the PCB holes:

![photo_2026-03-25_12-52-14](https://github.com/user-attachments/assets/7521e991-c676-4242-a1a3-bae8eee01037)

![photo_2026-03-25_13-00-26](https://github.com/user-attachments/assets/83663440-3ca8-40a6-87cc-1b427c55eb7f)

Youshakobo specifically says: [please make it 0.85 mm](https://shop.yushakobo.jp/products/31).

They DO NOT NEED SOLDERING, do not solder them, they're too expensive for that, use them as press-fit headers only.

They fit nice!nano, nRFMicro and black MicroUSB Pro Micros.

Note that Purple Pro Micros with USB-C (also Blue Pro Micros, MicroUSB versions) are incompatible with Japanese Con-Through (spring) pins, 
you need black MicroUSB Pro Micros for that. Video:

[![](http://img.youtube.com/vi/HziKB_lA5u4/maxresdefault.jpg)](https://youtu.be/HziKB_lA5u4)

Also see https://redd.it/as3cdh

Blue USB-C (old revision only) may fit but I'm not 100% sure. ([Comparison with nRFMicro, not my picture](https://user-images.githubusercontent.com/852547/147657785-0c1a81a9-c965-4abd-8b87-d1385484f070.jpg))

**Upd.**  _@filterpaper: Just tested, both blue ones, old and new AVR chip fit the con-through._ ([discord](https://discord.com/channels/675924128108118016/675924130163458051/925715941352951839))

Con-through will fit, but the USB port is too thick to use them face down.

![blue-con-through](https://user-images.githubusercontent.com/852547/147659197-4ffa6902-be70-42c1-8d42-11d88b223a49.jpg)

Headers are just 2.5mm tall, topmount USB-C is 3.2 mm tall so headers are not tall enough for reverse mount. Also Chinese USB-C Pro Micros are longer than MicroUSB Pro Micros for about 3mm so they may not fit some cases.

![too-long-too-tall](https://user-images.githubusercontent.com/852547/147670009-314b38bb-9cba-451c-851f-efcb4b782c8d.jpg)

There are also some taller ones that go well with the battery under the controller. They are absolutely the best but expensive.

* https://typeractive.xyz/products/no-solder-spring-headers (5mm tall, $15 a pair plus shipping)

![no-solder_1_990x](https://github.com/user-attachments/assets/ceca5118-40b1-4297-b798-fc35d6eb59b9)

## Millmax 7305/0305

Millmax are mostly used FOR SWITCHES (not Pro Micros). Sometimes cost more than switches (you need two per switch).

**CAUTION! Millmax/Holtite/Rivets only work for holes >=1.5mm, Corne Pro Micro holes are too small, 0.85mm!**

* https://keycapsss.com/keyboard-parts/parts/73/mill-max-0305-holtite-for-switches-hotswap-sockets ($0.20 a pcs)

There are 7305 and 0305 ones, 2.67mm and 3.94 mm tall respectively, outer diameter 1.55mm (fits 1.50mm holes).

* https://www.mill-max.com/products/receptacle/7305 (7305-0-15-15-47-27-10-0) (7305 are 2.67 mm tall)
* https://www.mill-max.com/products/receptacle/0305 (0305-2-15-80-47-80-10-0) (0305 are 3.94 mm tall, easier to solder)
* https://www.mouser.com/datasheet/2/273/179-259776.pdf (datasheet)

![](https://i.imgur.com/Kag4DBE.jpg)

7305|0305
---|---
![](https://www.mill-max.com/sites/default/files/external/products/fullsize/2020-03/7305.svg)|![](https://www.mill-max.com/sites/default/files/external/products/fullsize/2020-03/0305-x.svg)

**There are also "taobao" millmax sockets, they are way too large (need 2.0mm holes)**

They cost 55 CNY (~$8.50) for 100 pcs but they're too large for standard PCBs (untested):

* https://item.taobao.com/item.htm?id=571497959201

![](https://gd2.alicdn.com/imgextra/i2/3870103521/TB2Yw9cdgZC2uNjSZFnXXaxZpXa_!!3870103521.jpg_400x400.jpg)

Switch sockets (2mm outer diameter so they need special PCBs):

![](https://img.alicdn.com/imgextra/i3/3870103521/TB2DIR0wQyWBuNjy0FpXXassXXa_!!3870103521.jpg)

LED sockets (too small for switch legs):

![](https://img.alicdn.com/imgextra/i3/3870103521/TB2B5qAwNGYBuNjy0FnXXX5lpXa_!!3870103521.jpg)

## Fake Millmax

Arrived in 2023 on Aliexpress. Slightly cheaper than real Millmax.

* https://aliexpress.com/item/1005005368449984.html 1.45 x 4.00 mm, rim 2.50 mm, open
* https://aliexpress.com/item/1005005570777236.html 1.45 x 4.00 mm, rim 2.50 mm, open
* https://aliexpress.com/item/1005004950077521.html 1.50 x 4.00 mm, rim 2.00 mm, closed
* https://aliexpress.com/item/1005005653876547.html 1.45 x 3.00 mm, rim 2.00 mm, open (tested, MX compatible)

Also these https://aliexpress.ru/item/1005007656106891.html

![Secce4927e5754b24bbce6e40685787250](https://github.com/user-attachments/assets/5421c402-f7c0-465e-a4f6-05dd5734d6af)

## Holtites

Generally all Chinese sockets are called holtities (sometimes Millmax are called holtites too). Part number 8134-HC-8P3.

* https://deskthority.net/wiki/Holtite
* https://keycapsss.com/keyboard-parts/parts/83/holtite-hotswap-sockets-for-pcb/switches-8134-hc ($0.26 a pcs)
* https://www.digikey.com/product-detail/en/te-connectivity-amp-connectors/8134-HC-8P3/A114359-ND/1151726

They are press-fit mounted to the 1.5mm holes on the keyboard PCB. Outer diameter 1.50 mm. Height 3.45 mm. Look like this:

![GFQCd8Q](https://github.com/user-attachments/assets/2045e2c5-8e62-4c73-8f0f-27e1ef4db865)


## Rivets

You can also use dirt-cheap rivets ($3 for 1000 pcs) instead of millmax/holtities for switches and boards, see this post:

* https://www.reddit.com/r/MechanicalKeyboards/comments/ib3a2a/rivets_are_the_new_holtites_hotswap_for_128th_the/

Despite the semi-conical shape they work pretty bad and unreliably, need switch plate and sligthly bent pins.

* https://www.aliexpress.com/item/32784673985.html nainine raised the price, 100 pcs (1.3x3.5mm) for $1.39
* https://www.aliexpress.com/item/33026899340.html another lot that sells 500 pcs (1.3x3.5mm) for $3.19
* https://www.aliexpress.com/item/33062607708.html another that sells 1000 pcs (1.3x3mm ones) for $2.80
* https://www.aliexpress.com/item/32760681240.html also works with EN0506 terminals (you can find cheaper ones)

Upd. checked out 1.3x3.5mm rivets, they are pretty loose. I don't know what the hell I was thinking. Maybe try shorter ones.

![](https://i.imgur.com/IQd2p52.jpg)

## Misc

40 percent club has a few good articles about various sockets:

* http://www.40percent.club/2018/03/sockets.html (article about sockets)
* http://www.40percent.club/p/socketing-pro-micro.html (article about socketing a Pro Micro)

![](https://1.bp.blogspot.com/-2SL2TJzaoj8/WntO8XOLQqI/AAAAAAACOQA/_bzDbcbjYOc0uxEe5_dyx8EEnPS_qi3kACLcBGAs/s640/a.jpg)

## Links

* https://josefadamcik.github.io/SofleKeyboard/sourcing_parts.html (Sockets and pin headers for Pro Micro)