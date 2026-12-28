# Episode 7 narration: buck converter, 24 V to 5 V

The voice-over of the video, word for word.

## 1. Cold open

The blue line is the input. It climbs from 6 volts to almost 25. The yellow line is the output. It stays right there, at 5 volts.

## 2. Title

(No narration: title and music.)

## 3. Why not a regulator?

We have 24 volts, and we need 5. A 7805 can do that, but it burns everything it doesn't use. At 1 amp, that's 19 watts of heat.

A buck converter does the same job, and loses only about 1 watt.

## 4. How it works

The trick is something we already know: PWM. If we switch 24 volts on for about one fifth of the time, the average is about 5 volts.

But we don't want pulses, we want a steady 5 volts. So we add an inductor, a diode and a capacitor.

Switch on: current flows from the 24 volts through the inductor, and the inductor stores energy. Switch off: the inductor keeps the current flowing, now through the diode. And the capacitor smooths what's left.

## 5. The chip turns the knob

In Episode 3, we turned the knob ourselves. Here, the LM2576 does it for us. The switch and the PWM are inside, and it runs 52 thousand times per second.

These resistors send a small part of the output back to pin 4. The chip adjusts the PWM until that pin is at 1.23 volts. So the resistors set the output.

With 10 kilohms on top and 3.33 below, we get 4.92 volts. I didn't have a 3.3, so it's a 3 kilohm and a 330 ohm in series.

And if we replace the top resistor with a potentiometer, we get to choose the output. With a 10 kilohm pot, and 1 kilohm below it, it goes from 1.2 up to 13.5 volts.

## 6. The board

Here's the board. The input capacitor sits close to the chip. The stripe of the diode goes to the switch side. Then the inductor, and 1000 microfarads at the output.

The leads of this diode are too thick for a breadboard, so I soldered thin wires to them.

The red LED is the input, and the blue one is the output.

## 7. The test

The load is a 100 ohm resistor, with the meter in series, so it shows the current. On the scope, yellow is the output and blue is the input. Each one has its own scale.

Power on. 21 volts in, 5 volts out, and about 50 milliamps.

Now I turn the input down. 15. 10. 8. The output doesn't move, and neither does the current.

But below about 6 volts, the output starts to drop. A buck converter can only step down, so the input has to stay above the output.

Back up, all the way to almost 25 volts. And we're still at 5.

## 8. Wrap-up

So: one chip, one inductor, one diode, and a steady 5 volts from almost any input. That's how we'll power our motor controller later, from a single 24 volt supply.

Next time, we move a few wires, and this same chip gives us minus 12 volts.

The schematic, the breadboard drawing, the simulation and this script are on GitHub, and the datasheet link is in the description.
