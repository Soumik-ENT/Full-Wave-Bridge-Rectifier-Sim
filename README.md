# Full-Wave-Bridge-Rectifier-Sim
# Full-Wave Bridge Rectifier & Smoothing Simulation

## Overview
Simulation of a four-diode bridge rectifier with a smoothing capacitor (`100 µF`), series resistor (`470 Ω`), and LED load, capturing output behavior and ripple on the oscilloscope view.

## Observed Readings & Waveform Notes
- **LED State:** `I = 2.56 mA` (max `30 mA`), `Vd = 1.95 V`, `P = 5 mW`, `λ = 500 nm`
- **Waveform:** Shows AC ripple (~`1.89 V` to `1.96 V` across a `32 ms` window) after rectification and filtering.

## Screenshot
![Full-Wave Bridge Rectifier Simulation](Screenshot_20261213-153218.jpg)

## Next Improvements
- Test how changing the `100 µF` capacitor value changes ripple voltage.
- Compare simulated results against lab measurements or KiCad/LTspice schematics when in the RPI lab.
