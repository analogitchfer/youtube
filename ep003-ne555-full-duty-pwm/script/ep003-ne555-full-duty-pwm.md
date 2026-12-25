# Episode 3 narration: full PWM control with an NE555

The voice-over of the video, word for word.

## 1. Cold open

Use two potentiometers to set the duty cycle and the frequency, for full control of a PWM signal, from one 555.

## 2. Title

(No narration: title and music.)

## 3. The problem and the plan

In a previous video, we built the astable circuit from the 555 datasheet. It worked, but it had two limits.

The output could never be high for less than half the time. And changing the duty cycle also changed everything else.

The reason is RB. The capacitor charges through RA and RB, and discharges through RB. The same resistor is in both paths, so you can't change one without the other.

The plan is to give each path its own resistor. We need two extra parts for that: two small diodes, 1N4148s. A diode lets current through in one direction only, so each one opens one path and blocks the other.

And instead of fixed resistors, we'll use two potentiometers, ten kilohms each.

## 4. How it works

Let's follow the current. While the output is high, the capacitor charges. Current flows from five volts, through RA, through potentiometer 1, through diode 1, and into the capacitor.

Diode 2 points the other way, so potentiometer 2 is out of the circuit.

When the capacitor reaches two thirds of the supply, the output goes low, and pin 7 connects to ground. Now the capacitor drains through diode 2, through potentiometer 2, and into pin 7. This time, diode 1 blocks.

So each potentiometer has one job. Potentiometer 1 sets the high time. Potentiometer 2 sets the low time.

More resistance means a slower capacitor, and a longer time.

RA is a fixed resistor, one kilohm, and it has to stay. Pin 7 connects to ground on every cycle. Without RA, it would short the five volt supply.

In that previous video, each time was 0.693 times R times C. The diodes change that number. Each one drops about half a volt, so the capacitor charges and discharges more slowly. With a five volt supply, the simulation gives about 0.88.

So the high time is about 0.88 times RA plus potentiometer 1, times C. The low time is about 0.88 times potentiometer 2, times C.

With C at 0.1 microfarads, every ten kilohms adds a little less than one millisecond.

One thing to keep in mind: the period is the high time plus the low time. If you turn only one knob, the duty cycle changes, and the frequency changes too. To keep the frequency the same, turn one up and the other down by the same amount.

## 5. Simulation

Here's the circuit in LTspice. First, potentiometer 2 stays at its maximum, 10 kilohms, and we only change potentiometer 1.

Near zero, the output is high 9 percent of the time. At 5 kilohms, 37 percent. At 10, both sides are nearly equal: 51 percent. The low time never moves: 0.93 milliseconds in all three.

Now the other knob. Potentiometer 1 stays at 10, and potentiometer 2 goes down. At 5 kilohms, 67 percent. At 1, 91 percent. This time, the high time never moves.

From one end to the other, that's about 9 to 98 percent. The low end stops at 9 because RA, 1 kilohm, is always in the charging path.

## 6. Build

On the breadboard, pin 1 goes to ground, pins 4 and 8 go to five volts, and pins 2 and 6 are joined, with the capacitor to ground.

RA goes from five volts to pin 7. From pin 7, two diodes leave in opposite directions, and each one goes to its own potentiometer. The black band marks the cathode, the side the current comes out of.

On the schematic, the potentiometer comes before the diode. On the board, it's the other way around. They're in series, so it makes no difference.

The middle legs of both potentiometers go back to the capacitor. The third leg of each one isn't used.

On the left is potentiometer 1, the high time. On the right is potentiometer 2, the low time.

The blue LED shows that the power is on. The yellow one lights while the output is low, just like in that previous video.

## 7. On the bench

The scope is on the output, pin 3. Potentiometer 2 is at its maximum, and I start with potentiometer 1, the high time.

At its minimum, the pulses are thin: high for about 0.1 milliseconds, a duty cycle of 10 percent. The basic circuit could never do that.

As I turn it up, the pulses get wider. The high time reaches 0.98 milliseconds, and the duty cycle reaches 52 percent.

Look at the low time: it stays at about 0.9 milliseconds the whole way.

The simulation said 9 to 51 percent. The board gives 10 to 52.

Now potentiometer 2, the low time. This time the pulses keep their width, about a quarter of a millisecond. It's the space between them that shrinks, from 0.89 to 0.24 milliseconds.

The duty cycle goes from 22 to 51 percent, and the frequency more than doubles, because every cycle is now shorter.

And with potentiometer 1 turned up and potentiometer 2 turned down, the output is high 91 percent of the time.

## 8. Wrap-up

So: two diodes split the charge and discharge paths, and each potentiometer controls one of them. One sets the high time, the other sets the low time.

Next, we'll put this signal to work, driving a 24 volt DC motor. The 555 can't do that alone: its output is good for two hundred milliamps at most, and the motor needs several amps. For that, we'll bring back the MOSFET from the previous video, and add a gate driver.

The LTspice files and this script are on GitHub, and the link to the datasheet is in the description.
