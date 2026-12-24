# Episode 2: switching 24 V with a button (IRFZ44N low-side switch)

▶️ **Video:** VIDEO_LINK

A 5 V push button switches an LED on a 24 V supply through an IRFZ44N N-channel MOSFET. The episode covers the datasheet numbers that matter, low-side switching, why the gate needs a pull-down resistor, and what the gate voltage does when the button is released. It is building block 1 of a series that ends with a BLDC motor driver.

![Simulated gate voltage and LED current, with and without R2](media/ep002-irfz44n-button-switch.png)

## The circuit

| Part | Value | Connection |
| --- | --- | --- |
| S1 | push button | 5 V to R1 |
| R1 | 100 Ω | S1 to gate (limits the current spike into the gate) |
| R2 | 10 kΩ | gate to ground (discharge resistor, pull-down) |
| M1 | IRFZ44N | gate, drain to LED, source to ground |
| D1 | LED | R3 to drain |
| R3 | 4.7 kΩ | 24 V to LED |

Two supplies, 5 V (control side) and 24 V (load side), sharing only ground. On the breadboard, a red LED and a blue LED are power indicators for the 24 V and 5 V rails; the green LED is the load.

## How it works, in short

- The MOSFET is a **low-side switch**: it sits between the load and ground, so its source is at 0 V and the gate voltage is measured from ground.
- The gate behaves like a small capacitor (Ciss ≈ 1.5 nF). Pressing the button charges it through R1; above the threshold the MOSFET conducts and the LED lights.
- Releasing the button leaves the gate charged. R2 drains it to 0 V and the LED turns off. **Without R2 the gate keeps its charge and the LED stays on.**
- On release the gate falls with a short step near 3 V: the Miller plateau (Fig. 6 in the datasheet).

## Datasheet numbers used

From the [Infineon IRFZ44NPbF datasheet](https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf), Rev. 2.1 (2026-08-11):

| Parameter | Value | Condition |
| --- | --- | --- |
| V(BR)DSS, drain-to-source breakdown voltage | 55 V min | VGS = 0 V, ID = 250 µA |
| VGS(th), gate threshold voltage | 2.0 to 4.0 V | VDS = VGS, ID = 250 µA |
| RDS(on), on-resistance | 17.5 mΩ max | VGS = 10 V, ID = 25 A |
| VGS, gate-to-source voltage (absolute max) | ±20 V | |
| Ciss, input capacitance | 1470 pF typ | VGS = 0 V, VDS = 25 V |

Fig. 1 (typical output characteristics) shows why 5 V on the gate is fine for an LED but not for motor currents: about 100 A at VGS = 10 V, but only about 8 A at 4.5 V.

## The numbers

```math
I_{LED} = \frac{24\,\text{V} - 2\,\text{V}}{4.7\,\text{k}\Omega} \approx 4.7\,\text{mA} \qquad P_{R3} = I^2 R \approx 0.1\,\text{W}
```

```math
\tau_{charge} = R_1\,C_{iss} = 100\,\Omega \times 1.47\,\text{nF} \approx 150\,\text{ns}
```

| | Formulas / datasheet | LTspice | Breadboard (scope) |
| --- | --- | --- | --- |
| Gate voltage, button pressed | 5 V | ≈ 4.95 V | 5.04 V max |
| Gate voltage, released (R2 in) | 0 V | 0 V | 0 V |
| Gate voltage, released (R2 out) | stays charged | ≈ 5 V | LED stays on |
| LED current, on | ≈ 4.7 mA | 4.7 mA | |
| Gate discharge time (R2 = 10 kΩ) | | | ≈ 110 µs, step near 3 V |

![Scope: gate voltage when the button is released, 2 V/div, 100 µs/div](media/ep002-irfz44n-button-switch-scope.png)

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep002-irfz44n-button-switch.asc`](ltspice/ep002-irfz44n-button-switch.asc) | The LTspice schematic |
| [`ltspice/ep002-irfz44n-button-switch.lib`](ltspice/ep002-irfz44n-button-switch.lib) | PushButton model: a button that presses itself at set times |
| [`ltspice/ep002-irfz44n-button-switch.asy`](ltspice/ep002-irfz44n-button-switch.asy) | Its LTspice symbol |
| [`media/ep002-irfz44n-button-switch.png`](media/ep002-irfz44n-button-switch.png) | Simulated gate voltage and LED current |
| [`media/ep002-irfz44n-button-switch.jpg`](media/ep002-irfz44n-button-switch.jpg) | The breadboard build |
| [`media/ep002-irfz44n-button-switch-scope.png`](media/ep002-irfz44n-button-switch-scope.png) | Scope capture of the gate on release |
| [`script/ep002-irfz44n-button-switch.md`](script/ep002-irfz44n-button-switch.md) | The video's narration, word for word |
| [`script/ep002-irfz44n-button-switch.srt`](script/ep002-irfz44n-button-switch.srt) | Captions |

## Running the simulation

1. Download the three files in `ltspice/` into **one folder** (LTspice looks for the model and symbol next to the schematic).
2. Open `ep002-irfz44n-button-switch.asc` and run it. The IRFZ44N model comes from LTspice's own library.
3. Plot `V(gate)` and `I(R3)`. **View → SPICE Error Log** (Ctrl+L) shows `I_led_on` (≈ 4.7 mA) and `I_led_released` (≈ 0).
4. To change when the button is pressed, right-click S1 and edit SpiceLine (`on1=10m off1=30m on2=60m off2=80m`, in seconds).
5. To see the circuit without the pull-down, remove the `;` in front of the `.step param Rpd list 10k 10G` line (10 GΩ stands for "R2 left out").

Note: `.ic V(gate)=0` starts the gate at 0 V. Without it, a gate with no pull-down starts at whatever voltage the simulator finds, which is exactly the problem a real floating gate has.

## Source

Infineon Technologies, IRFZ44NPbF datasheet, Rev. 2.1, 2026-08-11: <https://www.infineon.com/assets/row/public/documents/24/49/infineon-irfz44n-datasheet-en.pdf>. The datasheet itself is not included here; download it from Infineon.
