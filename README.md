# Function Generator (10 kHz – 1 MHz) in Cadence Virtuoso

### Astable Multivibrator → Integrator → Active Low-Pass Filter

*A three-stage op-amp function generator designed from first principles and simulated in Cadence Virtuoso (EECG221, Basic Electronic Circuits), producing square, triangle, and low-distortion sine waves across a 100× frequency range by scaling one capacitor value.*

![Cadence](https://img.shields.io/badge/Cadence-Virtuoso%20%2F%20ADE%20XL-darkgreen) ![THD](https://img.shields.io/badge/Sine%20THD-3.99%25%20%40%201%20MHz-blue) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Design** · **Results** · **Sensitivity Studies** · **Repository Structure** · **Report**

---

## Design

![Function generator schematic](schematics/function_generator_schematic.png)

| Stage | Circuit | Output | Key relation |
| --- | --- | --- | --- |
| 1 | Astable multivibrator (Schmitt trigger + RC) | ±5 V square | `R3·C3 = 0.45512 / f` |
| 2 | Lossless inverting integrator | ±5 V triangle | `R4·C4 = 1 / (4f)` |
| 3 | First-order active low-pass filter | ≈8.2 Vpp sine | `fc = f/3`, `KDC = 3.18` |

The op-amp is a behavioral model (`Av = 10,000`, `Rop = 1 kΩ`, `Cop = 15.92 pF` → 10 MHz bandwidth, ±5 V clamping):

![Op-amp model](schematics/opamp_model.png)

| Stage 1 | Stage 2 | Stage 3 |
| --- | --- | --- |
| ![Astable](schematics/stage1_astable_multivibrator.png) | ![Integrator](schematics/stage2_integrator.png) | ![LPF](schematics/stage3_lowpass_filter.png) |

**Common capacitor scaling** is the key idea: switching `C3 = C4 = C6` together from 10 nF (10 kHz) to 100 pF (1 MHz), with every resistor fixed, keeps the triangle at full 10 Vpp swing and the filter ratio at `f/fc = 3` at both ends of the range.

| Element | 10 kHz | 1 MHz |
| --- | --- | --- |
| R1, R2 | 10 kΩ | 10 kΩ |
| R3, C3 | 4.551 kΩ, 10 nF | 4.551 kΩ, 100 pF |
| R4, C4 | 2.5 kΩ, 10 nF | 2.5 kΩ, 100 pF |
| R5, R6, C6 | 1.5 kΩ, 4.775 kΩ, 10 nF | 1.5 kΩ, 4.775 kΩ, 100 pF |

---

## Results

| Case | Measured f | Sine THD |
| --- | --- | --- |
| Main, 10 kHz | 10.0 kHz | 5.07% (−25.90 dB) |
| Main, 1 MHz | 962.6 kHz | **3.99% (−27.99 dB)** |

The 1 MHz THD sits close to the theoretical floor of a triangle wave through a first-order LPF (3.80%, −28.4 dB). The 3.7% frequency error at 1 MHz comes from finite transition delay of the 10 MHz op-amp pole.

| DFT at 10 kHz | DFT at 1 MHz |
| --- | --- |
| ![DFT 10 kHz](results/dft/dft_10khz_main.png) | ![DFT 1 MHz](results/dft/dft_1mhz_main.png) |

## Sensitivity studies

- **Open-loop gain** `Av`: 10,000 → 1,000 → 100. Waveform purity barely moves (THD ≈ −28 dB even at `Av = 100`) because Stage 3's closed-loop gain is low, leaving enough loop gain.
- **Op-amp bandwidth**: 10 MHz → 1 MHz → 1 kHz. This is the real limit — at BW = 1 MHz the 1 MHz setting drops to 703.6 kHz and clips (THD 14.85%); at BW = 1 kHz both settings saturate into trapezoidal waves (THD ≈ 38%). Rule from the study: op-amp BW should be at least 10× the highest operating frequency.

DFT spectra for every case are in [`results/dft/`](results/dft/), output waveforms in [`results/waveforms/`](results/waveforms/).

---

## Repository Structure

```
Function-Generator-10kHz-1MHz-Cadence/
├── README.md
├── LICENSE
├── schematics/     # Top-level, op-amp model, and per-stage schematics
├── results/
│   ├── dft/        # DFT spectra: main, Av sweep, BW sweep
│   └── waveforms/  # Output waveforms
├── cadence/        # Virtuoso databases: opamp cell + opamp_TB testbench
└── docs/
    └── Function_Generator_Project_Report.pdf
```

Opening the Cadence databases needs Cadence Virtuoso with the same libraries; ADE XL state/results databases are not included — the report carries the full analysis and numbers.

## Report

Design equations, component sizing, DFT/THD worked calculation, and the full sensitivity discussion: [`docs/Function_Generator_Project_Report.pdf`](docs/Function_Generator_Project_Report.pdf).

*Course: EECG221 Basic Electronic Circuits, Cairo University — supervised by Dr. Ahmed Hussien, TA Eng. Mohamed Ramadan.*

## License

MIT — see [`LICENSE`](LICENSE).

---
## Mohamed Mostafa Nasr
Electronics & Communications Engineering student working across Analog IC Design, Verilog/RTL, DSP, Embedded/IoT, and AI.
- GitHub: [github.com/MMNT-ai](https://github.com/MMNT-ai)
- LinkedIn: [linkedin.com/in/mohamed-mostafa-0b732234a](https://www.linkedin.com/in/mohamed-mostafa-0b732234a)
