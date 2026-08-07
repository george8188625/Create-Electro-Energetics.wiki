> [!CAUTION]
> Alternating Current is experimental and subject to change.

## How to enable AC

1. Open the game menu
2. Click the goggles icon -> Configure -> Access configs of other mods -> Find Create: Electro Energetics
3. Server Config -> Simulation -> Micro Ticks -> Set to the [desired micro-tick value](#choosing-your-micro-tick-value)
4. Client Config -> Show AC Content -> Set to `true`

## Choosing your micro-tick value
The more the better, but the performance impact is greater. Don't go below 8.

The recommended minimum value depends on your needs. If you run a grid at a specific frequency, take that and divide it by `5`. (e.g. for a 50Hz grid, `50 ÷ 5 = 10`). Don't go below this value.

At this value the sine wave will look more like a triangle wave, that's why if you can, go higher, so it resembles a sine wave.

## AC-related content

- Frequency meter
- Synchroscope
- Three-phase alternator brush

## Generation

Use the Three-Phase Alternator Brush to generate three-phase AC.

The frequency of the generator depends on the RPM. The value is `1Hz per 6.4RPM` (e.g. `256RPM -> 40Hz`)

> [!TIP]
> It's better to use multiples of 10 for frequency values

You can nudge the frequency slightly by using an analog input on the sides of your Three Phase Alternator Brush

> [!TIP]
> Wrench the creative battery for an ideal 20Hz source

## Synchronization

Generators are designed to phase-lock once connected. that means when you connect generators, they won't drift apart.

Only connect when the generator is perfectly in-phase to your other generator (Synchroscope will point up)!

Generators have a slight phase drift, that means when you disconnect two generators, after a long time, you will have to sync them again.

> [!TIP]
> Use the analog output of the synchroscope to automatically sync your generators

## Three-phase transformers.

First of all, you should be familiar with Delta / Wye configurations and how they behave.

Connect each phase to each transformer cores. Connect them together according to your configuration.
