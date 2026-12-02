# Class AB Audio Amplifier

A high-fidelity Class AB audio amplifier design balancing efficiency and linearity for audio applications.

**See the full design analysis in** [`Class AB audio amplifier.pdf`](docs/Class%20AB%20audio%20amplifier.pdf).

---

## Overview

This project details the design and analysis of a Class AB audio amplifier that provides an optimal balance between the efficiency of switching amplifiers and the linearity of linear amplifiers. The design achieves **~21.4% efficiency** while maintaining flat frequency response across the entire audio spectrum (20 Hz – 20 kHz).

Circuit schematic diagram:

<img src="/images/circuit diagram.png" alt="Class AB Amplifier Circuit Diagram" width="500">

## Key Advantages

- **Efficiency**: ~21.4% — significantly better than Class A (~25% max) while preserving good linearity
- **Linearity**: Reduced crossover distortion compared to Class B designs through smart biasing
- **Thermal Management**: Generates less heat than Class A, making it practical for real-world use
- **Audio Quality**: Flat frequency response from 20 Hz to 20 kHz ensures consistent sound reproduction

## Circuit Design

### Core Components

| Component | Purpose |
|-----------|---------|
| **LM741AH/883** Operational Amplifier | Provides necessary gain and drives the output stage |
| **2N3904** NPN Transistor | High-side output transistor in push-pull configuration |
| **2N3906** PNP Transistor | Low-side output transistor in push-pull configuration |
| **1N4148** Diodes | Set biasing voltage to minimize crossover distortion |
| **8Ω Speaker** | Load with 1.5W power rating |
| **±9V Power Supply** | Total 18V swing for full output capability |

### Operating Principle

The Class AB amplifier uses two transistors that conduct **more than half but less than the entire** input signal cycle. This push-pull configuration:

- Eliminates the extreme inefficiency of Class A (which conducts 100% of the cycle)
- Avoids the crossover distortion characteristic of Class B
- Provides a practical compromise for high-quality audio

<img src="/images/hardware implementation.png" alt="Hardware Implementation Photo" width="500">

## Performance Specifications

### Efficiency Calculation

The amplifier delivers **1.5W** to an **8Ω** load with **±9V** supplies:

- **Peak Output Voltage**: 4.9V
- **Peak Output Current**: ~0.61A
- **Average Supply Current**: ~0.39A
- **Input Power**: ~7.02W
- **Efficiency (η)**: **21.4%** (Output Power / Input Power)

### Frequency Response

- **Flat response**: 20 Hz – 20 kHz (full audio spectrum)
- **Consistent performance**: No roll-off or peaking within the audio range
- **Reliable sound reproduction**: Ensures accurate audio playback

<img src="/images/waveform.png" alt="Output Waveform" width="500">

## Getting Started

### Hardware Requirements

- ±9V power supply
- 8Ω speaker (1.5W rating recommended)
- Breadboard or PCB for prototyping
- Basic electronic components (resistors, capacitors as shown in schematic)

### Quick Setup

1. Connect the ±9V power supply to the amplifier circuit
2. Connect your audio source to the input
3. Connect the 8Ω speaker to the output
4. Apply signal and adjust bias using the 1N4148 diodes

### Circuit Operation

The operational amplifier (LM741) amplifies the input signal, which drives the push-pull output stage consisting of the 2N3904 and 2N3906 transistors. The 1N4148 diodes set the quiescent bias point, ensuring both transistors conduct slightly above zero — this minimizes the crossover distortion that plagues Class B designs while maintaining much better efficiency than Class A.

## Design Notes

- **Biasing is critical**: The 1N4148 diodes set the operating point. Too little bias → crossover distortion; too much bias → reduced efficiency and increased heat.
- **Thermal management**: Even at 21.4% efficiency, the transistors will dissipate significant power. Consider heat sinks for continuous operation.
- **Power supply**: Use regulated ±9V supplies with adequate current capacity (at least 1A recommended for full output).
- **Input signal**: Keep input amplitudes reasonable to avoid clipping and distortion.

## References

This design is based on the detailed analysis in [`docs/Class AB audio amplifier.pdf`](docs/Class%20AB%20audio%20amplifier.pdf), which includes:

- Complete circuit schematic analysis
- Frequency response measurements
- Efficiency calculations and validation
- Component selection rationale

## License

This project is open for educational and hobbyist use. Please respect original component manufacturers' datasheets and application notes.

---

*Built with a focus on balancing audio fidelity and power efficiency. Ideal for hobbyist projects, audio experiments, and learning about analog amplifier design.*
