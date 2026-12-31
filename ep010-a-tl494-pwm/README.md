# Episode 10-a: how the TL494 works

▶️ **Video:** link coming soon

One chip, one knob, and a PWM signal from 0 to 95% at about 20 kHz. This is the first part of a brushless motor driver built step by step. The episode explains all 16 pins of the TL494: the ones we use, and the ones we don't.

![Schematic](media/ep010-a-tl494-pwm.png)

## Before you build it

- **12 V goes only to the top + rail.** The bottom + rail is a 5 V **output** of the chip. Never connect a supply to it.
- **Pin 14 gives 10 mA at most.** Use it for the knob, the LED and small logic signals, not for a motor or a relay.
- **Set the current limit of the supply to 0.1 A.** The circuit takes about 10 mA.
- **Check pin 14 first.** It must read between 4.75 V and 5.25 V.

## How it works, in short

1. **Sawtooth:** RT sets a constant current, and this current charges CT. The voltage on pin 5 goes from 0 to about 3 V, again and again.
2. **Knob:** the voltage on pin 4 is compared with the sawtooth.
3. **PWM:** the output is on while the sawtooth is **above** the knob voltage. So a lower voltage on pin 4 means longer pulses.

Frequency = 1.1 / (RT × CT) = 1.1 / (5.6 kΩ × 10 nF) = 19.6 kHz

The chip always keeps the output off for about 4% of the time. That is why the PWM never reaches 100%.

## The 16 pins

| Pin | Name | What it does | In this circuit |
| --- | --- | --- | --- |
| 1 | 1 IN+ | Error amplifier 1, plus input | ground (parked) |
| 2 | 1 IN− | Error amplifier 1, minus input | 5 V (parked) |
| 3 | Feedback | Where both amplifier outputs meet; a higher voltage makes shorter pulses | not connected |
| 4 | Dead time | Sets the minimum off time; a higher voltage makes shorter pulses | the knob |
| 5 | CT | Capacitor of the sawtooth | 10 nF |
| 6 | RT | Resistor of the sawtooth | 5.6 kΩ |
| 7 | GND | Ground | ground |
| 8 | C1 | Transistor 1, collector | 5 V |
| 9 | E1 | Transistor 1, emitter | **PWM output** |
| 10 | E2 | Transistor 2, emitter | not connected |
| 11 | C2 | Transistor 2, collector | not connected |
| 12 | VCC | Supply, 7 to 40 V | 12 V |
| 13 | Output control | Ground: both transistors together. 5 V: they take turns | ground |
| 14 | VREF | 5 V output, 10 mA maximum | the 5 V rail |
| 15 | 2 IN− | Error amplifier 2, minus input | 5 V (parked) |
| 16 | 2 IN+ | Error amplifier 2, plus input | ground (parked) |

## When to use the second transistor

| Pin 13 | Mode | Each output | Use it for |
| --- | --- | --- | --- |
| Ground | Both together | full frequency, up to 96% | more current, with the two transistors in parallel |
| 5 V (pin 14) | Push-pull: they take turns | half the frequency, up to 48% | power supplies with a transformer |

The two push-pull outputs are **not opposite signals**: there are moments when both are off. They can't replace the gate driver of a motor phase.

## Parts

| Part | Value | Connection |
| --- | --- | --- |
| U1 | TL494, 16-pin DIP | see the pin table |
| RT | 5.6 kΩ | pin 6 to ground |
| CT | 10 nF | pin 5 to ground |
| R1 | 3 kΩ | 5 V to the knob |
| Knob | 10 kΩ potentiometer | R1 to ground, middle pin to pin 4 |
| R2 | 3 kΩ | pin 9 to ground: keeps the PWM low when the chip is off |
| R3, LED1 | 1 kΩ, blue LED | pin 9 to ground: shows the PWM |
| R4, LED2 | 10 kΩ, red LED | 12 V to ground: the supply is on |
| C1 | 100 nF | 12 V to ground, close to the chip |

If the knob works backwards, swap the wires of its two outer pins.

## Breadboard

Same color = connected. Column 30 is on the left, and row A is at the top.

![Breadboard](media/ep010-a-tl494-pwm-breadboard.png)

![The board in the video](media/ep010-a-tl494-pwm.jpg)

## Measured in the video

| | Formula or datasheet | Measured |
| --- | --- | --- |
| Frequency | 19.6 kHz | 22.3 kHz |
| Lowest duty | 0% | 0% |
| Highest duty | about 96% | 95.3% |
| PWM high level, at the peak | | 4.4 V |
| Knob voltage (pin 4) | 0 to 3.8 V | 0.02 to 3.77 V |
| 5 V output (pin 14) | 4.75 to 5.25 V | 5.0 V |

The frequency is a little higher than the formula because real parts are never exact. A 10 nF ceramic capacitor can easily be 10% off.

## Simulation

![Simulated sawtooth, knob voltage and PWM](media/ep010-a-tl494-pwm-sim.png)

1. Download all the files in `ltspice/` into **one folder**. LTspice looks for the model and the symbol next to the schematic.
2. Open `ep010-a-tl494-pwm.asc` and run it.
3. Plot `V(saw)`, `V(knob_v)` and `V(pwm)`.
4. Change `knob` on the `.param` line, from 0 (off) to 1 (maximum), and run it again.

The simulation starts with everything at zero (`uic` on the `.tran` line). Keep it, because an oscillator has no steady starting point, and LTspice can get stuck looking for one.

The results were calculated in ngspice from this schematic. The TL494 model is a simplified one, made from the datasheet values. Its PWM high level is lower than on the real board (3.6 V instead of 4.4 V), because it uses a larger voltage drop in the output transistor.

## Files

| File | What it is |
| --- | --- |
| [`ltspice/ep010-a-tl494-pwm.asc`](ltspice/ep010-a-tl494-pwm.asc) | The circuit, with both LEDs |
| [`ltspice/ep010-a-tl494-pwm.lib`](ltspice/ep010-a-tl494-pwm.lib) | Simplified TL494 and LED models |
| [`ltspice/TL494.asy`](ltspice/TL494.asy) | LTspice symbol |
| [`media/`](media) | Schematic, breadboard drawing, simulation plot and a photo |
| [`script/ep010-a-tl494-pwm.md`](script/ep010-a-tl494-pwm.md) | The video's narration, word for word |
| [`script/ep010-a-tl494-pwm.srt`](script/ep010-a-tl494-pwm.srt) | Captions |

## Datasheet

The datasheet is not included here; download it from the manufacturer.

- TL494, onsemi: <https://www.onsemi.com/pdf/datasheet/tl494-d.pdf>
