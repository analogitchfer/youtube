# Episode 7: buck converter, 24 V to 5 V (LM2576)

▶️ **Video:** link coming soon

One LM2576-ADJ, an inductor, a diode and two capacitors turn anything from about 6 V to 25 V into a steady 5 V. The chip makes its own PWM and adjusts it to keep the output constant.

![Schematic](media/ep007-lm2576-buck-converter.png)

## Before you build it

- **Input: 40 V maximum** for the LM2576. Use a CIN rated for more than your input voltage.
- **Pin 5 (ON/OFF) must go to ground**, or the output stays off or unstable.
- **The band of D1 goes to the switch node** (pin 2). Without D1, or with D1 backwards, the chip can be destroyed.
- **Keep it at 0.5 A or less on a breadboard.** The chip can deliver 3 A, but only on a soldered board with short, thick connections and a heatsink.
- For the first test, use a supply with a current limit: 12 V and 1 A, with no load. Then go up to 24 V.
- The leads of the 15SQ045 are 1.2 to 1.3 mm thick, too thick for a breadboard. Solder a short 22 AWG solid wire to each one.

## How it works, in short

| | Current path | Inductor |
| --- | --- | --- |
| Switch on | 24 V, switch, inductor, load | stores energy |
| Switch off | ground, diode, inductor, load | gives energy back |

- **PWM sets the voltage.** With the switch on for about one fifth of the time, the average of 24 V is about 5 V.
- **The inductor and COUT** turn those pulses into a steady voltage.
- **Feedback.** R2 and R1 send part of the output to pin 4. The chip changes the PWM until pin 4 is at 1.23 V.
- **Why not a 7805?** From 24 V to 5 V at 1 A, a linear regulator turns 19 W into heat. This buck loses about 1 W (simulated).
- **It can only step down.** The input has to stay above the output.

## Setting the output voltage

Output = 1.23 V × (1 + R2 / R1)

| R2 | R1 | Output |
| --- | --- | --- |
| 10 kΩ | 3.33 kΩ (3 kΩ + 330 Ω in series) | 4.92 V |
| 10 kΩ | 3.3 kΩ | 4.96 V |
| 10 kΩ pot | 1 kΩ | 1.23 V to 13.5 V, adjustable |

For the pot version, which was not built in the video: use a COUT rated 25 V or more, and join the middle pin of the pot to its unused end pin. If the wiper loses contact, the output then stops at 13.5 V instead of rising towards the input voltage. Remove anything that needs 5 V, including a small load resistor.

## Parts

| Part | Value | Connection |
| --- | --- | --- |
| U1 | LM2576-ADJ, TO-220-5 | see the pin table |
| CIN | 100 µF, 50 V | pin 1 to ground, close to the chip |
| D1 | 15SQ045 Schottky, 15 A, 45 V | band to pin 2, other end to ground |
| L1 | 100 µH, 3 A or more | pin 2 to the output. 47 µH to 220 µH also works; a smaller value gives more ripple |
| COUT | 1000 µF, 16 V or more | output to ground |
| R2 | 10 kΩ | output to pin 4 |
| R1a, R1b | 3 kΩ and 330 Ω in series | pin 4 to ground |
| R3, LED1 | 10 kΩ, red LED | input to ground: the input is on |
| R4, LED2 | 750 Ω, blue LED | output to ground: the output is on |

| Pin | Name | Goes to |
| --- | --- | --- |
| 1 | VIN | input |
| 2 | OUT | D1 and L1 (switch node) |
| 3 and the metal tab | GND | ground |
| 4 | FB | the point between R2 and R1 |
| 5 | ON/OFF | ground |

## Breadboard

Same color = connected. Column 30 is on the left, and row A is at the top.

![Breadboard](media/ep007-lm2576-buck-converter-breadboard.png)

![The board in the video](media/ep007-lm2576-buck-converter.jpg)

## Measured in the video

The load is 100 Ω, about 50 mA. Voltages are the averages shown on the scope, and the current is from a multimeter in series with the load.

| Input | Output | Load current |
| --- | --- | --- |
| 24.8 V | 4.93 V | 49.8 mA |
| 20.8 V | 4.89 V | 49.5 mA |
| 13.0 V | 4.88 V | 49.6 mA |
| 9.8 V | 4.88 V | 49.6 mA |
| 5.9 V | 4.88 V | 49.5 mA |
| 5.5 V | 4.84 V | 49.5 mA |
| 4.7 V | 4.22 V | 42.9 mA |
| 3.7 V | 3.24 V | 31.7 mA |

With a multimeter on the output, it measured 4.98 V from 12 V to 24 V in. The scope reads about 2% lower.

## Simulation

![Simulated switch node, inductor current and output](media/ep007-lm2576-buck-converter-sim.png)

1. Download all the files in `ltspice/` into **one folder**. LTspice looks for the model and the symbol next to the schematic.
2. Open `ep007-lm2576-buck-converter.asc` and run it.
3. Plot `V(out)`, `V(sw)` and `I(L1)`.
4. Change the values on the `.param` line and run it again:

| Setting | Meaning |
| --- | --- |
| `Vin` | input voltage |
| `L` | inductor, for example `47u`, `100u` or `220u` |
| `Iout` | load current in amps |

The results were calculated in ngspice from this schematic. The LM2576 model is a simplified one, made from the datasheet values. With 24 V in, 0.5 A out and 100 µH, it gives 4.93 V with about 31 mV of ripple. The real ripple on a breadboard will be higher.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep007-lm2576-buck-converter.asc`](ltspice/ep007-lm2576-buck-converter.asc) | The circuit, with both LEDs |
| [`ltspice/ep007-lm2576-buck-converter.lib`](ltspice/ep007-lm2576-buck-converter.lib) | Simplified LM2576-ADJ, 15SQ045 and LED models |
| [`ltspice/LM2576.asy`](ltspice/LM2576.asy) | LTspice symbol |
| [`media/`](media) | Schematic, breadboard drawing, simulation plot and a photo |
| [`script/ep007-lm2576-buck-converter.md`](script/ep007-lm2576-buck-converter.md) | The video's narration, word for word |
| [`script/ep007-lm2576-buck-converter.srt`](script/ep007-lm2576-buck-converter.srt) | Captions |

## Datasheets

The datasheets are not included here; download them from the manufacturer.

- LM2576, Texas Instruments: <https://www.ti.com/lit/ds/symlink/lm2576.pdf>
- 15SQ045, MCC: <https://www.mccsemi.com/pdf/Products/15SQ045(R-6).pdf>
