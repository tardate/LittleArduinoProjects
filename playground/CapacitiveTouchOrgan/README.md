# #396 Capacitive Touch Organ

A simple chromatic scale organ, controlled with a Freescale/NXP MPR121 Proximity Capacitive Touch Sensor and an Arduino.

![Build](./assets/CapacitiveTouchOrgan_build.jpg?raw=true)

Here's a quick demo..

[![clip](https://img.youtube.com/vi/11-BnUGQX18/0.jpg)](https://www.youtube.com/watch?v=11-BnUGQX18&list=PLjnHiRINFqis5VhLbJE87ZiEhpWMnrP2X)

## Notes

The MPR121 is a capacitive touch sensor.
Originally produced by Freescale (now NXP), the part is end-of-life but still widely available, especially
on breakout boards.

I purchased ["Free shipping MPR121 Breakout v12 Proximity Capacitive Touch Sensor Controller Keyboard Development Board" (aliexpress seller listing)](https://www.aliexpress.com/item/Free-shipping-MPR121-Breakout-v12-Proximity-Capacitive-Touch-Sensor-Controller-Keyboard-Development-Board/32236870852.html)
from "Sincere Company Store" for US$1.70 (Jul-2016). Note: no longer available from this seller.

![MPR121_module](./assets/MPR121_module.jpg?raw=true)

Both [Sparkfun](https://learn.sparkfun.com/tutorials/mpr121-hookup-guide) and
[Adafruit](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/overview)
have produced boards and tutorials.

I think I first picked up one of these modules after watching Julian Ilett's video:

[![clip](https://img.youtube.com/vi/AhVizoU8CB4/0.jpg)](https://www.youtube.com/watch?v=AhVizoU8CB4)

## Voltage Matching

The MPR121 is a <3.6V device, but I'm testing it here with an Arduino Uno running at 5V.
The Uno conveniently provides 3.3V, which is fine to power the module,
but that doesn't help the I²C bus and interrupt.

Although I believe some have run the I²C at 5V without immediately destroying the module, I'm running the bus through a level shifter module.

Since the interrupt is output from the module (active low), it doesn't need level shifting.

## Code

The [CapacitiveTouchOrgan.ino](./CapacitiveTouchOrgan.ino) sketch implements a simple 12-tone (chromatic scale from C5/523.25Hz) organ:

* on interrupt from the MPR121..
* uses the Adafruit_MPR121 library to get touch state via I²C/Wire
* sounds the corresponding tone on pin 8

Uses:

* Standard [Wire Library](https://www.arduino.cc/en/Reference/Wire)
* Standard [tone function](https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/)
* [Adafruit_MPR121](https://github.com/adafruit/Adafruit_MPR121)

<iframe src="https://vayce.app/embed/audio-note-frequency-converter/?note=0&oct=5" width="800" height="676"
        style="width:100%;border:0" loading="lazy" allow="clipboard-write"
        title="Note to Frequency Converter"></iframe>
<script src="https://vayce.app/embed.js" async></script>
<p class="vayce-embed-credit" style="margin:0.5rem 0 0;padding:0 0.5rem;display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:0 1rem;font-family:inherit;font-size:1rem;line-height:1.5">
  <span><a href="https://vayce.app/tools/audio-note-frequency-converter/?note=0&oct=5&ref=embed" target="_blank" rel="noopener" style="color:inherit;display:inline-flex;align-items:center;gap:0.25rem;opacity:.8;transition:opacity .15s">Note to Frequency Converter<svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="flex:none" aria-hidden="true"><path d="M7 17 17 7M8 7h9v9"/></svg></a></span>
  <span><span style="opacity:.55">from </span><a href="https://vayce.app/?ref=embed" target="_blank" rel="noopener" style="color:inherit;display:inline-flex;align-items:center;gap:0.25rem;opacity:.8;transition:opacity .15s">Vayce<svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="flex:none" aria-hidden="true"><path d="M7 17 17 7M8 7h9v9"/></svg></a></span>
</p>
<style>.vayce-embed-credit a:hover{opacity:1!important}</style>

## Breadboard Construction

Designed with Fritzing: see [CapacitiveTouchOrgan.fzz](./CapacitiveTouchOrgan.fzz).

![Breadboard](./assets/CapacitiveTouchOrgan_bb.jpg?raw=true)

![Schematic](./assets/CapacitiveTouchOrgan_schematic.jpg?raw=true)

Here's an initial breadboard build:

![CapacitiveTouchOrgan_bb_build](./assets/CapacitiveTouchOrgan_bb_build.jpg?raw=true)

## Organ Construction

I decided to use 12 old 5 cent coins for touch control, and mount it on some Ikea honeycomb
cardboard packing material (surprisingly useful for quick builds).

Some protoboard with headers provides mountings for the MPR121 and level-shifting modules.

An 8Ω speaker with 100Ω current-limiting resistor is also mounted on the cardboard  base.

I decided not to build-in and Arduino, so just provided a row of headers for connecting an external Arduino

![CapacitiveTouchOrgan_build](./assets/CapacitiveTouchOrgan_build.jpg?raw=true)

My sketch of pin layouts on the protoboard:

![protoboard_layout](./assets/protoboard_layout.jpg?raw=true)

All connections on the underside of the cardboard base:

![CapacitiveTouchOrgan_build_reverse](./assets/CapacitiveTouchOrgan_build_reverse.jpg?raw=true)

## Credits and References

* [MPR121: Proximity Capacitive Touch Sensor Controller](https://www.nxp.com/products/no-longer-manufactured/proximity-capacitive-touch-sensor-controller:MPR121) - archived product data
* [MPR121 Hookup Guide](https://learn.sparkfun.com/tutorials/mpr121-hookup-guide) - sparkfun
* [1-Day Project: MPR121 Capacitive Touch Sensor Music Organ](https://www.youtube.com/watch?v=AhVizoU8CB4) - Julian Ilett
* [Adafruit MPR121 12-Key Capacitive Touch Sensor Breakout Tutorial](https://learn.adafruit.com/adafruit-mpr121-12-key-capacitive-touch-sensor-breakout-tutorial/overview)
* ["Free shipping MPR121 Breakout v12 Proximity Capacitive Touch Sensor Controller Keyboard Development Board" (aliexpress seller listing)](https://www.aliexpress.com/item/Free-shipping-MPR121-Breakout-v12-Proximity-Capacitive-Touch-Sensor-Controller-Keyboard-Development-Board/32236870852.html)
    * Purchased from "Sincere Company Store" for US$1.70 (Jul-2016)
    * No longer available from this seller
* [Note to Frequency Converter](https://vayce.app/tools/audio-note-frequency-converter/)
* [Frequencies for equal-tempered scale, A4 = 440 Hz](https://web.archive.org/web/20220322055217/https://pages.mtu.edu/~suits/notefreqs.html) now only at archive.org.
* [..as mentioned on my blog](https://blog.tardate.com/2018/07/leap396-capacitive-touch-organ.html)
