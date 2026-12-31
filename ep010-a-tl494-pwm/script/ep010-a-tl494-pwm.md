# Episode 10-a narration: how the TL494 works

The voice-over of the video, word for word.

## 1. Cold open

This chip turns a knob into PWM. It's the TL494, and it will control the PWM signal that translates into the power of our brushless motor. Today, we go through all of it: what every pin does, and which ones we need.

## 2. Title

(No narration: title and music.)

## 3. The plan

We made PWM before, with a 555. The TL494 was made for this job. It has its own 5 volt supply, one knob takes the PWM from zero to almost full, and later it can also limit the motor current.

It has 16 pins. We start with the ones that make our PWM, and then we look at the rest.

## 4. Power: pins 12, 7 and 14

Pin 12 is the supply, from 7 to 40 volts. We use 12. Pin 7 is ground.

Pin 14 is an output. The chip makes its own 5 volts there, and it can give up to 10 milliamps. That's enough for our knob and our LED.

## 5. The sawtooth: pins 5 and 6

Every PWM needs a rhythm. The resistor on pin 6 sets a constant current, and that current charges the capacitor on pin 5. The voltage goes up in a straight line, drops to zero, and starts again. That's a sawtooth.

The frequency is 1.1 divided by R times C. With 5.6 kiloohms and 10 nanofarads, we get about 20 kilohertz. Most people can't hear that, so the motor won't whistle.

## 6. The knob: pin 4

Inside the chip, a comparator looks at two voltages: the sawtooth, and the voltage of our knob on pin 4. When the sawtooth is higher, the output is on. When it's lower, the output is off.

So a high knob voltage gives short pulses, and a low one gives long pulses. Above about 3 volts, the sawtooth never gets there, and the output stays off.

This pin is called dead-time control, because it sets how long the output must stay off. Even at zero volts, the chip keeps it off for about 4% of the time. So the maximum is about 96%.

## 7. The output: pins 8 and 9

The output is a transistor, and both of its ends come out: pin 8 is the collector, and pin 9 is the emitter. The chip lets us choose how to connect them.

We connect the collector to 5 volts, and we take the PWM from the emitter. When the transistor is on, the output goes high. When it's off, this resistor pulls it down to zero.

We chose this for safety. If the chip has no power, the PWM is low, and our motor will be off.

## 8. On the bench

Here it is on the scope. This is the sawtooth, this is the knob voltage, and this is the PWM. As the knob voltage goes down, the pulses get wider.

We measured 22.3 kilohertz. The formula said 19.6, but real parts are never exact, and a capacitor like ours can easily be 10% off. The PWM goes from zero to 95%, and its high level is a little over 4 volts.

## 9. The second transistor: pins 10, 11 and 13

Now, the pins we don't use. There is a second transistor, on pins 10 and 11. We left it alone, because we only need one small signal, and one transistor is plenty.

Pin 13 decides how the two work together. With pin 13 to ground, like ours, both switch at the same time. We could connect them in parallel, to share more current.

With pin 13 to 5 volts, they take turns. This is called push-pull. Each one works at half the frequency, and never more than 48% of the time. It's used in power supplies with a transformer, where each transistor drives one half of the winding.

Could they drive the top and bottom MOSFETs of our motor? No. For that, one must be on when the other is off. Here, there are times when both are off. That job belongs to our gate driver.

## 10. The error amplifiers: pins 1, 2, 15, 16 and 3

The last part is how the chip corrects itself. Imagine a power supply that must stay at 5 volts. Something has to watch the output and change the PWM when it moves.

That's the error amplifier. It compares two voltages: the one we measure, on the plus input, and the one we want, on the minus input. If the measured one is too high, the amplifier's output goes up.

That output goes to a second comparator, with the same sawtooth. It works like our knob: a higher voltage makes shorter pulses. So the power supply goes back down. This is feedback.

Now two voltages want to control the PWM: the knob and the feedback. The higher one wins. In other words, the one that asks for less power always wins.

There are two of these amplifiers, on pins 1 and 2, and on pins 16 and 15. Both outputs meet inside the chip, and that point is pin 3, the feedback pin. In a power supply, we put a resistor and a capacitor here, so the correction is smooth and the output doesn't swing up and down.

In our circuit, nothing is measured yet, so we park both amplifiers. The plus inputs go to ground, and the minus inputs go to 5 volts. Their outputs stay low, and only the knob is in control. That's why pin 3 is not connected.

## 11. In our motor driver

So what will the TL494 do in our driver? Two things.

First, the PWM from pin 9 will set how much power the motor gets. That part works today.

Second, later, one error amplifier will watch the motor current. If the current gets too high, the pulses get shorter, before anything gets too hot. That's why we chose this chip and not the 555.

Next, in episode 10-b, we connect this PWM to a gate driver and two MOSFETs, the first of the three phases of our motor.

The schematic, the breadboard diagram, the simulation and this script are on GitHub, and the datasheet is in the description.
