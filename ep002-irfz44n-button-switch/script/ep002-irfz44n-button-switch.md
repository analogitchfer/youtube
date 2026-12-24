# Episode 2 narration: switching 24 V with a MOSFET and a button

The voice-over of the video, word for word.

## 1. Cold open

The very basics of driving a MOSFET, with as few parts as possible: a button on five volts, switching a load on twenty-four volts.

Press, it turns on. Release, it turns off. Along the way, a few things to keep in mind whenever you use a MOSFET.

## 2. Title

Switching twenty-four volts with a button: a building block for bigger MOSFET projects.

## 3. The part and the plan

The goal of this series is to use MOSFETs to switch bigger loads: driving a motor, charging a battery, and more. We'll build up one block at a time, and the first block is a single switch.

The switch is an IRFZ44N, an N-channel power MOSFET. It has three legs: gate, drain and source.

The gate controls it. Put enough voltage between gate and source, and current can flow from drain to source.

Three numbers from the datasheet matter today. The first is the drain-to-source breakdown voltage, V(BR)DSS: fifty-five volts, plenty for the twenty-four volts we'll be switching.

The second is the gate threshold voltage, VGS(th): between two and four volts, depending on the part. Look at how it's measured: with only a quarter of a milliamp flowing. At the threshold, the MOSFET is barely on.

The third is the on-resistance, RDS(on): seventeen and a half milliohms at most, but only with ten volts on the gate and twenty-five amps flowing.

The output curves in figure one show why the gate voltage matters. With ten volts on the gate, the MOSFET carries about a hundred amps. With four and a half volts, it levels off at around eight.

Five volts sits near that bottom curve, and with a threshold that can be as high as four volts, some parts will barely turn on. That's fine for an LED's few milliamps, but not for amps of motor current.

One more limit, from the absolute maximum ratings: the gate-to-source voltage, VGS, must stay within plus or minus twenty volts.

The plan has two sides. A five volt control side with the button, and a twenty-four volt load side with the LED and the MOSFET. The only thing they share is ground.

## 4. How it works

The MOSFET sits between the LED and ground. That's called a low-side switch, and it keeps things simple: the source is at zero volts, so the gate voltage is measured from ground.

Low-side switching shows up everywhere in power electronics, so it's worth getting familiar with it.

Its big advantage is the gate drive. The source is tied to ground, so a few volts above ground turn the MOSFET on, whether the load runs on twelve volts or forty-eight.

It also lets us use an N-channel MOSFET, which for the same size and price has a lower on-resistance than a P-channel one.

The catch: the switch disconnects the load from ground, not from the supply, so the load always has twenty-four volts on one side. Switching the supply side is called high-side switching, and it's harder. We'll get there later in the series.

The gate itself behaves like a small capacitor, about one and a half nanofarads; the datasheet calls it the input capacitance, Ciss. Once it's charged, no current flows into it. That will matter when we remove the discharge resistor.

Press the button, and five volts charges the gate through R1, a hundred ohms. R1 limits the current spike while the gate fills up, but it stays small so the gate charges quickly: a hundred ohms times one and a half nanofarads is about a hundred and fifty nanoseconds.

With the gate above its threshold, the MOSFET conducts. Current flows from twenty-four volts, through R3 and the LED, into the drain and out of the source to ground.

How much current? Twenty-four volts minus about two volts for the LED, divided by four point seven kilohms. That's about four point seven milliamps.

R3 dissipates about a tenth of a watt, so a quarter-watt resistor is fine.

Release the button, and the gate still holds its charge. R2, the discharge resistor, ten kilohms to ground, gives that charge a way out. The gate drops to zero, and the LED turns off.

Without R2, the charge has nowhere to go. The MOSFET keeps conducting, and the LED stays on.

## 5. Simulation in LTspice

Here's the same circuit in LTspice. The button is a small model that presses itself: from ten to thirty milliseconds, and again from sixty to eighty.

The gate follows the button: five volts while pressed, zero when released. And the LED current jumps to four point seven milliamps each time, just as calculated.

Now the same run with R2 left out. After the first press the gate stays at five volts, and the LED never turns off.

The files are on GitHub, so you can try it yourself.

## 6. Build

The bench supply gives five volts on one channel and twenty-four on the other. On the breadboard, the twenty-four volt rail runs along the top and the five volt rail along the bottom, and their grounds are joined. The red and blue LEDs are just power indicators; the green one is our load.

The button feeds the gate through R1, with R2 to ground. The LED and R3 go from twenty-four volts to the drain, and the source goes to ground.

Two habits before powering up: check the pinout, gate, drain, source, and set a low current limit on the twenty-four volt supply.

## 7. On the bench

Press, and the LED turns on. Release, and it turns off.

Now R2 comes out. Press once and release. The LED stays on: the gate is still charged, and nothing drains it.

Put R2 back, and the charge finally has a way out. The LED turns off.

On the scope, here's the moment the button is released, with R2 in place. The gate falls from five volts to zero in about a tenth of a millisecond: that's how long R2 takes to empty the gate.

Notice the small step around three volts. While the drain swings up toward twenty-four volts, the gate-to-drain capacitance has to discharge too, and the gate voltage pauses. It's called the Miller plateau, and it's the flat part of figure six in the datasheet.

In a real circuit a floating gate is a fault. The load can switch on by itself, from a stray charge or a touch. That's why the pull-down is always there.

## 8. Wrap-up and next block

So a five volt button can switch twenty-four volts, as long as the load is small and the gate has a pull-down.

For amps of motor current, the gate wants ten to twelve volts. And when the MOSFET moves to the high side, its gate has to go above the supply itself.

That's the job of a gate driver, which we'll look at in a future video. The files are on GitHub, the link is in the description.
