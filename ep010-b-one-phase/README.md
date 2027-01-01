# Episode 10-b: one phase

▶️ **Video:** link coming soon

One phase of a brushless motor driver: the PWM from [Episode 10-a](../ep010-a-tl494-pwm) drives an IR2110, and the IR2110 drives two IRFZ44N MOSFETs. One wire, moved by hand, decides which MOSFET gets the PWM. First we test it with a resistor and two LEDs, and then it moves a real motor to one position and holds it there.

![Schematic](media/ep010-b-one-phase.png)

## HIGH, LOW and OFF

HIGH and LOW are the voltage on the motor wire, point A.

| State | Point A | PWM wire | Wire at X (J4) | LED |
| --- | --- | --- | --- | --- |
| **HIGH** | connected to the plus of the motor supply, through Q1 | IR2110 pin 10 (A22) | bottom − rail | green |
| **LOW** | connected to ground, through Q2 | IR2110 pin 12 (A24) | top + rail | blue |
| **OFF** | not connected | nowhere | any | none |

A and X are the two ends of the load. X takes the place of the second motor wire.

## Before you build it

- **Use only one PWM wire.** If the PWM goes to pins 10 and 12 at the same time, Q1 and Q2 turn on together and short the motor supply.
- **Use only one wire at X.** If J4 goes to the top + rail and to ground at the same time, that is also a short.
- **Turn both supplies off before you move a wire.**
- **The top + rail is the motor supply, and the bottom + rail is 12 V.** Don't mix them up.
- **Turn on the 12 V first, with a 0.1 A limit, and then the motor supply.** Use a 0.2 A limit with the resistor.
- **For the motor, use 3 V with a 1 A limit, and keep each test short.** A motor that isn't turning takes a lot of current.
- **Take the 150 Ω resistor out before you connect the motor.**
- **The metal tabs of Q1 and Q2 must not touch.** Each tab is connected to pin 2.

## How each MOSFET turns on

| | HIGH: Q1 | LOW: Q2 |
| --- | --- | --- |
| PWM signal | pin 10 → pin 7 → 100 Ω → gate of Q1 | pin 12 → pin 1 → 10 Ω → gate of Q2 |
| Load current | motor + → Q1 → A → load → X → ground | motor + → X → load → A → Q2 → ground |
| Point A | goes up with the PWM | goes down when the PWM goes up |

**Why the 1 µF capacitor?** To stay on, the gate of Q1 must be about 10 V above point A. With a 24 V motor supply, that is almost 35 V. The capacitor charges from 12 V while A is low. When A goes up, the capacitor goes up with it, and the chip uses it for the gate. So Q1 always needs a short pause, and the TL494 always leaves one.

## Breadboard

Same color = connected. Column 30 is on the left, and row A is at the top.

![Breadboard](media/ep010-b-one-phase-breadboard.png)

The 5 V, the 12 V, the ground and the PWM come from the TL494 board.

### Test 1: HIGH, with the resistor

![HIGH test](media/ep010-b-one-phase-test-high.png)

### Test 2: LOW, with the resistor

![LOW test](media/ep010-b-one-phase-test-low.png)

![The boards in the video](media/ep010-b-one-phase.jpg)

### Test 3: the motor

Like in the LOW test, but with the motor in place of the resistor, and the motor supply at 3 V with a 1 A limit. One motor wire goes to A (J9), another one to X (G4), and the third one stays open. In the video, brown goes to A and grey goes to X.

The motor doesn't spin. It jumps to one position and holds it, and the knob sets how strong it holds.

## If it doesn't work

Our first try failed, because the PWM wire was on pin 12 instead of pin 10. Before you change any part:

1. Count the pins from the notch, and check where the PWM wire goes.
2. Look at the outputs with a scope, with its ground on the − rail.

| You see | Meaning |
| --- | --- |
| Pin 1 pulses in the HIGH test | The PWM is on pin 12. Move it to pin 10 |
| Pin 1 stays at 0 V in the LOW test | The PWM is not on pin 12 |
| Pin 7 stays at the motor supply voltage in the LOW test, without PWM | Normal: pin 7 follows point A when Q1 is off |

## Parts

| Part | Value | Connection |
| --- | --- | --- |
| U2 | IR2110, 14-pin DIP | gate driver |
| Q1, Q2 | IRFZ44N | top and bottom MOSFET |
| Db | 1N4148 | 12 V to pin 6, band at pin 6 |
| Cb | 1 µF | pin 6 (+) to pin 5 |
| Rg1, Rg2 | 100 Ω, 10 Ω | pin 7 to the gate of Q1, pin 1 to the gate of Q2 |
| Rp1, Rp2 | 100 kΩ, 10 kΩ | gate to source: keep the MOSFETs off without a signal |
| R5, R6 | 10 kΩ | pins 10 and 12 to ground |
| C2 | 1000 µF, for more than 24 V | motor supply |
| C3, C4 | 10 µF, 100 nF | 12 V to ground |
| C5 | 100 nF | 5 V to ground |
| R7, LEDs | 10 kΩ, green and blue | between A and X, in opposite directions |
| Load | 150 Ω, 100 W | between A and X, for the two LED tests |
| Motor | 24 V brushless motor, TS-D42BLS-01 | between A and X, for the last test |

Also needed: the TL494 board from [Episode 10-a](../ep010-a-tl494-pwm), a 12 V supply, and an adjustable supply with a current limit for the motor.

## Measured in the video

| | HIGH and LOW, with the resistor | Motor |
| --- | --- | --- |
| Motor supply | 24 V | 3 V, 1 A limit |
| PWM frequency | 22.3 kHz | 22.3 kHz |
| PWM level | a little over 4 V | a little over 4 V |
| Point A, up | about 24 V | about 3.8 V |

With the motor, A goes higher than the supply. When Q2 turns off, the motor current continues through the diode inside Q1, and that adds about 0.8 V.

## Simulation

![Simulated PWM, point A and gate voltages](media/ep010-b-one-phase-sim.png)

1. Download all the files in `ltspice/` into **one folder**. LTspice looks for the models and the symbols next to the schematic.
2. Open `ep010-b-one-phase.asc` and run it.
3. Plot `V(pwm)`, `V(A)`, `V(g1)-V(A)` and `V(g2)`.
4. Change the values on the `.param` line and run it again:

| Parameter | Values |
| --- | --- |
| `state` | 1 = HIGH, -1 = LOW, 0 = OFF |
| `knob` | 0 (off) to 1 (maximum) |
| `Vm` | motor supply: 24 with the resistor, 3 with the motor |
| `motor` | 0 = the 150 Ω resistor, 1 = the motor |

Keep `uic` on the `.tran` line. Without it, LTspice can get stuck looking for a starting point.

The results were calculated in ngspice from this schematic. The TL494 and IR2110 models are simplified ones, made from the datasheet values. The motor is one pair of wires, 1.6 Ω and 1 mH: the 1 mH is an estimate, so its currents are only approximate.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep010-b-one-phase.asc`](ltspice/ep010-b-one-phase.asc) | The circuit, with the TL494 board |
| [`ltspice/ep010-b-one-phase.lib`](ltspice/ep010-b-one-phase.lib) | Simplified TL494, IR2110 and LED models |
| [`ltspice/TL494.asy`](ltspice/TL494.asy), [`ltspice/IR2110_wide.asy`](ltspice/IR2110_wide.asy) | LTspice symbols |
| [`media/`](media) | Schematic, breadboard drawings, simulation plot and a photo |
| [`script/ep010-b-one-phase.md`](script/ep010-b-one-phase.md) | The video's narration, word for word |
| [`script/ep010-b-one-phase.srt`](script/ep010-b-one-phase.srt) | Captions |

## Datasheets

The datasheets are not included here; download them from the manufacturers.

- IR2110, Infineon: <https://infineon.com/api/redirect/ispn/IR2110>
- IRFZ44N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf>
- TL494, onsemi: <https://www.onsemi.com/pdf/datasheet/tl494-d.pdf>
