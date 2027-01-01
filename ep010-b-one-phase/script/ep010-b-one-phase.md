# Episode 10-b narration: one phase

The voice-over of the video, word for word.

## 1. Cold open

Watch the white pointer. We push it away, and it stays there. Now we turn up the knob, and it comes back by itself. That's one phase of our motor driver, and today we build it.

## 2. Title

(No narration: title and music.)

## 3. Three states

A brushless motor has three wires, and each one needs the same circuit. We call that a phase. HIGH and LOW tell us the voltage on that wire.

HIGH means the wire is connected to the plus of the motor supply. LOW means it's connected to ground, so it's at zero volts. And OFF means it's not connected to anything.

Why do we need both? Because current only flows from a high voltage to a low one. It goes into the motor through the HIGH wire, and comes out through the LOW wire.

To do that, each phase has two MOSFETs. Q1, the top one, makes the wire HIGH. Q2, the bottom one, makes it LOW. They must never be on together, because that's a short circuit.

## 4. The circuit

The PWM comes from our TL494 board, from the last episode. It goes to an IR2110, the gate driver we already used, and the IR2110 drives Q1 and Q2.

The point between them is A, and that's where the motor wire goes. The other end of the load is X. It takes the place of the second motor wire, so when A is HIGH, X goes to ground.

We only have one PWM wire, and we move it by hand. On pin 10, it drives Q1. On pin 12, it drives Q2. With one wire, both can't be on at the same time.

## 5. HIGH: how the PWM turns on Q1

Let's start with HIGH: Q1 connects point A to the motor supply.

The PWM goes into pin 10. The IR2110 makes it stronger, and it comes out of pin 7. It goes through this 100 ohm resistor to the gate of Q1, and Q1 turns on.

Now the current can flow. It comes from the motor supply, goes through Q1 to point A, then through the load, and back to ground.

Here is the same path on the breadboard. The signal goes in here, comes out on the other side of the chip, and arrives at the gate. Then the current goes from the plus rail, through Q1 and the load, to ground.

## 6. The 1 µF capacitor

There is one problem. To stay on, the gate of Q1 must be about 10 volts above point A. But when Q1 is on, A is at 24 volts, so the gate needs almost 35. Where does that come from?

From this capacitor. When A is low, it charges from our 12 volts. When A goes up, the capacitor goes up with it, and the chip uses it to keep Q1 on. That's why Q1 always needs a short pause, and our TL494 always leaves one.

## 7. HIGH on the bench

First we test with a big resistor instead of the motor. We turn the knob, and the green LED follows it.

On the scope, yellow is the PWM and blue is point A. They go up together, but the PWM is only 4 volts, and point A is 24.

## 8. LOW: how the PWM turns on Q2

Now LOW: Q2 connects point A to ground. We turn off the supplies and move two wires. The PWM goes to pin 12, and X goes to the motor supply.

This time the signal comes out of pin 1, goes through this 10 ohm resistor, and turns on Q2. The current goes through the load in the other direction: from X to A, and through Q2 to ground.

And on the breadboard: in on pin 12, out on pin 1, and along this wire to the gate of Q2. Q2 doesn't need the capacitor, because its source is already at ground.

## 9. LOW on the bench

Now the blue LED follows the knob.

And look at the scope: when the PWM goes up, point A goes down. That's correct, because Q2 connects A to ground.

## 10. Our mistake

The first time we tried HIGH, the LED stayed off. We thought the LED was burnt, and we even changed it. Then we put the scope on pin 1, and it was pulsing. But pin 1 drives Q2, not Q1.

The PWM wire was on pin 12 instead of pin 10, only two holes away. So if yours doesn't work, don't change parts yet. Count the pins from the notch, and check which output is pulsing.

## 11. Now the motor

Now we take out the resistor and connect a motor: brown to A, and grey to X. The third wire stays open. We lower the supply to 3 volts, with a 1 amp limit, because a motor that isn't turning takes a lot of current.

With no PWM, the shaft moves freely. We turn up the knob, and it jumps to one position and stays there. It doesn't spin, because this is only one step.

With more PWM, it's hard to move. With very little, we can push it away. So the PWM controls how strong the motor is.

One last detail. Our supply is 3 volts, but point A goes up to almost 4. When Q2 turns off, the current in the motor can't stop suddenly. It goes through the diode inside Q1, and that adds about 0.8 volts. It's our flywheel diode again, but this time it's already inside the MOSFET.

## 12. What comes next

That's one phase. Our motor needs three, and then a circuit that decides which one is high, which one is low, and which one is off. That's what makes it spin.

The schematic, the breadboard diagram, the simulation and this script are on GitHub, and the datasheets are in the description.
