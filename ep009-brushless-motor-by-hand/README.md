# Episode 9: brushless motor, turned by hand

▶️ **Video:** link coming soon

A brushless motor has no brushes to change the current from coil to coil. Something else has to do it. In this episode we do it by hand, with a power supply and two clips, to see how the motor works before we build any electronics.

![The motor and the breadboard](media/ep009-brushless-motor-by-hand.jpg)

## Before you start

- **Set the supply to 3 V, with a 1 A limit.** The coils are only 1.6 Ω, so the supply will sit at the 1 A limit, at about 1.6 V. That is normal.
- **Don't set a high voltage, even with the current limit on.** While the clips are in the air, the supply goes back up to the voltage you set. When they touch the wires again, its output capacitor can send a short burst above the limit.
- **Don't hold a step for long.** The coils get warm, and a 3D-printed frame can soften. Stop if a coil is too hot to touch.
- Keep the bare joints and the star point from touching each other.

## The motor

| Part | Value |
| --- | --- |
| Coils | 12, in three groups of four: yellow, red and blue, in that order, clockwise |
| Magnets | 8, north and south in turns, so 4 pairs |
| Connection | Star: the ends of the three groups are joined together |
| Resistance between any two wires | 1.6 Ω |

![Winding diagram](media/ep009-brushless-motor-by-hand-winding.png)

The files to build this motor, with the STL files and the list of materials, will come later in the series, when the control circuits are ready.

## The six steps

Only one clip moves at each step.

| Step | + clip | − clip | Left open | Rotor |
| --- | --- | --- | --- | --- |
| 1 | Yellow | Red | Blue | 15° |
| 2 | Yellow | Blue | Red | 30° |
| 3 | Red | Blue | Yellow | 45° |
| 4 | Red | Yellow | Blue | 60° |
| 5 | Blue | Yellow | Red | 75° |
| 6 | Blue | Red | Yellow | 90° |

- **Six steps are a quarter of a turn.** Repeat them four times, 24 steps, for a full turn.
- **For the other direction,** do the steps in reverse order.
- **To start at 0°,** connect step 6 once, and mark where the rotor points.
- "Red" in the table is the red group of coils, not the red clip.

![All 24 steps](media/ep009-brushless-motor-by-hand-24-steps.png)

There is also a [PDF to print](media/ep009-brushless-motor-by-hand-24-steps.pdf).

## With another brushless motor

The same six steps work with any three-wire brushless motor connected in the same way. Use the names A, B and C for yellow, red and blue. Two things can change:

- **The angle of each step:** 360° ÷ (6 × pairs of magnets).
- **The direction:** if it turns the other way, swap any two wires.

If the motor also has five thin wires, they are for the Hall sensors. Leave them disconnected, and don't connect the supply to them.

## Measured in the video

| Step | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Expected | 15° | 30° | 45° | 60° | 75° | 90° |
| Measured | 15° | 31° | 47° | 61° | 77° | 93° |

The angles are measured on the video picture, so they can be off by a few degrees. The clip was filmed with the supply set to 24 V and the same 1 A limit. 3 V gives the same current and is a better choice.

## What comes next

A driver has two jobs: change the steps many times per second, and control the current. With the motor stopped, 24 V on 1.6 Ω would give 15 A and burn the coils. So the next episode makes the PWM, with a TL494.

## Files

| File | What it is |
| --- | --- |
| [`media/`](media) | Photo, winding diagram, and the 24-step table as PNG and PDF |
| [`script/ep009-brushless-motor-by-hand.md`](script/ep009-brushless-motor-by-hand.md) | The video's narration, word for word |
| [`script/ep009-brushless-motor-by-hand.srt`](script/ep009-brushless-motor-by-hand.srt) | Captions |
