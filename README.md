# Three-Stage Automatic Power Factor Correction (APFC) System

An end-to-end **Automatic Power Factor Correction (APFC)** project combining an **Arduino-based hardware prototype** and a **MATLAB/Simulink R2025b (Simscape Electrical — Specialized Power Systems)** simulation model. The system monitors real-time electrical parameters on a **230 V, 50 Hz** feeder feeding a **7.2 kW** inductive load and automatically switches a **3-stage parallel capacitor bank** to raise power factor from **0.65 to 0.95** (~46% improvement) while reducing reactive power demand by roughly **40%**.

## Key Features
- **Closed-Loop Stage Switching:** Uses a persistent-state controller with hysteresis and anti-hunting logic to drive three parallel capacitor stages (`s1`, `s2`, `s3`) without rapid relay chattering.
- **Stepped Load Testing:** Includes a base inductive (`RL`) branch plus a breaker-controlled stepped inductive load (`t = 0.4 s` in simulation) to validate dynamic compensation.
- **Hardware & Simulation Parity:** Mirrors the Arduino + PZEM-004T + 16x2 I2C LCD + 3-stage relay bank prototype in a discrete Simulink R2025b model.
- **Real-Time Telemetry:** Displays active power (`P`), reactive power (`Q`), power factor (`PF`), and breaker states on LCD/Scope/Display blocks.

## System Sizing & Formulas
- **Required reactive compensation:**
  $$Q_c = P\left(\tan\theta_1 - \tan\theta_2\right), \qquad \theta = \arccos(\text{PF})$$
- **Single-phase branch capacitance:**
  $$C_k = \frac{Q_{c,k}}{2\pi f V^2}$$
- **3-phase delta-connected per-phase capacitance:**
  $$C_{\Delta,k} = \frac{Q_{c,k}}{3 \cdot 2\pi f V_{LL}^2}$$
- **Reference configuration (230 V, 50 Hz, 7.2 kW base load):** Parallel RL reference around $R_p \approx 7.35\ \Omega$, $L_p \approx 20.0\ \text{mH}$, and three parallel capacitor stages sized near $120\ \mu\text{F}$ (~2 kVAR per stage) for step compensation.

## Repository Structure
```text
apfc-3stage/
├── hardware/
│   ├── apfc_arduino.ino          # PZEM-004T readout, 16x2 I2C LCD, 3-stage relay control
│   └── wiring_notes.md           # CT/VT safety, bleeder resistors, relay driver notes
├── simulink/
│   ├── APFC_3Stage_R2025b.slx    # Simscape Electrical (Specialized Power Systems) model
│   └── controller_fcn.m          # MATLAB Function switching logic (s1, s2, s3, pf)
├── docs/
│   └── waveforms/                # Scope captures, PF recovery plots, commissioning logs
└── README.md
