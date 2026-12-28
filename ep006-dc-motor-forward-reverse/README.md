# Episode 6: DC motor, forward and reverse (H-bridge)

▶️ **Video:** VIDEO_LINK

One knob sets the speed of a 24 V, 200 W brushed motor, a switch runs or stops it, and a jumper cap chooses the direction. Four IRFZ44N MOSFETs form an H-bridge, driven by two IR2110. The PWM comes from the 555 of [Episode 4](../ep004-dc-motor-gate-driver). Each half of the bridge is tested with an LED before the motor is connected.

![Schematic](media/ep006-dc-motor-forward-reverse.png)

## Before you build it

- **Never turn on both MOSFETs of the same side** (Q1 + Q2, or Q3 + Q4). That connects 24 V straight to ground.
- **No diode across the motor.** The Episode 4 diode would short the supply in one of the two directions.
- **Go to RUN only with the knob at minimum.** Then turn it up slowly.
- **To change direction:** knob down, STOP, wait until the shaft stops, and only then move the cap. A motor that is still spinning makes its own voltage. If you reverse it too soon, that voltage adds to the 24 V, and the current could reach about 40 A (simulated).
- Use a power supply with a current limit. We suggest 3 A for the first test, with nothing on the shaft. **This breadboard build is for short tests without a load.** At higher power, the bridge needs thick wires off the breadboard, heatsinks and a fuse.
- The metal tab of each MOSFET is connected to its drain (pin 2). The tabs must not touch each other or any wire.

## How it works, in short

| | Q1 | Q2 | Q3 | Q4 | Current | LED |
| --- | --- | --- | --- | --- | --- | --- |
| Forward | PWM | off | off | on | A to B | yellow |
| Reverse | off | on | PWM | off | B to A | red |
| STOP | off | off | off | off | | |

- **Why four MOSFETs?** Each motor wire needs two: one to connect it to 24 V, and one to connect it to ground. The motor has two wires. A brushless motor has three, so it needs six.
- **The gate above the supply.** Q1 and Q3 are N-channel on the high side, so their gates have to go above 24 V. While A is low, the 1N4148 charges the 1 µF capacitor to about 11 V from the 12 V supply. When Q1 turns on, the capacitor goes up with A, and the gate reaches about 35 V. Q3 works the same way at B.
- **The diodes are inside the MOSFETs.** When Q1 turns off, the motor current continues through Q4 and the body diode of Q2. In reverse, it continues through Q2 and the body diode of Q4.
- **Why not the P-channel of [Episode 5](../ep005-irf9540n-high-side-switch)?** The IRF9540N has 117 mΩ and the IRFZ44N has 17.5 mΩ (datasheet maximums). At 8 A that is 7.5 W against 1.1 W, fully on. There are P-channels with much lower resistance, but four N-channels can grow into a driver for a brushless motor.

## RUN / STOP and direction

![RUN / STOP and direction schematic](media/ep006-dc-motor-forward-reverse-selector.png)

- **RUN / STOP** connects the 5 V to the middle pin of the header. With the switch open, the 10 kΩ resistors hold all four IR2110 inputs at 0 V, and all four MOSFETs are off.
- **The jumper cap** takes the 5 V to one side. That side turns on its low-side MOSFET, and lets the PWM through to its high-side MOSFET.
- On the selected side, the 2.2 kΩ resistor pulls the input up while the PWM is high, and the 1N4148 pulls it down while the PWM is low. On the other side there is no 5 V, so the input stays low.
- A cap can only be on one side, so both directions can't be selected at once.

## Parts

| Part | Qty | Connection |
| --- | --- | --- |
| IRFZ44N | 4 | pin 1 gate, pin 2 drain, pin 3 source. Q1 and Q3 on the high side, Q2 and Q4 on the low side |
| IR2110 | 2 | no. 1 drives Q1 and Q2, no. 2 drives Q3 and Q4 |
| 1N4148 | 4 | two for the bootstrap (12 V to pin 6), two in the direction selector |
| 1 µF, 50 V | 2 | bootstrap, + to pin 6, − to pin 5 |
| 100 Ω | 2 | pin 7 to the gate of Q1 or Q3 |
| 100 kΩ | 2 | gate to source of Q1 and Q3 |
| 10 Ω | 2 | pin 1 to the gate of Q2 or Q4 |
| 10 kΩ | 6 | gate to ground of Q2 and Q4; pins 10 and 12 of both IR2110 to ground |
| 2.2 kΩ | 4 | two in the direction selector; A and B to ground, for the LED tests |
| 100 nF | 4 | pin 3 and pin 9 of both IR2110 to ground, close to the chip |
| 10 µF, 50 V | 1 | 12 V to ground |
| 1000 µF, 50 V | 1 | 24 V to ground, near the bridge. The stripe goes to ground |
| LED, yellow and red | 2 | between A and B in opposite directions, with one 10 kΩ |
| 2-pin switch, 3-pin header, jumper cap | 1 each | RUN / STOP and direction |

IR2110, 14-pin DIP:

| Pin | Name | Goes to |
| --- | --- | --- |
| 1 | LO | 10 Ω, then the low-side gate |
| 2 | COM | ground |
| 3 | VCC | 12 V |
| 5 | VS | A (no. 1) or B (no. 2) |
| 6 | VB | bootstrap diode and capacitor |
| 7 | HO | 100 Ω, then the high-side gate |
| 9 | VDD | 5 V |
| 10 | HIN | high-side input |
| 11, 13 | SD, VSS | ground |
| 12 | LIN | low-side input |
| 4, 8, 14 | | open |

Three voltages: 5 V for the logic, 12 V for the gates and 24 V for the motor. **All grounds must be joined.** Take the 24 V of the motor straight from the supply, not through a small regulator board.

## Build it in steps

Same color = connected. In steps 2 to 4, pink marks what is new. Switch the power off before you move a wire.

### Step 1: Q1 + Q4 light the yellow LED

![Breadboard, step 1](media/ep006-dc-motor-forward-reverse-breadboard-step1.png)

### Step 2: Q3 + Q2 light the red LED

![Breadboard, step 2](media/ep006-dc-motor-forward-reverse-breadboard-step2.png)

The schematic for both LED steps is [here](media/ep006-dc-motor-forward-reverse-led-steps.png). Above about 80% on the knob, the LED can flicker or go out. That is normal in this test, because without the motor the bootstrap capacitor gets too little time to charge.

### Step 3: RUN / STOP and direction

![Breadboard, step 3](media/ep006-dc-motor-forward-reverse-breadboard-step3.png)

### Step 4: the motor

![Breadboard, step 4](media/ep006-dc-motor-forward-reverse-breadboard-step4.png)

![The build in the video](media/ep006-dc-motor-forward-reverse.jpg)

## Simulation

![Simulated voltages and motor current, forward and reverse](media/ep006-dc-motor-forward-reverse-sim.png)

The step near 11 V is the motor's own voltage: for a short moment in each cycle there is no current, and the motor is still spinning.

1. Download all the files in `ltspice/` into **one folder**. LTspice looks for the models and symbols next to the schematic.
2. Open `ep006-dc-motor-forward-reverse.asc` and run it.
3. Plot `V(A)`, `V(B)` and `V(speed)`. For the speed, 1 V means 1 radian per second, and reverse is negative.
4. Change the values on the `.param` line and run it again:

| Setting | Meaning |
| --- | --- |
| `duty` | the knob, from 0.05 to 0.95 |
| `run` | 1 = RUN, 0 = STOP |
| `fwd` | 1 = forward, 0 = reverse |
| `w0` | motor speed at the start, in radians per second. The plot above uses `duty=0.5` and `w0=165` (−165 in reverse) |

The simulation covers 20 ms. To see the motor speed up, change `20m` to `300m` on the `.tran` line.

The results were calculated in ngspice from these schematics. The IR2110 and motor models are simplified, and **the motor values are estimates**: 0.5 Ω, 0.5 mH and 0.063 V per rad/s. The currents of a real motor will be different. None of these values were measured on the breadboard.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep006-dc-motor-forward-reverse.asc`](ltspice/ep006-dc-motor-forward-reverse.asc) | The full board, with the motor |
| [`…-step1.asc`](ltspice/ep006-dc-motor-forward-reverse-step1.asc), [`…-step2.asc`](ltspice/ep006-dc-motor-forward-reverse-step2.asc), [`…-step3.asc`](ltspice/ep006-dc-motor-forward-reverse-step3.asc) | The board at steps 1, 2 and 3 |
| [`ltspice/ep006-dc-motor-forward-reverse.lib`](ltspice/ep006-dc-motor-forward-reverse.lib) | IR2110 and motor models. The IRFZ44N and 1N4148 models come with LTspice |
| [`ltspice/IR2110_wide.asy`](ltspice/IR2110_wide.asy), [`ltspice/DCMOTOR.asy`](ltspice/DCMOTOR.asy) | LTspice symbols |
| [`media/`](media) | Schematics, the four breadboard drawings, the simulation plot and a photo |
| [`script/ep006-dc-motor-forward-reverse.md`](script/ep006-dc-motor-forward-reverse.md) | The video's narration, word for word |
| [`script/ep006-dc-motor-forward-reverse.srt`](script/ep006-dc-motor-forward-reverse.srt) | Captions |

## Datasheets

The datasheets are not included here; download them from the manufacturer.

- IRFZ44N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf>
- IR2110, Infineon: <https://infineon.com/api/redirect/ispn/IR2110>
- IRF9540N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irf9540npbf-datasheet-en.pdf>
