# Episode 9 narration: brushless motor, turned by hand

The voice-over of the video, word for word.

## 1. Cold open

This is a brushless motor that I made. We connect it to a power supply, it moves one step, and it stops. To keep it turning, something has to change the wires. Today, that's me.

## 2. Title

(No narration: title and music.)

## 3. The motor

Today we go back to motors, and we start with the very basics.

Around the outside there are twelve coils, in three groups of four: yellow, red and blue. They don't move.

In the middle is the rotor, with eight magnets, north and south in turns. Only three wires come out to the breadboard, one for each color.

Between any two of the three wires, we measure about 1.6 ohms. The three pairs give the same value, so the three groups are balanced.

## 4. How it turns

When we send current into one color and out of another, those coils become magnets. They pull the rotor until it lines up with them. Then it stops.

To make it move again, we send the current through a different pair. In a motor with brushes, the brushes do this for us. Here, we have to do it.

## 5. One step

We set the power supply to 3 volts, with a limit of 1 amp. The red clip is plus, and the black clip is minus. For step one, plus goes to yellow, and minus goes to red.

The rotor moves 15 degrees, and it stays there.

## 6. Six steps

There are six ways to connect the three wires. In the right order, only one clip moves each time.

One. Two. Three. Four. Five. Six.

Six steps, 15 degrees each: that's a quarter of a turn. Do it four times, 24 steps, and we have one full turn.

And to turn the other way, we do the same steps in reverse order.

## 7. Two problems to solve

Now we know what a brushless driver has to do. First, change the steps for us, many times per second.

Second, control the current. Today, the power supply did it for us. But to turn fast, a motor needs more voltage. And when it's stopped, 24 volts on 1.6 ohms gives 15 amps, and that would burn the coils. So we need PWM.

## 8. Wrap-up

Next time, we start with the second problem, and we make the PWM with a new chip: the TL494.

And once all the control circuits are ready, I'll share the files to build this motor: the STL files to 3D print the parts, and the list of materials.

The winding diagram, the table of the 24 steps and this script are on GitHub.
