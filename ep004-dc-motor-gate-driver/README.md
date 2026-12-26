# Episode 4: driving a 24 V DC motor

▶️ **Video:** VIDEO_LINK

One knob sets the speed of a 24 V, 200 W brushed motor, in one direction. The 555 PWM from [Episode 3](../ep003-ne555-full-duty-pwm) drives an IR2110 gate driver, which drives the IRFZ44N from [Episode 2](../ep002-irfz44n-button-switch), which switches the motor. Each block is tested with an LED before the next one is added.

![Schematic](media/ep004-dc-motor-gate-driver.png)

## Safety first

- **Never run the motor without the flyback diode (D3).**
- Switch on with the knob at minimum, then turn it up slowly. Full power on a motor that isn't turning can draw several times its rated current.
- Minimum is not off: the motor still gets about 8%. To stop it, switch off the 24 V first.
- The breadboard is only for the control side. In the video the power side was on the breadboard too, for a short test with nothing on the shaft. With a load, use thick, short wires off the breadboard, a heatsink on the MOSFET and a 10 A fuse in the 24 V line.
- The metal tab of the IRFZ44N is connected to the drain. Don't let it touch ground.

## The circuit

| Part | Value | Connection |
| --- | --- | --- |
| U1 | NE555 | pin 1 to ground, pins 4 and 8 to 5 V, pin 5 open, pins 2 and 6 joined |
| RA | 1 kΩ | 5 V to pin 7 |
| Pot (Rp1 + Rp2) | 10 kΩ | middle leg to pin 7, one end to D1, the other end to D2 |
| D1, D2 | 1N4148 | D1 conducts toward pins 2 + 6 (charge); D2 conducts toward the pot (discharge) |
| C1 | 0.1 µF | pins 2 + 6 to ground |
| C2 | 100 nF | 5 V to ground, close to the 555 |
| U2 | IR2110 | see the pin table below |
| C4, C5 | 100 nF, 10 µF | IR2110 pin 3 to pin 2, as close to the chip as possible |
| C6 | 100 nF | IR2110 pin 9 to ground, close to the chip |
| Rg | 10 Ω | IR2110 pin 1 to the gate |
| Rpd | 10 kΩ | gate to ground; keeps the MOSFET off when nothing drives it |
| M1 | IRFZ44N | pin 1 gate, pin 2 drain (motor minus), pin 3 source (ground) |
| D3 | 15SQ045 Schottky, 15 A, 45 V | across the motor, stripe to +24 V |
| C3 | 1,000 µF, 50 V | +24 V to the MOSFET source |

IR2110, 14-pin DIP. Only the low side is used:

| Pin | Name | Goes to |
| --- | --- | --- |
| 1 | LO | 10 Ω, then the gate |
| 2 | COM | ground |
| 3 | VCC | 12 V |
| 5, 6 | VS, VB | ground, 12 V (high side not used; left open on the board in the video) |
| 9 | VDD | 5 V |
| 10, 11, 13 | HIN, SD, VSS | ground |
| 12 | LIN | NE555 pin 3 |
| 4, 7, 8, 14 | | open |

There are three supplies: 5 V for the logic, 12 V for the gate and 24 V for the motor. **All their grounds must be joined.** Switch on 5 V, then 12 V, then 24 V. Switch off the 24 V first.

## How it works, in short

- One potentiometer replaces the two of Episode 3. What one side gains, the other side loses, so the on time changes and the frequency stays close to 1 kHz.
- The gate of a MOSFET behaves like a small capacitor. The IR2110 fills and empties it quickly, so the MOSFET spends very little time half on, which is when it gets hot.
- The IR2110 also changes the level: 5 V logic in, 12 V out. With 5 V on pin 9 its input needs about 3.1 V; the 555 gives 3.9 V, so they connect directly.
- When the MOSFET turns off, the motor current continues through D3.
- At each switch the driver takes a short burst of current. C4 and C5 supply it, because long supply wires can't.

## Build it in steps

1. **555 with one potentiometer.** An LED on pin 3 follows the knob.
2. **IR2110.** Pin 1, then 10 kΩ, then an LED to ground. It dims and brightens with the knob.
3. **IRFZ44N with an LED at 24 V.** The [LED step schematic](media/ep004-dc-motor-gate-driver-led-step.png) shows this one.
4. **Motor.** Remove the 24 V LED and its resistor, then add the motor, D3 and C3.

## The numbers

Measured on the breadboard:

| What | Value |
| --- | --- |
| PWM frequency | about 0.98 to 1.02 kHz across the knob |
| On time | about 8% to almost 100% |
| 555 output, high level | 3.9 V |
| IR2110 output, high level | about 12 V |
| MOSFET drain, LED load | almost 0 to about 24 V, inverted: 67% high at the 555 gives 33% at the drain |

![Scope at steps 1, 2 and 3](media/ep004-dc-motor-gate-driver-scope.png)

Simulated with C1 = 0.1 µF:

| Case | On time | Motor current, average | Motor current, range | Supply current, average |
| --- | --- | --- | --- | --- |
| Knob at minimum, shaft held | 11% | 4.5 A | 2.4 to 7.3 A | 0.5 A |
| Knob at half, running | 53% | 8.6 A | 2.6 to 14.5 A | 4.9 A |
| Knob at half, shaft held | 53% | 23.4 A | 17.6 to 29.1 A | 12.8 A |
| Knob at maximum, near full load | 98% | 8.3 A | 7.6 to 8.7 A | 8.1 A |

**The motor values are estimates** (0.5 Ω, 0.5 mH, 0.063 V per rad/s), because the label only gives 24 V and 200 W. Your currents will be different. The motor current was not measured.

![Simulated gate voltage, motor current and supply current](media/ep004-dc-motor-gate-driver-sim.png)

At 1 kHz you can hear the PWM in the motor. With C1 = 4.7 nF the simulated frequency is about 21 kHz, above what most people can hear.

![The breadboard with the motor](media/ep004-dc-motor-gate-driver.jpg)

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep004-dc-motor-gate-driver.asc`](ltspice/ep004-dc-motor-gate-driver.asc) | The LTspice schematic |
| [`ltspice/ep004-dc-motor-gate-driver.lib`](ltspice/ep004-dc-motor-gate-driver.lib) | Simplified models of the IR2110 low side and of a brushed DC motor |
| [`ltspice/IR2110_LS.asy`](ltspice/IR2110_LS.asy), [`ltspice/DCMOTOR.asy`](ltspice/DCMOTOR.asy) | Their LTspice symbols |
| [`ltspice/NE555_bhv.lib`](ltspice/NE555_bhv.lib), [`ltspice/NE555_bhv.asy`](ltspice/NE555_bhv.asy) | The NE555 model and symbol from Episode 3 |
| [`media/ep004-dc-motor-gate-driver.png`](media/ep004-dc-motor-gate-driver.png) | The full schematic |
| [`media/ep004-dc-motor-gate-driver-led-step.png`](media/ep004-dc-motor-gate-driver-led-step.png) | The schematic of step 3, with an LED instead of the motor |
| [`media/ep004-dc-motor-gate-driver-sim.png`](media/ep004-dc-motor-gate-driver-sim.png) | Simulated gate voltage, motor current and supply current |
| [`media/ep004-dc-motor-gate-driver-scope.png`](media/ep004-dc-motor-gate-driver-scope.png) | Scope at steps 1, 2 and 3 |
| [`media/ep004-dc-motor-gate-driver.jpg`](media/ep004-dc-motor-gate-driver.jpg) | The breadboard with the motor |
| [`script/ep004-dc-motor-gate-driver.md`](script/ep004-dc-motor-gate-driver.md) | The video's narration, word for word |
| [`script/ep004-dc-motor-gate-driver.srt`](script/ep004-dc-motor-gate-driver.srt) | Captions |

## Running the simulation

1. Download all the files in `ltspice/` into **one folder** (LTspice looks for the models and symbols next to the schematic).
2. Open `ep004-dc-motor-gate-driver.asc` and run it. It simulates 20 ms with the knob at half.
3. Plot `V(out)`, `V(gate)` and `V(drain)`. For the motor current, click the motor's top pin.
4. To move the knob, change `pos` in the `.param` line, between 0.02 and 0.98.
5. To hold the shaft, set `w0=0` and `Tload=5`. For near full load, set `pos=0.98` and `w0=300`.
6. If you know your motor's resistance, inductance and voltage constant, type them in `Rm`, `Lm` and `Ke`.

The results above were calculated in ngspice from this schematic, with simplified models for the MOSFET and the diodes. LTspice uses its own IRFZ44N and 1N4148 models, so its numbers may differ a little.

## Datasheets

The datasheets are not included here; download them from the manufacturers.

- NE555, Texas Instruments: <https://www.ti.com/lit/ds/symlink/ne555.pdf>
- IR2110, Infineon (product page): <https://infineon.com/api/redirect/ispn/IR2110>
- IRFZ44N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf>
- 15SQ045, MCC: <https://www.mccsemi.com/pdf/Products/15SQ045(R-6).pdf>
