# General Thoughts
So, I wanted an animated set of stairs. I have seen a few videos on Youtube, where people have either had a strip of white LEDs mounted under the stairs, or LEDs lighting the step of the stairs from left and right.
I wanted to have the full monty:
- using NeoPixels, as you can control the colour and brightness of each individual LED
- using RGB**W** type, as the W in there makes it making nicer (more natural) light
- base it on the ESP8266, I did not really have any experience with, but I have been told it is awesome
- have it automatic (IR sensor triggered), that is obvious
- have a separate button or Alexa connected, so that I can show off

My stairs go from ground floor to first floor (I have more, but I wanted to do it on those two flights only). Each flight of stairs has 8 steps - a total of 16 steps. They are about 1m wide.

## Choosing the right NeoPixel Types
There are quite a few NeoPixel types around. Most common are the WS2812. There are also a type called SK6812, which are fully compatible. Apparently, they have less voltage drop (compared to WS2812) and are more robust - but do not quote me on that, I did not do proper research on those facts.
So, I went for those SK6812 ones and they worked fine for me in the end. They come in three styles:
- IP30: the "blank" ones, they have no coating, are not water proof or even resistant, but good for indoor (not pictured here)

- IP65: they have a kind of "silicon hat" to protect them from humidity. I have seen people arguing that that will hinder heat dissipation, event if that were true, for this project, they are not on that long a time and rarely at full brightness. They self adhesive tape at the back.

<table class="image">
<caption align="bottom">SK6812, 60 LEDs / m, IP65</caption>
<tr>
<td>
<img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1907.jpg" height="200"/>
<img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1909.jpg" height="200"/>
</td>
</tr>
<tr>
<td>
<img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1909.jpg" height="200"/>
</td>
</tr>
</table>

<a href="url"><img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1909.jpg" align="right" height="200"></a>

- IP67: they come in a silicon tube, good for outdoors I guess. You can get them in a maximum length of 1m and even then, they have soldered together in about the middle of the strip. I guess, they just don't make them that long. They don't have a self adhesive tape at the back, so you might need to buy your own, if you want to stick them somewhere.

<a href="url"><img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1908.jpg" align="right" height="200"></a>

As I need to wipe my stairs every now and then, I decided for the IP65 ones. In hindsight, I could have gone for the IP30 ones, as I decided to use aluminium profiles, to have it look nice, clean and professional.
 So I ordered 20 corner profiles, each 1m length, which I can mount with clips under my stairs in a 90 degree angle corner.
For those, I paid about 80€ - but they are totally worth it! They come with a very nice, milky cover, with end caps (one with, one without holes for cabling) and small metal clips to mount them.

<a href="url"><img src="https://github.com/ThomasStolt/Stair-Light-Project/blob/master/images/IMG_1906.jpg" align="right" height="200"></a>

I wanted to use LEDs in RGBWW (Red - Green - Blue - Warm White) and IP65. What I paid back then is the list below, in brackets are the costs as of writing this wiki (March 2018):
- 30 LEDs/m -> 37€ (22€) / 5m
- 60 LEDs/m -> 50€ (28€) / 5m
- 144 LEDs/m -> 28€ (18€) / 1m

The other important factor you have to take into account is current. The more LEDs/m the more current, the calculations for the LEDs in question are:

- 30 LEDs/m -> 1.8A/m
- 60 LEDs/m -> 3.6A/m
- 144 LEDs/m -> 8.6A/m

With 18 steps à 1m, this amounts overall to:

- 30 LEDs/m -> 1.8A/m -> 28.8A
- 60 LEDs/m -> 3.6A/m -> 57.6A
- 144 LEDs/m -> 8.6A/m -> 138.24A

All at full brightness of course. Now, the last one is out of the question, I am not having a cable running 138Amps in my house, now way! The 57Amps, could possible be fine. But in the end I decided per gut feeling for the 28.8Amps, i.e. the 30 LEDs/m type of stripes. One: it was cheaper, two: it was likely be bright enough and three: the current consumption, which was the deciding factor for me.

BTW: I ordered all of this from China.

## Cabling
As power cables, I used 2.5mm^2 (proper) copper wires, which I did not order from China, but from Germany. I wanted to make sure, I am getting good material. 2.5mm^2 can carry about 32Amps (per German standards), so I have small, but some safety. As they are not lit for very long times, this should be plenty.

## Power Supplies
Power supplies is the next thing: I have a standard one from eBay, which supplies about 30Amps. Close, but it works and does not really get even warm.

## MicroProcessor
For me the choice was clear, it is going to be an ESP8266. I only played around with it for a few hours, when I started this project, but it seemed to be able to do the job.








