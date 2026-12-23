# Episode 1 narration: NE555 astable and PWM

The voice-over of the video, word for word.

## 1. Cold open

We’ll take a look at the 555 and the very basics of PWM.

## 2. Title card

(No narration: title and music.)

## 3. The datasheet and the plan

The 555 is one of the oldest chips still in production going back to 1973.

It has eight pins. Power on pin 8, ground on pin 1, and output on pin 3.

Inside, three equal resistors divide the supply into two reference levels: one third and two thirds of VCC. Two comparators watch pin 2, trigger, and pin 6, threshold, against those levels. They set and reset a flip-flop, and the flip-flop drives the output and a discharge transistor on pin 7.

Pin 4 resets everything when it’s pulled low. Pin 5, control, is the two-thirds point of the divider itself, so you can reach in and move it.

Here’s the plan for this video. This is Section 6.3.2 of the datasheet, Astable Operation, and the circuit we’ll build is Figure 6-5. First we’ll work out why it oscillates. Then we’ll use equations 1 to 6 to predict its frequency and duty cycle, check that prediction in LTspice, build it on a breadboard, and measure it with a scope.

The datasheet’s example uses 5 and 3 kilohms and 0.15 microfarads. I’m using parts I had on hand: 4.7 and 3 kilohms, and 0.1 microfarads. The equations work for any values, so let’s see how close they get.

## 4. How it works

In Figure 6-5, trigger and threshold, pins 2 and 6, are tied together and connected to the timing capacitor. So the chip is watching one thing: the capacitor voltage.

At power-up the capacitor is empty, below one third of the supply. The trigger comparator sets the flip-flop: the output pin goes high, and the discharge transistor turns off. Current flows from the supply, through RA and RB, into the capacitor.

When the capacitor reaches two thirds of the supply, the threshold comparator resets the flip-flop. The output goes low, and pin 7 connects the point between RA and RB to ground. Now the capacitor drains through RB alone, until it falls back to one third. The output goes high again, and the cycle repeats.

Charging goes through RA plus RB. Discharging goes through RB only. That’s why the high time is longer than the low time.

Here’s the whole relationship in one picture. Every time the capacitor reaches 3.33 volts, the output drops to zero. Every time it falls to 1.67 volts, the output jumps back up. The output tells you which way the capacitor is going: high while it charges, low while it discharges.

Where do those two levels come from? Inside the chip, three equal resistors sit in series between VCC and ground. With 5 volts, the upper junction sits at 3.33 volts and the lower one at 1.67. The upper junction is the reference for the threshold comparator on pin 6. The lower one is the reference for the trigger comparator on pin 2.

The threshold comparator asks one question: is pin 6 above two thirds? If it is, it resets the flip-flop, and the output goes low. The trigger comparator asks: is pin 2 below one third? If it is, it sets the flip-flop, and the output goes high. Between the two levels neither comparator acts, and the flip-flop simply remembers the last decision. That memory is what turns two levels into a steady on-off rhythm.

A divider scales with the supply. At 9 volts the levels move to 3 and 6 volts, but the capacitor still travels from one third to two thirds, so the timing stays the same. Equal resistors also put the lower level at exactly half the upper one, and that’s where the 0.693 in the formulas comes from.

One more detail in the simulation: the very first high pulse is longer. The capacitor starts at zero, not at one third, so the first charge takes about 1.1 time constants instead of 0.693: about 0.85 milliseconds instead of 0.53.

Each half of the cycle is an RC curve between one third and two thirds of the supply. That always takes 0.693 time constants, the natural log of two. So the high time is 0.693 times RA plus RB, times C. The low time is 0.693 times RB, times C.

With the parts on my bench, RA is 4.7 kilohms, RB is 3 kilohms and C is 0.1 microfarads. RA plus RB is 7.7 kilohms. Times 0.1 microfarads, times 0.693, gives 0.534 milliseconds high. RB alone gives 0.208 milliseconds low. Together, 0.742 milliseconds: about 1,346 cycles per second.

The output is high for 0.534 out of every 0.742 milliseconds. That fraction, 72 percent, is the duty cycle. Both thresholds are fractions of the supply, so neither the frequency nor the duty cycle depends on it.

And that’s PWM. A motor, an LED, or a simple filter can’t follow 1,346 pulses a second; it responds to the average. High 72 percent of the time means 72 percent of the high level: with a 5 volt supply, about 3.5 volts.

One thing to notice now: the high time includes RB, and the low time is RB alone. So in this circuit the output is always high more than half the time. We’ll come back to that.

## 5. Simulation

Here’s the same circuit in LTspice. The 555 model is a simplified one I wrote for this channel; it’s in the GitHub folder with everything else.

On the first cycle the capacitor starts from zero, so the first high pulse is longer. After that it bounces between 1.67 and 3.33 volts: one third and two thirds of five. The simulator measures 1,345 hertz and 71.7 percent, within a fraction of a percent of the formulas.

Now let’s use the simulator to try the obvious way to change the duty cycle: change RB. At 1 kilohm the output is high 85 percent of the time, at 30 kilohms 54 percent. But the frequency moves too, from about 2,150 hertz down to 220. In this circuit, duty cycle and frequency are tied together.

## 6. Build

On the breadboard: pin 1 to ground and pin 8 to 5 volts. Pin 4, reset, goes straight to 5 volts, so the timer never resets. RA, 4.7 kilohms, runs from 5 volts to pin 7. RB, 3 kilohms, runs from pin 7 to pins 6 and 2, which are joined. C, 0.1 microfarads, goes from there to ground.

The 1 kilohm pull-up goes from the output, pin 3, to 5 volts, and a 10 nanofarad capacitor across the supply keeps the 555’s switching spikes off the rail. Pin 5 stays open for now.

The scope probe goes on the output, pin 3.

I added two LEDs. The blue one is just a power indicator: it’s on whenever the board has 5 volts. The yellow one sits between 5 volts and the output, so it lights when the output is low, while the 555 is sinking current. It looks steadily lit, but it’s switching about 1,460 times a second, far too fast for the eye.

That’s what the datasheet calls the output driver duty cycle, equation 5: the low time divided by the period, RB over RA plus two RB. Here that’s 28 percent, the other side of our 72. So the yellow LED is on 28 percent of the time, and what you see is that average.

## 7. Measurements

On the scope: 1.46 kilohertz and 71.6 percent, against 1,346 hertz and 72.0 percent from the formulas.

The duty cycle is within half a percent. It depends only on the ratio of the two resistors, so their tolerances mostly cancel. The frequency is about 8 percent high, and that points to the capacitor: the frequency depends on its actual value, and a ceramic 0.1 microfarad part is often allowed 10 or 20 percent either way. This one behaves like about 0.092 microfarads.

## 8. Wrap-up

So: with two resistors and a capacitor, the 555 makes PWM, and the datasheet’s formulas predict the duty cycle within half a percent; the frequency is off only by the capacitor’s tolerance.

But this circuit has two limits: it can’t go below 50 percent, and changing the duty cycle changes the frequency. I may make another video showing how to get around them.

The LTspice files, the 555 model and this script are on GitHub; the link is in the description.
