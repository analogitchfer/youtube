# Episode 6 narration: DC motor, forward and reverse

The voice-over of the video, word for word.

## 1. Cold open

One motor, one knob, and two directions. Forward. Stop. And reverse.

## 2. Title

(No narration: title and music.)

## 3. Four switches

In Episode 4, we drove this motor, but only in one direction. To reverse it, we have to swap its two wires.

We do that with four MOSFETs, two on each side of the motor. This is called an H-bridge, because it looks like the letter H.

Why four? To go both ways, each motor wire needs two: one to connect it to 24 volts, and one to connect it to ground. This motor has two wires, so that's four.

Turn on Q1 and Q4, and the current goes from A to B. That's forward. Turn on Q3 and Q2, and it goes from B to A. That's reverse.

The one at the top gets the PWM, and that sets the speed. The one at the bottom just stays on.

There's one thing we must never do: turn on both MOSFETs on the same side. That connects 24 volts straight to ground.

## 4. Two questions

Q1 and Q3 are on the high side. So why not use the P-channel from the last video? Because at 8 amps, it would get about seven times hotter. There are better P-channels, but with four N-channels, we can use this same circuit for a brushless motor.

So all four are the IRFZ44N, an N-channel. On the high side, its gate has to go above 24 volts. The IR2110 does that with a diode and a capacitor. While A is low, the capacitor charges to about 12 volts. When Q1 turns on, the capacitor goes up with it, and keeps the gate above the supply.

And where's the diode we had across the motor? Here, it would short the supply in one of the two directions. But every MOSFET has a diode inside, and those four do the same job.

## 5. First, with LEDs

As always, we test one block at a time, with LEDs before the motor.

First, Q1 and Q4. The yellow LED follows the knob.

Then, Q3 and Q2. Now the current goes the other way, so the red one lights up instead.

## 6. Run, stop and direction

Now we need a way to choose. This switch is run and stop. It cuts the 5 volts, and all four MOSFETs turn off.

The direction is a jumper cap on three pins. It turns on the bottom MOSFET for that direction, and lets the PWM through to the top one. The cap can only be on one side, so we can never choose both directions at once.

The switch is on stop, and both LEDs are off. Run, and we're in reverse. I'm turning the knob back and forth, just off screen.

Stop. I move the cap to the other side. Run again, and now it's forward.

## 7. The motor

Now, the motor. It goes between A and B. The LEDs stay, to show the direction. We add a 1000 microfarad capacitor across the 24 volts, and set the power supply to a limit of 3 amps.

The knob starts at minimum. Run, and I turn it up slowly. The red LED is on, so this is reverse.

To change direction, I turn the knob down, press stop, and wait until the motor stops.

That wait is important. A motor that is still spinning makes its own voltage. If we reverse it too soon, that voltage adds to the 24 volts, and the current could reach about 40 amps.

Now I move the cap, and run. The yellow LED is on, and the motor goes forward.

## 8. Wrap-up

So: four MOSFETs, two drivers, and one knob. Forward, stop, and reverse.

A brushless motor has three wires, so it needs six MOSFETs. Add one more side to this bridge, and we can drive all three. That's where this series is going.

The schematics, the breadboard drawings, the simulation and this script are on GitHub, and the datasheet links are in the description.
