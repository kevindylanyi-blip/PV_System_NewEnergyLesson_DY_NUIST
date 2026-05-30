# Grid-Connected PV System — Simulink Model

[![MATLAB](https://img.shields.io/badge/MATLAB-R2023a-blue.svg)](https://www.mathworks.com/products/matlab.html)
[![Simulink](https://img.shields.io/badge/Simulink-R2023a-orange.svg)](https://www.mathworks.com/products/simulink.html)
[![Simscape Electrical](https://img.shields.io/badge/Simscape-Electrical-green.svg)](https://www.mathworks.com/products/simscape-electrical.html)
[![License](https://img.shields.io/badge/License-BSD--3--Clause-lightgrey.svg)](./license.txt)

A comprehensive **1 MW two-stage three-phase grid-connected photovoltaic (PV) system** simulation model built with MATLAB/Simulink and Simscape Electrical (Specialized Power Systems). This model covers the complete energy conversion chain — from PV array modeling and MPPT to DC-DC boost conversion, DC-link voltage regulation, and three-phase grid-connected inverter control with advanced modulation strategies.

---

## Table of Contents

- [System Overview](#system-overview)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Model Components](#model-components)
- [Control Strategy](#control-strategy)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Simulation Parameters](#simulation-parameters)
- [Applications](#applications)
- [Documentation](#documentation)
- [License](#license)
- [Author](#author)

---

## System Overview

This model simulates a complete grid-connected PV generation system suitable for **1 MW-class** solar farms. The system employs a **two-stage power conversion** topology:

```
 PV Array  →  DC-DC Boost  →  DC-Link  →  3-Phase Inverter  →  Grid
  (1 MW)     (1000 Hz)       (800V)      (SVPWM / SPWM)       (50 Hz)
```

- **Front-end**: DC-DC Boost converter performs MPPT and steps up the PV voltage
- **Back-end**: Three-phase IGBT inverter converts DC to AC and feeds power into the grid
- **Control**: Four-level cascaded control with P&O MPPT, voltage regulation, and dq-frame current control

---

## Architecture

```
                    ┌─────────────────────────────────────────────┐
                    │                Control System                │
                    │                                              │
   Irradiance  ┌────┴──────┐   ┌──────────┐   ┌───────────────┐   │
   ───────────→│ PV Model  │──→│   P&O    │──→│  Vref (Goto)  │   │
               │ (1-Diode) │   │   MPPT   │   └───────┬───────┘   │
               └─────┬─────┘   └──────────┘           │           │
                     │                                 ▼           │
               ┌─────┴─────┐                    ┌──────────┐      │
               │ DC-DC     │←───────────────────│ PID Ctrl  │      │
               │ Boost     │     Duty Cycle     │ P=0.05    │      │
               │ L=45mH    │                    │ I=0.8     │      │
               └─────┬─────┘                    └──────────┘      │
                     │                                              │
               ┌─────┴─────┐   ┌──────────┐   ┌───────────────┐   │
               │ DC-Link   │──→│ Vdc PI   │──→│ Id_ref (Goto) │   │
               │ 800V      │   │ Kp=3     │   └───────┬───────┘   │
               └─────┬─────┘   │ Ki=280   │           │           │
                     │         └──────────┘           ▼           │
               ┌─────┴─────┐                    ┌──────────┐      │
               │ 3-Phase   │←───────────────────│ dq Current│      │
               │ IGBT      │    6 PWM Pulses    │ Control + │      │
               │ Inverter  │                    │ SVPWM     │      │
               └─────┬─────┘                    └──────────┘      │
                     │                              ▲              │
               ┌─────┴─────┐                    ┌──────────┐      │
               │ LC Filter │                    │   PLL    │      │
               │ L=0.45mH  │                    │ (Synch)  │      │
               └─────┬─────┘                    └──────────┘      │
                     │                                              │
               ┌─────┴─────┐                                       │
               │   Grid    │←── Vabc ──────────────────────────────┘
               │  400V/50Hz│
               └───────────┘
```

---

## Key Features

- **Complete PV System Modeling**
  - Single-diode PV cell model with algebraic constraint solver for accurate I-V characteristics
  - Perturb & Observe (P&O) MPPT algorithm with configurable step size and sampling rate

- **Two-Stage Power Conversion**
  - DC-DC Boost converter (1 kHz switching, 45 mH inductor) with PID voltage control
  - Three-phase IGBT full-bridge inverter with 800V DC-link

- **Advanced Control Strategies**
  - **Voltage-oriented control (VOC)** in the synchronous dq reference frame
  - Cascaded control: MPPT → PV voltage → DC-link voltage → grid current
  - Decoupled active/reactive power control (unit power factor operation)

- **Dual Modulation Schemes**
  - **SVPWM** (Space Vector PWM) — ~10 kHz equivalent, 5-layer nested implementation
  - **Third-Harmonic Injection SPWM** — 20 kHz carrier, mathematically equivalent to SVPWM

- **Comprehensive Monitoring**
  - Multiple scopes and displays for real-time waveform observation
  - Instantaneous active & reactive power calculation (pq theory)
  - SRF-PLL for grid synchronization

---

## Model Components

### Top-Level Subsystems

| Subsystem | Function | Key Details |
|-----------|----------|-------------|
| **PV Model1** | PV array + MPPT | Single-diode model, P&O algorithm, configurable Isc/Voc/Im/Vm |
| **Subsystem1** | DC-DC Boost converter | 45 mH inductor, 2300 μF output cap, 1 kHz PWM |
| **Battery/electrolyzer controller** | DC-link voltage outer loop | PI control (Kp=3, Ki=280), outputs Id_ref |
| **Subsystem2** | Grid current inner loop + SVPWM | dq-frame PI control, 5-layer SVPWM generator |
| **Gate Pulses 2** | Alternative SPWM modulator | Third-harmonic injection, 20 kHz switching |
| **LC Filter** | Output filter | 0.45 mH series inductor, 1.0 Ω damping resistor |
| **Discrete 3-phase PLL** | Grid synchronization | SRF-PLL, 45–55 Hz range |
| **3-phase Instantaneous P&Q** | Power calculation | pq instantaneous power theory |

### PV Module Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Isc | 9.03 A | Short-circuit current (per module) |
| Voc | 46 V | Open-circuit voltage (per module) |
| Im | 8.5 A | MPP current (per module) |
| Vm | 37.7 V | MPP voltage (per module) |
| ns | 20 | Modules in series |
| Npp | 165 | Modules in parallel |

---

## Control Strategy

### Four-Level Cascaded Control

| Level | Controller | Input | Output | Frequency |
|-------|-----------|-------|--------|-----------|
| **1** | P&O MPPT | Vpv, Ipv | Vref | 500 Hz |
| **2** | Boost PID | Vref, Vpv | Duty cycle D | 1,000 Hz |
| **3** | DC-link PI | Vdc_ref (800V), Vdc_meas | Id_ref | 50 kHz |
| **4** | Grid current PI + SVPWM | Id_ref, Iq_ref (=0), I_grid | 6 PWM pulses | ~10 kHz |

### MPPT — Perturb & Observe

- Sampling period: 2 ms (500 Hz)
- Perturbation step: 0.005 (normalized)
- Initial Vref: 750 V
- Sign-based decision: `Vref(k+1) = Vref(k) + step × sign(dP) × sign(dV)`

### Grid Current Control — dq Decoupling

- d-axis PI: Kp = 0.08, Ki = 200 (controls active power)
- q-axis PI: Kp = 0.08, Ki = 200 (controls reactive power, Iq_ref = 0 for unity PF)
- Grid voltage feedforward for disturbance rejection
- All coordinate transformations synchronized via PLL

---

## Requirements

- **MATLAB** R2023a or later
- **Simulink**
- **Simscape Electrical** (formerly SimPowerSystems / Specialized Power Systems)
- **Control System Toolbox** (optional, for PID tuning)

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/gridconnectedpvsystem.git
   cd gridconnectedpvsystem
   ```

2. **Open MATLAB** and navigate to the project directory.

3. **Open the model:**
   ```matlab
   open_system('gridconnectedpvsystem')
   ```

4. **Run the simulation:**
   - Set the desired simulation stop time (recommended: ≥ 3 seconds to reach steady state)
   - Click **Run** or use:
   ```matlab
   sim('gridconnectedpvsystem')
   ```

5. **View results:**
   - Open scopes to observe waveforms (PV voltage/current, DC-link voltage, grid currents, power)
   - Use `powergui` → **FFT Analysis** to analyze harmonic content (THD)
   - Check displays for real-time numerical values

### Exploring Different Modulation Strategies

The model includes two alternative PWM generation paths:
- **SVPWM** (default): Active in `Subsystem2`. 5-layer implementation with sector detection, dwell-time calculation, and PWM generation.
- **Third-Harmonic Injection SPWM**: Available in `Gate Pulses 2`. Toggle the `i` checkbox in the mask to enable/disable harmonic injection. Set `m` to adjust modulation index.

---

## Simulation Parameters

### Power Stage

| Parameter | Value | Unit |
|-----------|-------|------|
| PV array rated power | ~1 | MW |
| DC-link rated voltage | 800 | V |
| Boost inductor | 45 | mH |
| DC-link capacitor | 2 × 2300 | μF |
| Filter inductor | 0.45 | mH |
| Filter damping resistor | 1.0 | Ω |
| Grid voltage (line-line) | 400 | V |
| Grid frequency | 50 | Hz |

### Switching Frequencies

| Converter | Frequency |
|-----------|-----------|
| DC-DC Boost | 1,000 Hz |
| SVPWM (equivalent) | ~10,000 Hz |
| SPWM (Gate Pulses 2) | 20,000 Hz |

### Controller Parameters

| Controller | Kp | Ki | Ts | Output Limit |
|------------|-----|-----|-----|-------------|
| Boost PID | 0.05 | 0.8 | — | D: [0, 0.95] |
| DC-link voltage PI | 3 | 280 | 20 μs | ±6000 |
| d-axis current PI | 0.08 | 200 | 100 μs | ±1 |
| q-axis current PI | 0.08 | 200 | 100 μs | ±1 |

### Simulation Settings

| Setting | Value |
|---------|-------|
| Solver type | Discrete (Tustin) |
| Sample time | 20 μs (50 kHz) |
| Simulation mode | Discrete |

---

## Applications

This model is suitable for:

### Academic & Educational
- Teaching PV generation principles, power electronics, and grid integration
- Demonstrating MPPT algorithms (P&O, with easy extension to INC, variable-step, etc.)
- Comparing modulation strategies (SVPWM vs. third-harmonic injection SPWM)
- Studying cascaded control design (PI tuning, dq decoupling, PLL synchronization)

### Engineering & Research
- Preliminary design and sizing of MW-scale PV plants
- Controller parameter optimization and stability analysis
- Power quality assessment (THD analysis via powergui FFT tool)
- Evaluating grid interaction under varying irradiance conditions

### Hardware-in-the-Loop & Code Generation
- Generating C code for DSP/FPGA controllers via **Simulink Coder** / **Embedded Coder**
- Generating HDL code for SVPWM modules via **HDL Coder**
- Real-time HIL simulation with Speedgoat or OPAL-RT platforms

### Potential Extensions
- Partial shading and multi-peak MPPT algorithms
- Hybrid energy storage integration (battery + bidirectional DC-DC)
- Low Voltage Ride-Through (LVRT) and grid fault response
- Virtual Synchronous Generator (VSG) control
- Multi-inverter parallel operation for large-scale PV farms

---

## Documentation

Detailed analysis reports (in Chinese) are included in the repository:

- [`光伏并网发电系统模型分析报告.md`](./光伏并网发电系统模型分析报告.md) — Comprehensive system analysis including topology, component details, control strategy, signal flow, and waveform analysis
- [`光伏并网系统子系统深度分析报告.md`](./光伏并网系统子系统深度分析报告.md) — In-depth subsystem-by-subsystem analysis with specific waveform monitoring guidance and application scenarios

---

## File Structure

```
gridconnectedpvsystem/
├── gridconnectedpvsystem.slx          # Main Simulink model (R2023a)
├── gridconnectedpvsystem.slx.r2023a   # R2023a backup copy
├── license.txt                        # BSD 3-Clause License
├── README.md                          # This file
├── 光伏并网发电系统模型分析报告.md       # System analysis report (Chinese)
├── 光伏并网系统子系统深度分析报告.md     # Subsystem deep-dive report (Chinese)
└── slx_extracted/                     # Extracted model XML (for reference)
```

---

## License

This project is licensed under the **BSD 3-Clause License** — see the [LICENSE](./license.txt) file for details.

Copyright (c) 2025, Hafizur Rahman. All rights reserved.

---

## Author

**Hafizur Rahman** (2025)

---

## Citation

If you use this model in your research or teaching, please cite:

```bibtex
@software{rahman2025gridconnectedpv,
  author    = {Hafizur Rahman},
  title     = {Grid-Connected PV System Simulink Model},
  year      = {2025},
  note      = {MATLAB/Simulink model of a 1 MW two-stage three-phase grid-connected photovoltaic system},
  url       = {https://github.com/<your-username>/gridconnectedpvsystem}
}
```

---

*Model built with MATLAB/Simulink R2023a and Simscape Electrical.*
