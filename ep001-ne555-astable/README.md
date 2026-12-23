# Episode 1: NE555 astable timer and PWM

▶️ **Video:** VIDEO_LINK

The NE555 astable circuit from TI's datasheet (SLFS022K, Section 6.3.2, Figure 6-5), used to explain PWM: a steady stream of pulses whose high-time fraction, the duty cycle, sets the average voltage. The circuit is worked out with the datasheet's equations, simulated in LTspice, built on a breadboard and measured on a scope.

![Simulated output and capacitor voltage](media/sim_waveforms.png)

## The circuit

Figure 6-5 of the [NE555 datasheet](https://www.ti.com/lit/ds/symlink/ne555.pdf), built with parts on hand instead of the datasheet's example values.

| Part | This build | Datasheet example |
| --- | --- | --- |
| RA (VCC to pin 7) | 4.7 kΩ | 5 kΩ |
| RB (pin 7 to pins 6 + 2) | 3 kΩ | 3 kΩ |
| C (pins 6 + 2 to ground) | 0.1 µF | 0.15 µF |
| RL (pull-up, pin 3 to VCC) | 1 kΩ | 1 kΩ |
| Supply bypass | 10 nF | 0.01 µF |
| Supply | 5 V | 5 V to 15 V |

Pin 4 (RESET) goes to VCC, pin 5 (CONT) is left open. Two extra LEDs on the breadboard: blue for power, yellow between 5 V and the output (it lights while the output is low).

## How it works, in short

- Pins 2 and 6 watch the capacitor. Inside the chip, three equal resistors set two levels: 1/3 and 2/3 of VCC.
- Below 1/3, the trigger comparator sets the flip-flop: output high, discharge off, C charges through RA + RB.
- At 2/3, the threshold comparator resets it: output low, pin 7 grounds the RA/RB junction, C discharges through RB only.
- Charging takes longer than discharging, so the output is always high more than 50% of the time.

## The numbers

```math
t_H \approx 0.693\,(R_A + R_B)\,C \qquad t_L \approx 0.693\,R_B\,C
```

```math
f \approx \frac{1.44}{(R_A + 2R_B)\,C} \qquad \text{duty} = \frac{t_H}{T} \approx \frac{R_A + R_B}{R_A + 2R_B}
```

| | Formulas | LTspice | Breadboard (scope) |
| --- | --- | --- | --- |
| High time tH | 0.534 ms | 0.533 ms | |
| Low time tL | 0.208 ms | | |
| Frequency | 1,346 Hz | 1,345 Hz | 1.46 kHz |
| Duty cycle (output high) | 72.0% | 71.7% | 71.6% |
| Output driver duty, tL/T (equation 5, the yellow LED) | 28.0% | | 28.4% (100% − 71.6%) |

The duty cycle matches within half a percent because it depends only on the ratio of the resistors. The frequency is about 8% high, which points to the capacitor's tolerance: this 0.1 µF ceramic behaves like about 0.092 µF.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/NE555_Astable_Fig6-5.asc`](ltspice/NE555_Astable_Fig6-5.asc) | The LTspice schematic, with the values above |
| [`ltspice/NE555_bhv.lib`](ltspice/NE555_bhv.lib) | A simplified behavioral NE555 model written for this channel |
| [`ltspice/NE555_bhv.asy`](ltspice/NE555_bhv.asy) | Its LTspice symbol |
| [`media/sim_waveforms.png`](media/sim_waveforms.png) | Simulated output and capacitor waveforms |
| [`media/breadboard.jpg`](media/breadboard.jpg) | The breadboard build |
| [`script/narration.md`](script/narration.md) | The video's narration, word for word |
| [`script/NE555_ep1.srt`](script/NE555_ep1.srt) | Captions |

## Running the simulation

1. Download the three files in `ltspice/` into **one folder** (LTspice looks for the model and symbol next to the schematic).
2. Open `NE555_Astable_Fig6-5.asc` and run it.
3. Open **View → SPICE Error Log** (Ctrl+L) to see the measured frequency and duty cycle (`freq`, `duty`) next to the values from the formulas (`f_calc`, `duty_calc`).
4. To try other values, change the `.param RA=... RB=... CT=...` line. To see how RB changes the duty cycle, remove the `;` in front of the `.step param RB list 1k 3k 10k 30k` line.

Notes:

- The `.tran` line uses `uic`: the 555's flip-flop has no DC operating point, so the simulation starts with everything at 0 V. That's also why the first high pulse is longer (about 0.85 ms).
- `NE555_bhv` is a simplified model: it has the 1/3 and 2/3 thresholds, the discharge transistor, RESET and CONT, but no propagation delay or detailed supply current. LTspice also ships its own NE555 model if you want to compare.

## Limits of this circuit

The output can't be high less than 50% of the time, and changing RA or RB to change the duty cycle also changes the frequency.

## Source

Texas Instruments, NA555/NE555/SA555/SE555 xx555 Precision Timers datasheet, SLFS022K, revised March 2026: <https://www.ti.com/lit/ds/symlink/ne555.pdf>. The datasheet itself is not included here; download it from TI.
