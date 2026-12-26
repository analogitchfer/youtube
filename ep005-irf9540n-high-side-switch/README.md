# Episode 5: driving a MOSFET on the high side (IRF9540N)

▶️ **Video:** VIDEO_LINK

A push button switches an LED on a 24 V supply through an IRF9540N P-channel MOSFET. It is the high-side version of [Episode 2](../ep002-irfz44n-button-switch): the MOSFET sits between the supply and the load, and the load stays connected to ground. The episode covers what we gain, what it costs, and the two datasheet numbers that matter most here.

![Schematic](media/ep005-irf9540n-high-side-switch.png)

## The circuit

| Part | Value | Connection |
| --- | --- | --- |
| M1 | IRF9540N, P-channel | pin 1 gate, pin 2 drain (to the LED), pin 3 source (+24 V) |
| R2 | 10 kΩ | gate to +24 V (pull-up: keeps the MOSFET off) |
| R1 | 10 kΩ | gate to the button |
| S1 | push button | R1 to ground |
| D1 | LED | drain to R3 |
| R3 | 10 kΩ | LED to ground |

One 24 V supply. The metal tab of the MOSFET is connected to the drain.

**Keep R1 at 10 kΩ.** Without it, pressing the button would put the full 24 V between gate and source, and the limit is 20 V.

## The breadboard

![Breadboard drawing: same color, same connection](media/ep005-irf9540n-high-side-switch-breadboard.png)

Holes with the same color are connected. The red LED only shows that the 24 V supply is on.

![The breadboard build](media/ep005-irf9540n-high-side-switch.jpg)

## Low side or high side?

![Low side and high side, next to each other](media/ep005-irf9540n-high-side-switch-low-vs-high.png)

| | Low side (Episode 2) | High side (this episode) |
| --- | --- | --- |
| The MOSFET sits between | the load and ground | the supply and the load |
| MOSFET used | N-channel | P-channel |
| Load when switched off | still connected to 24 V | no voltage |
| A loose load wire touches ground, switch off | can turn the load on | nothing happens |
| On-resistance | lower | higher, for the same voltage rating and package |
| Works directly from a 5 V signal | yes, for small loads | no, it needs a small transistor in between |

An N-channel MOSFET can also work on the high side, but its gate then needs a voltage above the supply.

## How it works, in short

- The gate voltage is measured from the source, and here the source is at 24 V.
- **Button released:** R2 holds the gate at 24 V, the same as the source. The MOSFET is off.
- **Button pressed:** R1 and R2 split the 24 V, so the gate drops to 12 V. That is 12 V below the source: inside the limit, and enough to turn the MOSFET fully on.

## Datasheet numbers used

| Parameter | IRF9540N | IRF540N (N-channel, for comparison) |
| --- | --- | --- |
| V(BR)DSS, drain-to-source breakdown voltage | −100 V | 100 V |
| RDS(on), on-resistance, max | 117 mΩ (VGS = −10 V, ID = −11 A) | 44 mΩ (VGS = 10 V, ID = 16 A) |
| VGS, gate-to-source voltage (absolute max) | ±20 V | |
| Heat at 8 A (I² × R) | 7.5 W | 2.8 W |

## The numbers

```math
V_{gate} = 24\,\text{V} \times \frac{R_1}{R_1 + R_2} = 12\,\text{V} \qquad V_{GS} = 12\,\text{V} - 24\,\text{V} = -12\,\text{V}
```

```math
I_{LED} = \frac{24\,\text{V} - 2\,\text{V}}{10\,\text{k}\Omega} \approx 2.2\,\text{mA}
```

| Button | Gate | Gate to source | LED current |
| --- | --- | --- | --- |
| Released | 24 V | 0 V | 0 |
| Pressed | 12 V | −12 V | 2.2 mA |

These values are calculated and simulated. They were not measured on the breadboard.

![Simulated gate voltage and LED current](media/ep005-irf9540n-high-side-switch-sim.png)

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep005-irf9540n-high-side-switch.asc`](ltspice/ep005-irf9540n-high-side-switch.asc) | The LTspice schematic |
| [`ltspice/ep005-irf9540n-high-side-switch.lib`](ltspice/ep005-irf9540n-high-side-switch.lib) | PushButton model, and a simplified IRF9540N model |
| [`ltspice/ep005-irf9540n-high-side-switch.asy`](ltspice/ep005-irf9540n-high-side-switch.asy) | The button's LTspice symbol |
| [`media/ep005-irf9540n-high-side-switch.png`](media/ep005-irf9540n-high-side-switch.png) | The schematic, with pin numbers |
| [`media/ep005-irf9540n-high-side-switch-breadboard.png`](media/ep005-irf9540n-high-side-switch-breadboard.png) | The breadboard drawing |
| [`media/ep005-irf9540n-high-side-switch-low-vs-high.png`](media/ep005-irf9540n-high-side-switch-low-vs-high.png) | Low side and high side, next to each other |
| [`media/ep005-irf9540n-high-side-switch-sim.png`](media/ep005-irf9540n-high-side-switch-sim.png) | Simulated gate voltage and LED current |
| [`media/ep005-irf9540n-high-side-switch.jpg`](media/ep005-irf9540n-high-side-switch.jpg) | The breadboard build |
| [`script/ep005-irf9540n-high-side-switch.md`](script/ep005-irf9540n-high-side-switch.md) | The video's narration, word for word |
| [`script/ep005-irf9540n-high-side-switch.srt`](script/ep005-irf9540n-high-side-switch.srt) | Captions |

## Running the simulation

1. Download the three files in `ltspice/` into **one folder** (LTspice looks for the model and symbol next to the schematic).
2. Open `ep005-irf9540n-high-side-switch.asc` and run it.
3. Plot `V(gate)` and `I(D1)`. **View → SPICE Error Log** (Ctrl+L) shows the gate voltage and the LED current.
4. To see the circuit without R2, first set `Vsup=12` in the `.param` line, then remove the `;` in front of the `.step param Rpu list 10k 10G` line and make it a SPICE directive. Without R2 the LED stays on after the button is released. **Use 12 V for this test, on the breadboard too:** at 24 V, without R2, the gate would go over its 20 V limit. LTspice doesn't warn about that.

The results above were calculated in ngspice from this schematic. The IRF9540N model is a simplified one, fitted to the main datasheet values. It is good for these voltages and currents, not for exact switching times.

## Datasheets

The datasheets are not included here; download them from the manufacturer.

- IRF9540N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irf9540npbf-datasheet-en.pdf>
- IRF540N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irf540n-datasheet-en.pdf>
- IRFZ44N, Infineon: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf>
