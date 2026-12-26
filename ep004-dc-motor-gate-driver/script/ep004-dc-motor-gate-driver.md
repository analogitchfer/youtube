# Episode 4 narration: driving a 24 V DC motor

The voice-over of the video, word for word.

## 1. Cold open

One knob, a five volt timer, and a twenty-four volt motor. Let's connect them, one block at a time.

## 2. Title

(No narration: title and music.)

## 3. The problem and the plan

In a previous video, we got full control of a PWM signal from a 555. Now we want that signal to control a motor.

This one is rated for 24 volts and 200 watts. That's more than eight amps. The 555 can deliver 200 milliamps, at most. So the 555 can't power the motor. It can only tell something else when to switch.

That makes four blocks. The 555 makes the signal. A gate driver, the IR2110, makes it stronger. A MOSFET, the IRFZ44N, switches the 24 volts. And then the motor.

We'll add them one at a time, and test each one with an LED before we go on. If something doesn't work, we know where to look: the part we just added.

## 4. How it works

First, a change to the 555 circuit. Previously we used two potentiometers. Now it's just one, ten kilohms. The middle leg goes to pin 7, and each end goes to its own diode.

When you turn it, one side gains exactly what the other side loses. So the on time changes, and the frequency stays almost the same. With the same 0.1 microfarad capacitor as before, that's about one kilohertz.

Next, why do we need a gate driver? The gate of a MOSFET behaves like a small capacitor. To turn it on, you fill it. To turn it off, you empty it. In between, the MOSFET is only half on, and that's when it gets hot. So we want to do it fast.

The IR2110 can push and pull about two amps, for a very short time. In the simulation, the gate switches in about a tenth of a microsecond.

It also has two supply pins. Pin 9 takes 5 volts, the same as the 555, so it understands our signal. Pin 3 takes 12 volts, and that's what reaches the gate. Five volts in, twelve volts out.

One check before we connect them. On a five volt supply, the output of the 555 doesn't reach five volts. On the scope, it's about 3.9. The driver needs at least 3.1, so that's enough. We can connect them directly.

The last part is this diode, across the motor. A motor is also a coil, and the current in a coil can't stop at once. When the MOSFET turns off, that current needs somewhere to go. The diode sends it back around through the motor. Without it, the voltage jumps, and that can destroy the MOSFET.

## 5. Simulation

Here is the whole circuit in simulation. The label on the motor doesn't say much, so its resistance and inductance are my estimates.

The gate switches between zero and twelve volts. Now look at the motor current. When the MOSFET turns off, it doesn't drop to zero: the coil keeps it going, through the diode. With the knob at half, it goes up and down between about 3 and 14 amps, a thousand times per second.

On average, the motor takes about 8.6 amps, but the supply gives only 4.9. The rest is that current going around through the diode. So the number on your power supply is not the motor current.

Now the start. A motor that isn't turning has very little to hold the current back. With full power at once, the simulation gives over 40 amps. If we turn the knob up over one second instead, with a light load, it stays under 10. So we always start with the knob at minimum.

## 6. Build and test

Step one, the 555, on five volts. This is the board from the previous video, with one potentiometer instead of two.

The scope is on pin 3. The frequency stays close to one kilohertz, from one end of the knob to the other. The on time goes from about 8 percent to almost 100.

The green LED is on the same pin, so it follows the signal: dim at one end, bright at the other.

Step two, the gate driver. Pin 3 of the 555 goes to pin 12 of the IR2110. Its output is pin 1, and for now it only drives an LED, through a ten kilohm resistor.

Pin 11 is the shutdown input. Connect it to ground, or the output may stay off.

Turn the knob, and the LED dims and brightens. It's really flashing, about a thousand times per second. We just see the average.

Here are both signals. The yellow one is the 555, at 3.9 volts. The blue one is the driver, at about 12. When I turn the knob, they move together: same frequency, same on time. Only the voltage is different.

Step three, the MOSFET. Pin 1 of the driver goes to the gate, through a ten ohm resistor. A ten kilohm resistor from the gate to ground keeps the MOSFET off when nothing is driving it.

A second LED, the yellow one, goes on the 24 volt side, with a ten kilohm resistor in series. The current goes from 24 volts, through the LED, into the drain, and out of the source to ground.

We have three supplies now: 5, 12 and 24 volts. All the grounds have to be joined. Without that, the signal has no way back.

The knob still works, but now a five volt signal is switching 24 volts.

Now the blue signal is the drain of the MOSFET, and it goes from almost zero to about 24 volts. It looks upside down, and that's correct. When the 555 goes high, the MOSFET turns on and pulls the drain down to ground. That's when the LED lights up.

Here the 555 is high 67 percent of the time, and the drain is high the other 33.

## 7. The motor

Before the motor, we add capacitors, right next to the driver. Every time the gate switches, the driver needs a short, strong burst of current. The supply is at the end of long wires, and they can't deliver it that fast.

In a simple simulation, without capacitors, the 12 volt supply jumps between about 3 and 28 volts. That's more than the driver can take. With them, it stays within half a volt.

Step four, the motor. The yellow LED comes off, and the motor takes its place, between 24 volts and the drain.

A motor needs two more parts. The flyback diode: this is a Schottky, a 15SQ045. The stripe goes to the positive side. And a 1,000 microfarad capacitor, across the 24 volts.

This is a short test with nothing on the shaft, so the power side is still on the breadboard. With a load, don't do that. Use thick wires, off the breadboard, put the MOSFET on a heatsink, and add a ten amp fuse.

The knob is at minimum, and the 24 volts go on last.

And it turns. More on time, more speed. Less on time, less speed.

Now, listen to it.

(Five seconds of sound from the bench, no narration.)

That tone is our PWM. One kilohertz is easy to hear, and the motor works a bit like a speaker. A smaller capacitor in the 555 circuit would raise the frequency until we can't hear it.

One warning. At minimum, the motor isn't off: it still gets about 8 percent. Here, that's not enough to turn it, but yours may turn. To stop it, switch off the 24 volts first.

## 8. Wrap-up

So: the 555 makes the signal, the gate driver makes it stronger, the MOSFET switches the power, and the diode protects it. One knob controls the speed.

For now, the motor turns in one direction only. Going forward and backward takes four MOSFETs, and we'll get there.

The schematics, the simulation files and this script are on GitHub, and the links to the datasheets are in the description.
