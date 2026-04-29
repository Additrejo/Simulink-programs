# PID_ClosedLoop — Simulink Closed-Loop Control Simulation

![MATLAB/Simulink](https://img.shields.io/badge/MATLAB-Simulink-blue?logo=mathworks)
![Control Systems](https://img.shields.io/badge/Domain-Control%20Systems-orange)
![License](https://img.shields.io/badge/License-Academic-green)

![alt text](PID_ClosedLoop.png)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Block Diagram](#block-diagram)
4. [Components Description](#components-description)
5. [Simulation Results](#simulation-results)
6. [Requirements](#requirements)
7. [Getting Started](#getting-started)
8. [PID Tuning Guide](#pid-tuning-guide)
9. [Applications](#applications)
10. [License](#license)

---

## Project Overview

This Simulink model implements a **continuous-time closed-loop control simulation** using a Proportional-Integral-Derivative (PID) controller. The core objective is to demonstrate how to force a physical plant — represented by a generic first-order transfer function $\frac{1}{s+1}$ — to accurately track a dynamic, periodic reference signal (sine wave).

The model is designed as a **foundational control architecture** that can be adapted to a wide range of engineering challenges, from thermal regulation in battery testing equipment to orientation correction in space rovers.

---

## System Architecture

The control loop is composed of four sequential stages:

```
Reference Signal ──► [Σ] ──► PID Controller ──► Plant ──► Output
  (Sine Wave)         ▲─────────────────────────────────────┘
                    (–) Negative Feedback
```

**Signal flow:**

1. A **sine wave** generates the desired reference trajectory.
2. A **summing junction** computes the instantaneous error: `e(t) = r(t) − y(t)`.
3. The **PID controller** processes the error and outputs a corrective command `u(t)`.
4. The **plant** $\frac{1}{s+1}$ transforms the control signal into the physical response `y(t)`.
5. The **scope** overlays the reference and the plant output for real-time performance analysis.

---

## Block Diagram

The Simulink model (`PID_ClosedLoop.slx`) contains the following blocks connected in sequence:


![alt text](pid_closed_loop_diagram.svg)


> **Note:** The scope displays two signals simultaneously: the **Transfer Function** output (yellow) and the **Sine Wave** reference (blue), enabling direct visual comparison.

---

## Components Description

### 1. Sine Wave (Reference Signal)
Generates the set-point that the system must track. Acts as the dynamic reference dictating the ideal trajectory.

| Parameter | Default Value |
|-----------|--------------|
| Amplitude | 1 |
| Frequency | 1 rad/s |
| Phase     | 0 rad |

### 2. Sum Block (Error Calculation)
Implements **negative feedback** by subtracting the measured plant output from the reference signal, producing the error signal `e(t)`.

### 3. PID Controller — `PID(s)`
Applies proportional, integral, and derivative actions to generate the optimal corrective command. The control law is:

$$u(t) = K_p \cdot e(t) + K_i \int_0^t e(\tau)\, d\tau + K_d \frac{d\,e(t)}{dt}$$

| Gain | Symbol | Role |
|------|--------|------|
| Proportional | $K_p$ | Reduces rise time, improves tracking |
| Integral     | $K_i$ | Eliminates steady-state error |
| Derivative   | $K_d$ | Reduces overshoot, improves stability |

### 4. Plant — Transfer Function $\frac{1}{s+1}$
A **first-order linear system** that models the physical process being controlled. Its time constant $\tau = 1\,\text{s}$ introduces a natural lag between input and output.

### 5. Scope (Performance Analysis)
A **multi-port scope** that plots the reference (sine wave) and the actual plant output simultaneously, allowing real-time visual tuning of controller gains.

---

## Simulation Results

After running the simulation (stop time: `T = 10 s`), the scope displays:

- **Blue trace:** Input sine wave reference signal.
- **Yellow trace:** Plant output controlled by the PID.

A well-tuned PID will result in the yellow trace closely following the blue trace with minimal **phase lag** and no **steady-state error**.

---

## Requirements

| Tool | Version |
|------|---------|
| MATLAB | R2021a or later (recommended) |
| Simulink | Included with MATLAB |
| Control System Toolbox | Optional (for automatic tuning) |

---

## Getting Started

### 1. Clone or download the repository

```bash
git clone https://github.com/your-username/PID_ClosedLoop.git
cd PID_ClosedLoop
```

### 2. Open the model in MATLAB

```matlab
open('PID_ClosedLoop.slx')
```

### 3. Run the simulation

Click the **Run** button in the Simulink toolbar, or execute from the MATLAB command window:

```matlab
sim('PID_ClosedLoop')
```

### 4. Observe results

The scope window will open automatically. Use the **MEASUREMENTS** tab to inspect rise time, overshoot, and steady-state error.

---

## PID Tuning Guide

To minimize phase lag and steady-state error, adjust the PID gains iteratively:

1. **Start with $K_i = 0$ and $K_d = 0$.** Increase $K_p$ until the output roughly tracks the reference.
2. **Increase $K_i$** gradually to eliminate any residual steady-state offset.
3. **Add $K_d$** carefully to reduce overshoot and improve transient response.
4. Use the **PID Tuner app** (Control System Toolbox) for automated gain selection:

```matlab
pidTuner(tf(1, [1 1]), 'PID')
```

> **Tip:** For sine wave tracking, a higher $K_d$ can compensate for the phase lag introduced by the plant's time constant.

---

## Applications

This fundamental control architecture serves as the algorithmic baseline for more complex engineering challenges, including:

- **Thermal regulation** — Controlling temperature profiles in Li-Ion battery testing equipment.
- **Space instrumentation** — Correcting orientation systems in satellites and scientific rovers.
- **Motor control** — Speed and position regulation in servo-driven systems.
- **Process engineering** — Flow and pressure control in industrial pipelines.

---

## License

This model is distributed for **academic and educational use**. Refer to your institution's software licensing terms for MATLAB/Simulink usage rights.

---

*Generated with MATLAB Simulink — Academic License*