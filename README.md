# Battery State-of-Charge Estimation for Electric Vehicles

**Project Status: In Development**

## Overview

This project focuses on the estimation of battery State-of-Charge (SoC) using voltage and current signals, digital signal processing and estimation algorithms.

The objective is to develop and simulate a core component of a Battery Management System (BMS) for electric vehicles using MATLAB and Simulink.

## Academic Context

- **University:** Ibn Zohr University
- **Institution:** Faculty of Sciences, Agadir – Centre d'Excellence IT
- **Degree:** Master's of Excellence in Computer Engineering and Embedded Systems (IISE)
- **Module:** FPGA, VHDL and Digital Signal Processing
- **Academic Year:** 2026–2027

## Project Objectives

- Acquisition and analysis of real battery voltage and current signals.
- Time-domain and frequency-domain signal analysis.
- Digital filtering and noise reduction.
- Battery State-of-Charge estimation using Coulomb counting.
- Modelling and simulation under MATLAB and Simulink.
- Comparison and validation of estimation results.
- Analysis of quantization effects.
- Exploration of advanced estimation algorithms.

## Proposed System Architecture

```mermaid
flowchart TD
    A[Battery Voltage and Current Data] --> B[Signal Preprocessing]
    B --> C[Digital Filtering]
    C --> D[SoC Estimation]
    E[Battery Capacity and Initial SoC] --> D
    D --> F[MATLAB and Simulink Simulation]
    F --> G[Results and Performance Analysis]
```

## Technologies

| Technology | Application |
|---|---|
| MATLAB | Signal processing and algorithm development |
| Simulink | System modelling and simulation |
| Digital Signal Processing | Signal analysis and filtering |
| BMS | Battery monitoring and SoC estimation |
| Coulomb Counting | Baseline SoC estimation |
| Git / GitHub | Version control and documentation |

## Planned Repository Structure

```text
battery-soc-estimation/
├── datasets/
├── matlab/
├── simulink/
├── results/
├── documentation/
├── embedded/
├── .gitignore
└── README.md
```

## Development Roadmap

- [ ] Battery dataset acquisition
- [ ] Voltage and current signal analysis
- [ ] Digital filter design
- [ ] SoC estimation algorithm
- [ ] Simulink system modelling
- [ ] Simulation and performance evaluation
- [ ] Quantization analysis
- [ ] Technical documentation

## Future Improvements

- Extended Kalman Filter (EKF) for improved SoC estimation.
- Equivalent circuit battery modelling.
- AI-based battery state estimation.
- Interactive battery monitoring dashboard.
- Embedded implementation on STM32 or FPGA.

## Current Status

The project is currently in its initial development phase. Implementation files, simulation models and validated results will be added progressively.

## Author

**Noureddine Ogad**

Master's of Excellence in Computer Engineering and Embedded Systems — Ibn Zohr University.
