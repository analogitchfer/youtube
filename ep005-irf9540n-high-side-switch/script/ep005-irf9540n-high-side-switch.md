# Episode 5 narration: driving a MOSFET on the high-side

The voice-over of the video, word for word.

## 1. Cold open

Press a button, and an LED turns on. We did this in our second video. But this time, the MOSFET is driving on the high-side.

## 2. Title

(No narration: title and music.)

## 3. What changes

On the low side, the MOSFET sits between the load and ground. On the high side, it sits between the supply and the load.

For that, we use a P-channel MOSFET, the IRF9540N. It works upside down. The source goes to 24 volts. When the gate is also at 24 volts, it's off. Pull the gate lower, and it turns on.

So R2, the resistor that keeps it off, now goes up to 24 volts instead of down to ground. And the button pulls the gate down, through R1.

## 4. Why use the high side?

With a low-side switch, the load is still connected to 24 volts, even when it's off. With a high-side switch, off means no voltage on the load.

That's safer. Say the switch is off, and a loose wire from the load touches ground. On the low side, that can turn the load on by itself. On the high side, nothing happens.

And the load can stay connected to ground. In a car, for example, the metal body is the ground, so many loads are switched on the high side.

## 5. Why not always?

There are two problems, and both are in the datasheet.

The first is the on-resistance. For the IRF9540N, it's 117 milli ohms at most. The IRF540N is an N-channel part with the same 100 volt rating, and it has only 44 milli ohms. At 8 amps, that's about 7 and a half watts of heat, against less than three. For an LED, it doesn't matter. For a motor, it does.

The second is the gate limit, plus or minus 20 volts. It's the same number as on the IRFZ44N, but here it's much easier to break. The gate is measured from the source, and the source is at 24 volts. If the button pulled the gate straight to ground, that would be minus 24. Too much.

That's why R1 and R2 are both ten kilo ohms. They split the 24 volts in half, so the gate stops at 12. That's inside the limit, and enough to turn the MOSFET fully on.

It also means that a five volt signal can't turn it off. Five volts is still 19 volts below the source. To drive it from a Raspberry Pi, we'd need a small transistor in between.

## 6. On the breadboard

Here's the breadboard. Holes with the same color are connected. We need only one supply, 24 volts.

Pin 3, the source, goes to 24 volts. Pin 2, the drain, goes to the LED, and then through R3 to ground. Pin 1, the gate, sits between R1 and R2.

With the button released, the gate is at 24 volts, and the LED is off. Press it, and the gate drops to 12. The LED turns on.

## 7. Wrap-up

So: the low side is simpler, and wastes less power. The high side is safer, and keeps the load on ground.

To run a motor forward and backward, we need both. That's where this series is going.

The schematic, the breadboard drawing, the simulation and this script are on GitHub, and the datasheet links are in the description.
