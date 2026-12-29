# Episode 8 narration: inverting converter, 24 V to −12 V

The voice-over of the video, word for word.

## 1. Cold open

One power supply, plus 24 volts. We turn it on, and the output goes the other way: minus 12.

## 2. Title

(No narration: title and music.)

## 3. Below ground

This is the buck converter from the last video. Now we swap two parts: the inductor goes to ground, and the diode goes to the output.

Switch on: current flows from the 24 volts, through the inductor, down to ground. The inductor stores energy, and the output gets nothing.

Switch off: the inductor keeps pushing current down to ground, and the only place it can take it from is the output. So the output goes below ground. That's our negative voltage.

## 4. The trick with the ground pin

But the LM2576 only knows how to make a positive voltage. So we play a trick on it: we connect its ground pin to the output.

The chip still sees 12 volts between its ground pin and the real ground. For the chip, everything is normal. For us, its ground pin is at minus 12.

There's a price. The chip now sees the input plus the output: 24 plus 12 is 36 volts, and its limit is 40. And its metal tab is at minus 12, so it must not touch ground.

## 5. The board

We start from the board of the last video, and change only a few wires and resistors. The big parts stay where they are.

But be careful with the bottom rails. The plus rail is now ground, and the minus rail is minus 12 volts.

One more thing: this circuit needs a lot of current for a moment when it starts. So we set the limit of the power supply to 5 amps.

## 6. The test

The load is a 150 ohm resistor, with the meter in series. Blue is the input, and yellow is the output. Right now, both are at zero.

Power on. The input goes up to 24 volts, and the output goes down, to minus 12. The load gets 78 milliamps.

Now I turn the input down. 20 volts. 16. 12. The output doesn't move.

At 9 volts, the input is lower than the output, and it's still minus 12. The buck converter can't do that.

But don't go too low. The lower the input, the more current the circuit needs. And if it stops, it has trouble starting again: here, it needed 8 volts. For real use, I'd keep the input at 12 volts or more.

## 7. Noisy? Check your wires

By the way, my first try looked like this. The output was still minus 12 volts, but with spikes of several volts.

It wasn't the converter. One lead of the inductor was loose. When it loses contact, even for an instant, the current in the inductor has nowhere to go, and we get a spike.

I fixed the lead, and the line is clean. So if your output is noisy, check your connections first.

## 8. Wrap-up

So why do we want a negative voltage? Audio amplifiers and op-amps often need both, plus 12 and minus 12. Now we can make both from a single supply.

Next time, we add one MOSFET, and this same chip will step the voltage up.

The schematic, the breadboard drawing, the simulation and this script are on GitHub, and the datasheet link is in the description.
