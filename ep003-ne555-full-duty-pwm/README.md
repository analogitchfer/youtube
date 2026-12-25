# Episode 3: full PWM control with an NE555

▶️ **Video:** VIDEO_LINK

Two potentiometers and two diodes give one 555 separate control of its high time and its low time. This gets around both limits of the basic astable circuit in [Episode 1](../ep001-ne555-astable): the duty cycle can go below 50%, and the high and low times no longer share a resistor.

![Simulated output for different potentiometer settings](media/ep003-ne555-full-duty-pwm.png)

## The circuit

| Part | Value | Connection |
| --- | --- | --- |
| U1 | NE555 | pin 1 to ground, pins 4 and 8 to 5 V, pin 5 open, pins 2 and 6 joined |
| RA | 1 kΩ | 5 V to pin 7 |
| Pot 1 (Rp1) + D1 | 10 kΩ, 1N4148 | pin 7 to pins 2 + 6; D1 conducts toward the capacitor (charge path) |
| Pot 2 (Rp2) + D2 | 10 kΩ, 1N4148 | pin 7 to pins 2 + 6; D2 conducts toward pin 7 (discharge path) |
| C1 | 0.1 µF | pins 2 + 6 to ground |
| C2 | 0.1 µF | 5 V to ground, close to the chip |

Each potentiometer is used as a variable resistor: the middle leg and one outer leg.

## How it works, in short

- While the output is high, C1 charges through RA, pot 1 and D1. D2 blocks, so pot 2 has no effect.
- At 2/3 of VCC the output goes low and pin 7 connects to ground. C1 discharges through D2 and pot 2. D1 blocks, so pot 1 has no effect.
- **Pot 1 sets the high time. Pot 2 sets the low time.**
- The period is the sum of both, so turning only one pot also changes the frequency. To keep the frequency, turn one up and the other down by the same amount.
- RA has to stay: without it, pin 7 would short the supply to ground on every cycle.

## The numbers

```math
t_H \approx 0.88\,(R_A + R_{p1})\,C_1 \qquad t_L \approx 0.88\,R_{p2}\,C_1
```

The factor is 0.693 in the basic circuit. The diode drops raise it to about 0.88 with a 5 V supply. It depends on the supply voltage.

Simulated with 5 V, RA 1 kΩ, C1 0.1 µF:

| Pot 1 | Pot 2 | High time | Low time | Duty cycle | Frequency |
| --- | --- | --- | --- | --- | --- |
| near 0 | 10 kΩ | 0.09 ms | 0.93 ms | 9% | 978 Hz |
| 5 kΩ | 10 kΩ | 0.54 ms | 0.93 ms | 37% | 681 Hz |
| 10 kΩ | 10 kΩ | 0.98 ms | 0.93 ms | 51% | 525 Hz |
| 10 kΩ | 5 kΩ | 0.98 ms | 0.47 ms | 67% | 690 Hz |
| 10 kΩ | 1 kΩ | 0.97 ms | 0.10 ms | 91% | 932 Hz |

Measured on the breadboard. Frequency and duty cycle are read from the scope; the high and low times are calculated from them:

| Setting | High time | Low time | Duty cycle | Frequency |
| --- | --- | --- | --- | --- |
| Pot 1 at minimum, pot 2 at maximum | 0.10 ms | 0.88 ms | 10.0% | 1.02 kHz |
| Pot 1 at maximum, pot 2 at maximum | 0.98 ms | 0.91 ms | 51.8% | 531 Hz |
| Pot 1 low, pot 2 near maximum | 0.26 ms | 0.89 ms | 22.4% | 868 Hz |
| Pot 1 low, pot 2 turned down | 0.25 ms | 0.24 ms | 50.8% | 2.02 kHz |
| Pot 1 up, pot 2 down | 0.63 ms | 0.06 ms | 90.8% | 1.44 kHz |

With pot 2 at maximum, turning pot 1 from end to end gives 10% to 52% on the board, against 9% to 51% in the simulation.

![Scope at 10%, 52% and 91% duty cycle](media/ep003-ne555-full-duty-pwm-scope.png)

![The breadboard](media/ep003-ne555-full-duty-pwm.jpg)

On the breadboard each diode comes before its potentiometer, the other way around from the schematic; they are in series, so it makes no difference. A blue LED shows that the power is on. The yellow LED and its 1 kΩ resistor go from 5 V to the output, so it lights while the output is low. In the LTspice schematic the LED goes from the output to ground instead.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/NE555_PWM_FullDuty.asc`](ltspice/NE555_PWM_FullDuty.asc) | The LTspice schematic |
| [`ltspice/NE555_bhv.lib`](ltspice/NE555_bhv.lib) | A simplified behavioral NE555 model written for this channel |
| [`ltspice/NE555_bhv.asy`](ltspice/NE555_bhv.asy) | Its LTspice symbol |
| [`media/ep003-ne555-full-duty-pwm.png`](media/ep003-ne555-full-duty-pwm.png) | Simulated output for different potentiometer settings |
| [`media/ep003-ne555-full-duty-pwm-scope.png`](media/ep003-ne555-full-duty-pwm-scope.png) | Scope at 10%, 52% and 91% duty cycle |
| [`media/ep003-ne555-full-duty-pwm.jpg`](media/ep003-ne555-full-duty-pwm.jpg) | The breadboard build |
| [`script/ep003-ne555-full-duty-pwm.md`](script/ep003-ne555-full-duty-pwm.md) | The video's narration, word for word |
| [`script/ep003-ne555-full-duty-pwm.srt`](script/ep003-ne555-full-duty-pwm.srt) | Captions |

## Running the simulation

1. Download the three files in `ltspice/` into **one folder** (LTspice looks for the model and symbol next to the schematic).
2. Open `NE555_PWM_FullDuty.asc`. As supplied, Rp1 and Rp2 are tied together as the two halves of one 100 kΩ potentiometer (`Rpot`, position `pos`), with C1 at 10 nF.
3. To set the two potentiometers separately, right-click Rp1 and Rp2 and type a value in each, for example `5k` and `10k`. For the values in the table above, also set `CT=100n` in the `.param` line and change `8m` to `16m` in the `.tran` line.
4. Run it and plot `V(out)` and `V(cap)`. Read the high and low times with the cursors.

The `.tran` line uses `uic`: the 555's flip-flop has no DC operating point, so the simulation starts with everything at 0 V and the first pulse is longer.

## Source

Texas Instruments, NA555/NE555/SA555/SE555 xx555 Precision Timers datasheet, SLFS022K, revised March 2026: <https://www.ti.com/lit/ds/symlink/ne555.pdf>. The datasheet itself is not included here; download it from TI.
