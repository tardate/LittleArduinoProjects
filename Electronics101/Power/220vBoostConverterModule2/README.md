# #874 220V DC Boost Converter Module 2

Review another 12V DC to 220V AC/DC boost converter module. Test and reverse-engineer the circuit.

![Build](./assets/220vBoostConverterModule2_build.jpg?raw=true)

Here's a quick demo..

[![clip](https://img.youtube.com/vi/GlaXAHF039g/0.jpg)](https://www.youtube.com/watch?v=GlaXAHF039g&list=PLjnHiRINFqis5VhLbJE87ZiEhpWMnrP2X)

## Notes

I've covered DC Boost Converter modules before - see [LEAP#828 220V DC Boost Converter Module](../220vBoostConverterModule/).

In these notes I'm taking a look at another common module: ["12V to 220V Step UP Power Module 35W DC-AC Boost Inverter Module Dual Channel Inverse Converter Booster Module Power Regulator" (aliexpress seller listing)](https://www.aliexpress.com/item/1005004323330760.html)
purchased from A+A+A Store for S$1.58 (Nov-2026).

The design follows a standard self-oscillating push-pull ([Royer oscillator](https://en.wikipedia.org/wiki/Royer_oscillator)) converter topology.
It is nominally designed to take 12V DC input, stepped up to ~220V AC or DC output,
however the converter will work from as little as 2V DC in, and it is important to note that the output is completely unregulated - it will depend on the input voltage and load applied.

### Module Design

![module](assets/module.jpg)

I've redrawn the schematic in EasyEDA. I can't guarantee it's totally correct, and I am missing some component values.

![module-schematic](assets/module-schematic.jpg)

The essence of the design as far as I can figure:

* Input Filter Choke (L1): Smooths the 12V DC input current and prevents high-frequency switching noise from feeding back into your battery.
* Switching Transistors (Q1, Q2 2SA1488 Transistor Sanken PNP 4A 60V TO-220F):
    * Two PNP power transistors arranged in a push-pull configuration that alternately switch current through the two halves of the transformer primary winding.
    * Note: there is no input polarity protection, so correct input orientation is required to prevent damaging A1 and Q2
    * Base Bias Resistors: Two low-value resistors that limit base drive current and initiate oscillation.
* Resonant / Snubber Capacitor (C1 X2 275VAC 100nF): Connected across the primary/collector tank circuit to set the switching frequency and absorb voltage spikes.
* Step-Up Ferrite Transformer: Features a center-tapped primary winding (for 12V push-pull drive) and a high-turns secondary winding to step the voltage up to ~220V AC.
* Output Filtering & Rectification:
    * high-voltage ceramic disc capacitor (C2 22nF 1kV): noise filtering and and spike suppression on the AC output
    * Fast-Recovery Diodes (D1-4 FR207): Provide full wave rectification for the DC output on pads B(+) and D(-)

Connections:

* Input (labelled +12V and -12V): Connect to an 8V–13V DC power source (such as a 12V battery). There is no reverse polarity protection.
* AC Output (A + C): Delivers ~220V AC through C2
* DC Output (D + B): Delivers ~220V DC via full-wave rectifier

### Test Circuit

Designed with Fritzing: see [220vBoostConverterModule2.fzz](./220vBoostConverterModule2.fzz).

For testing, I've connected:

* an LED to the DC output
* flame-effect bulb to the AC output

![bb](./assets/220vBoostConverterModule2_bb.jpg?raw=true)

![schematic](./assets/220vBoostConverterModule2_schematic.jpg?raw=true)

Wired up on some protoboard to mount connectors for testing:

![bb_build](./assets/220vBoostConverterModule2_bb_build.jpg?raw=true)

Under test, working fine:

![test](assets/module-test.jpg)

### Output Isolation

The output is floating with respect to the input.
A significant AC offset can be measured between LV input and HV output. With 9V DC in, measures ~210Vrms to both HV- and HV+ DC outputs

I *gingerly* tested establishing a common LV and HV DC ground, and this does appear to work OK.
I **cannot** guarantee this is safe or recommend this however, mainly because the HV output side is not completely galvanically isolated from the LV input side due to the out centre-tap being used to feedback to the input oscillator.

Since the module does not have any smoothing capacitors on the DC output, I do see some significant HV AC ripple leaking through:

| Input | LV-HV Ground | DC out | LV- to HV- (AC) | LV- to HV+ (AC) |
|-------|--------------|--------|-----------------|-----------------|
| 9V DC | isolated     | 143V   | 210Vrms         | 210Vrms         |
| 9V DC | common       | 149V   | 0Vrms           | 505Vrms         |

Adding a 47nF smoothing capacitor to the DC output seems to effectively eliminate the AC ripple with a common ground:

| Input | LV-HV Ground | DC out | LV- to HV- (AC) | LV- to HV+ (AC) |
|-------|--------------|--------|-----------------|-----------------|
| 9V DC | isolated     | 203V   | 122Vrms         | 122Vrms         |
| 9V DC | common       | 203V   | 0Vrms           | 0Vrms           |

![test-isolation](./assets/test-isolation.jpg)

## Credits and References

* [LEAP#828 220V DC Boost Converter Module](../220vBoostConverterModule/)
* [Royer oscillator](https://en.wikipedia.org/wiki/Royer_oscillator)
* ["12V to 220V Step UP Power Module 35W DC-AC Boost Inverter Module Dual Channel Inverse Converter Booster Module Power Regulator" (aliexpress seller listing)](https://www.aliexpress.com/item/1005004323330760.html)
    * Purchased from A+A+A Store for S$1.58 (Nov-2026)
* ["New 1 Pc Flame/Candle Shapes E14 3W Fire LED Light Edison Bulb Lighting Vintage Flickering Effect Tungsten Novel Candle Tip Lamp" (aliexpress seller listing)](https://www.aliexpress.com/item/1005002870869026.html)
    * purchased for SG$1.35 each (Nov-2021)
    * no longer offered by this seller
* ["1Pc White Mini Screw Lamp Base E12 E14 E17 Supporto Lamp Holder Light Bulb Socket Holder Adapter Lamp Fixing Base Accessories" (aliexpress seller listing)](https://www.aliexpress.com/item/1005010020673536.html)
    * E14 lamp holder purchased for SG$1.96 (Jan-2026)
* [FR207 Datasheet](https://www.mouser.com/datasheet/2/395/FR201-231688.pdf)
* [2SA1488 Datasheet](https://www.semicon.sanken-ele.co.jp/sk_content/2sa1488_ds_jp.pdf)
