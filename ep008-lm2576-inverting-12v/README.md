# Episode 8: inverting converter, 24 V to −12 V (LM2576)

▶️ **Video:** link coming soon

The LM2576-ADJ from [Episode 7](../ep007-lm2576-buck-converter), with the same inductor and diode, now makes a negative voltage: +24 V in, −12 V out. The output is measured from ground, and ground is shared by the input and the output.

![Schematic](media/ep008-lm2576-inverting-12v.png)

## Before you build it

- **Input: 28 V maximum.** The chip sees the input plus the output. With 24 V in, that is 24 + 12 = 36 V, and its limit is 40 V.
- **The ground pin and the metal tab of the chip are at −12 V.** The tab must not touch ground, or a heatsink that is grounded or shared with another part.
- **On the breadboard, the bottom rails change:** + is ground, and − is −12 V.
- **COUT is turned around:** its + goes to ground, and its stripe goes to −12 V. Use 25 V or more.
- **Set the current limit of the supply to 5 A.** The circuit takes a high current for a few milliseconds when it starts. With a low limit, it can get stuck before it reaches −12 V. Check all the wires before power-on, because a 5 A limit protects less.
- **Keep the input at 12 V or more.** The lower the input, the more current it takes, and the harder it is to start.
- **Keep the load at 0.25 A or less on a breadboard.** The video uses 78 mA. The datasheet gives about 0.7 A from 12 V or more, on a proper board.
- The leads of the 15SQ045 are 1.2 to 1.3 mm thick, too thick for a breadboard. Solder a short 22 AWG solid wire to each one.

## How it works, in short

| | Current path | Output |
| --- | --- | --- |
| Switch on | 24 V, switch, inductor, ground | gets nothing, COUT feeds the load |
| Switch off | inductor, ground, COUT and load, diode, inductor | is pulled below ground |

- **Two parts swap places** compared with the buck converter: the inductor goes to ground, and the diode goes to the output.
- **The trick:** the LM2576 can only control a positive voltage above its own ground pin. So its ground pin goes to the output, and its feedback divider starts at the real ground. The chip keeps 12 V between the two, and its ground pin ends up at −12 V.
- **The input can be higher or lower than 12 V.** A buck converter needs an input above its output. This one does not.

## Setting the output voltage

Output = −1.23 V × (1 + R2 / R1)

R2 = 10 kΩ + 3 kΩ = 13 kΩ, and R1 = 3 kΩ and 3 kΩ in parallel = 1.5 kΩ. That gives −11.9 V.

## Parts

| Part | Value | Connection |
| --- | --- | --- |
| U1 | LM2576-ADJ, TO-220-5 | see the pin table |
| CIN | 100 µF, 50 V | pin 1 to ground, close to the chip |
| L1 | 100 µH, 3 A or more | pin 2 to ground |
| D1 | 15SQ045 Schottky, 15 A, 45 V | band to pin 2, other end to −12 V |
| COUT | 1000 µF, 25 V or more | + to ground, stripe to −12 V |
| R2a, R2b | 10 kΩ and 3 kΩ in series | pin 4 to ground |
| R1a, R1b | 3 kΩ and 3 kΩ in parallel | pin 4 to −12 V |
| R3, LED1 | 10 kΩ, red LED | input to ground: the input is on |
| R4, LED2 | 750 Ω, blue LED | ground to −12 V, + of the LED on the ground side: the output is on |

| Pin | Name | Goes to |
| --- | --- | --- |
| 1 | VIN | input |
| 2 | OUT | D1 and L1 (switch node) |
| 3 and the metal tab | GND | **−12 V**, not ground |
| 4 | FB | the point between R2 and R1 |
| 5 | ON/OFF | −12 V, with pin 3 |

## Breadboard

Built from the Episode 7 board. Pink = new or moved. Same color = connected. Column 30 is on the left, and row A is at the top.

![Breadboard](media/ep008-lm2576-inverting-12v-breadboard.png)

![The board in the video](media/ep008-lm2576-inverting-12v.jpg)

## Measured in the video

The load is 150 Ω. The input is read from the scope screen, to about 1 V. The current is from a multimeter in series with the load.

| Input | Output | Load current |
| --- | --- | --- |
| 24 V | −12.0 V | 78.4 mA |
| 18 V | −11.9 V | 78.3 mA |
| 9 V | −11.9 V | 78.2 mA |

If the input drops too far, the output stops. In the video, it came back when the input reached 8 V.

## If the output is noisy

In the first try, the output had spikes of several volts. The cause was a loose inductor lead: when it loses contact, the current in the inductor has nowhere to go. Check that the leads of L1, D1 and COUT sit tight before you look for anything else.

## Simulation

![Simulated start, switch node and inductor current](media/ep008-lm2576-inverting-12v-sim.png)

1. Download all the files in `ltspice/` into **one folder**. LTspice looks for the model and the symbol next to the schematic.
2. Open `ep008-lm2576-inverting-12v.asc` and run it.
3. Plot `V(out)`, `V(sw)` and `I(L1)`.
4. Change the values on the `.param` line and run it again:

| Setting | Meaning |
| --- | --- |
| `Vin` | input voltage, 28 V at most |
| `L` | inductor, for example `68u`, `100u` or `220u` |
| `Iout` | load current in amps |

The results were calculated in ngspice from this schematic. The LM2576 model is a simplified one, made from the datasheet values. With 24 V in and 80 mA out, it gives −11.89 V with about 41 mV of ripple, and the inductor current reaches 5.9 A during the start. The ringing on the switch node is normal: at this small load, the inductor runs empty before the next pulse.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep008-lm2576-inverting-12v.asc`](ltspice/ep008-lm2576-inverting-12v.asc) | The circuit, with both LEDs |
| [`ltspice/ep008-lm2576-inverting-12v.lib`](ltspice/ep008-lm2576-inverting-12v.lib) | Simplified LM2576-ADJ, 15SQ045 and LED models |
| [`ltspice/LM2576.asy`](ltspice/LM2576.asy) | LTspice symbol |
| [`media/`](media) | Schematic, breadboard drawing, simulation plot and a photo |
| [`script/ep008-lm2576-inverting-12v.md`](script/ep008-lm2576-inverting-12v.md) | The video's narration, word for word |
| [`script/ep008-lm2576-inverting-12v.srt`](script/ep008-lm2576-inverting-12v.srt) | Captions |

## Datasheets

The datasheets are not included here; download them from the manufacturer.

- LM2576, Texas Instruments (the inverting circuit is in section 8.1.9): <https://www.ti.com/lit/ds/symlink/lm2576.pdf>
- 15SQ045, MCC: <https://www.mccsemi.com/pdf/Products/15SQ045(R-6).pdf>
