## Suppliers

These are just a short list of vendors, there are likely others too that work and are reliable, and we can add to the list.

* [Aliexpress](http://www.aliexpress.com) often cloned, non-genuine parts, but at a very good price.
* [Mouser](http://www.mouser.com) is one international supplier
* [Digikey](http://www.digikey.com) is another, they sponsor and contribute to the 
  [KiCad](https://www.kicad.org/) open source circuit board design suite
* [TME.eu](https://www.tme.eu/) is a company in Poland, with a fast but affordable shipping and pretty good selection. 
  Some parts are clearly the same you find at Aliexpress, but they ship and deliver in a few days.

*Note that since Aliexpress is a bit like EBay, with a lot of "stores" that sell through the platform, the links might not work forever - but searching for something similar should give you alternatives if that happens.*

## Encoders

#### The dual concentric encoder

![image](https://user-images.githubusercontent.com/2587818/122673636-06144700-d1da-11eb-9028-b50f650ee336.png)

This type of encoder is used in many places: in radio tuners, and menu controllers, GPS devices etc. The most common component for this is the ALPS EC11EBB24C03 that can be found for example on [Aliexpress (not necessarily as a genuine part!)](https://www.aliexpress.com/item/33052809089.html) or other suppliers. These have 30 clicks per turn, which is quite a lot, but they are the most affordable available. 

There is a knob set for 3d printing under [misc_files folder](https://github.com/Mobiflight/mobiflight-templates/tree/main/misc_files).

The alternative one is ELMA E37-VT6330-1 which can be found from Leo Bodnar's store among other places, but the cost per one is about three times higher, and it has a different pin layout.

#### Regular encoders

![image](https://user-images.githubusercontent.com/2587818/122673364-c6992b00-d1d8-11eb-9759-e9e8ab745cc4.png)

For mobiflight the 24 detent / pulse per revolution is pretty good choice, and the EC11 style encoders pictured above can be found from many manufacturers, and they all have the same physical layout footprint. When you make panels using a circuit board on the back, you can also use encoders without mounting threads and nut & washer, but that does not hurt either, just leave them out when building your panel, as the encoder will be soldered pretty firmly on the pcboard anyway.

## Toggle switches

![image](https://user-images.githubusercontent.com/2587818/122673706-61ded000-d1da-11eb-9d2c-5ddebd75c6e7.png)

The real aviation grade toggles are expensive, and also very big, which makes mounting them on a PCBoard pretty hard. But these ["T80 Z1" toggle switches combine a large handle with a small switch body](https://www.aliexpress.com/item/4000598302546.html), they are probably made for electric guitars and pedals, and are very clever, as they dont need so much space behind the panel, but still look and feel bigger than the regular toggles of this type that have a very thin handle. They are also available with different configurations like a three-position where one position has a spring-loaded return, that works nicely for example as a Citation CJ4 generator switch, where it has OFF, ON and a returning RESET state.

## Standoffs

The common nylon spacers can be used to mount the pcboard behind the panel at a particular distance. On many of the panels I have done, I tend to stick to 10mm which seems to fit many switches nicely, and the button caps can then be adjusted to fit the remaining space. But the height of the standoff is dictated by your components really.