# Harmonic Oscillators in Analog Circuits
 
Analog op-amp implementations of four classic oscillator systems:
 
| Short name | System | Equation |
|-----------|--------|----------|
| **SHO** | Simple Harmonic Oscillator | $\ddot{x} + \omega_0^2 x = 0$ |
| **DHO** | Damped Harmonic Oscillator | $\ddot{x} + 2\zeta\omega_0 \dot{x} + \omega_0^2 x = 0$ |
| **FHO** | Forced Harmonic Oscillator | $\ddot{x} + 2\zeta\omega_0 \dot{x} + \omega_0^2 x = F_0\cos(\omega t)$ |
| **CHO** | Coupled Harmonic Oscillators | $\ddot{x}_1 + \omega_0^2 x_1 + \kappa(x_1 - x_2) = 0$ <br> $\ddot{x}_2 + \omega_0^2 x_2 + \kappa(x_2 - x_1) = 0$ |
 
---
 
## Table of Contents
1. [Overview](#1-overview)
2. [Analog Computing Approach](#2-analog-computing-approach)
3. [Components and Tools](#3-components-and-tools)
4. [SHO: Simple Harmonic Oscillator](#4-sho-simple-harmonic-oscillator)
5. [DHO: Damped Harmonic Oscillator](#5-dho-damped-harmonic-oscillator)
6. [FHO: Forced Harmonic Oscillator](#6-fho-forced-harmonic-oscillator)
7. [CHO: Coupled Harmonic Oscillators](#7-cho-coupled-harmonic-oscillators)
8. [Comparison of All Four Cases](#8-comparison-of-all-four-cases)
9. [Practical Issues and Fixes](#9-practical-issues-and-fixes)
10. [Simulation and Usage](#10-simulation-and-usage)
11. [Repository Structure](#11-repository-structure)
12. [Applications](#12-applications)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)
15. [License](#15-license)
16. [Author](#16-author)
 
---
 
## 1. Overview
This project builds electrical analogs of mechanical oscillating systems using operational amplifiers. Instead of solving the differential equations numerically, the circuit solves them **continuously in real time**: voltages stand in for position, velocity and acceleration, and the op-amp stages perform integration, summation and sign inversion.
 
The project follows a progression. Each case adds one physical effect to the previous one:
 
- **SHO**: the ideal oscillator, with no loss and no drive
- **DHO**: adds energy loss (damping)
- **FHO**: adds an external periodic drive (resonance)
- **CHO**: links two oscillators together (normal modes and beats)
 
**Mechanical to electrical mapping**
 
| Mechanical quantity | Circuit quantity |
|--------------------|------------------|
| Position $x$ | Output voltage of integrator 2 |
| Velocity $\dot{x}$ | Output voltage of integrator 1 (inverted) |
| Acceleration $\ddot{x}$ | Input to integrator 1 |
| Spring constant / mass ($\omega_0^2$) | $1/(RC)^2$ |
| Damping coefficient | Resistor $R_q$ across the integrator capacitor |
| Driving force | Function generator through a summing resistor $R_f$ |
| Coupling spring $\kappa$ | Coupling resistor $R_c$ between loops |
 
---
 
## 2. Analog Computing Approach
Rewrite the equation of motion so the highest derivative stands alone:
 
$$
\ddot{x} = -2\zeta\omega_0 \dot{x} - \omega_0^2 x + F(t)
$$
 
Integrating once gives velocity, and integrating again gives position. Feeding those signals back to the input with the correct signs and weights closes the loop, so the circuit satisfies the equation.
 
**Building blocks**
- **Inverting integrator:** $V_\text{out} = -\dfrac{1}{RC}\displaystyle\int V_\text{in}\,dt$
- **Inverting summer:** adds several weighted signals
- **Unity inverter:** flips the sign when a stage has the wrong polarity
- **Lossy integrator:** a resistor across the capacitor produces a damping term
 
Choosing equal $R$ and $C$ in the integrators sets the time scale:
 
$$
\omega_0 = \frac{1}{RC}, \qquad f_0 = \frac{1}{2\pi RC}
$$
 
---
 
## 3. Components and Tools
 
| Item | Details |
|------|---------|
| Op-amps | TL072 / TL074 (low offset, JFET input) or LM741 |
| Resistors | 1% metal film; $R = 10\ \text{k}\Omega$ (example value) |
| Capacitors | 10 nF film or C0G/NP0; low tolerance for accurate $f_0$ |
| Potentiometers | 100 kΩ multi-turn for damping ($R_q$) and coupling ($R_c$) |
| Power supply | Dual ±12 V |
| Function generator | Drive source for FHO |
| Oscilloscope | Two or more channels, XY mode for phase portraits |
| Simulator | LTspice (also works in Multisim / Proteus) |
 
**Example design values used in this README** (replace with your own):
 
$$
R = 10\ \text{k}\Omega, \quad C = 10\ \text{nF}
$$
 
$$
\omega_0 = \frac{1}{RC} = 10^4\ \text{rad/s}, \qquad f_0 = \frac{1}{2\pi RC} \approx 1.59\ \text{kHz}
$$
 
---
 
## 4. SHO: Simple Harmonic Oscillator
 
### 4.1 Equation
 
$$
\ddot{x} + \omega_0^2 x = 0 \qquad\Rightarrow\qquad x(t) = A\cos(\omega_0 t + \varphi)
$$
 
### 4.2 Circuit implemented
A loop of three op-amp stages:
 
1. **Integrator 1:** takes $-x$ and produces the velocity signal
2. **Integrator 2:** integrates the velocity to produce $x$
3. **Unity inverter:** produces $-x$ and feeds it back to integrator 1
 
```
   ┌───────────────────────────────────────────────────────────┐
   │                                                           │
   └─► [Integrator 1] ──► [Integrator 2] ──► x ──► [Inverter] ─┘
          (velocity)         (position)             (−x)
```

 <img width="80% height=60%" src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/simple_harmonic_oscillator_analog_circuit.png">

Both integrators use the same $R$ and $C$, so $\omega_0 = 1/(RC)$. The initial condition (starting amplitude) is set by pre-charging $C_2$ through a switch, as on a classic analog computer, or by a short pulse into the loop.
 
### 4.3 Expected behavior
- Sinusoidal output at $f_0 = \dfrac{1}{2\pi RC} \approx 1.59\ \text{kHz}$
- Velocity signal shifted by $90^\circ$ relative to position
- XY plot (position vs. velocity) is a circle or ellipse, a phase portrait of constant energy
 
### 4.4 Results
| Quantity | Theoretical | Simulated | Measured |
|----------|------------|-----------|----------|
| $f_0$ | 1.59 kHz | _fill in_ | _fill in_ |
| Phase between $x$ and $\dot{x}$ | $90^\circ$ | _fill in_ | _fill in_ |
| Amplitude after 50 cycles | constant | _fill in_ | _fill in_ |
 
Waveform screenshots: `images/sho_waveform.png`, `images/sho_phase_portrait.png`
 
### 4.5 Observations
- With ideal parts the loop is marginally stable. Real op-amps have offset, finite gain-bandwidth and component tolerance, so the amplitude slowly grows or decays.
- Amplitude drift is the main practical limitation. See [Section 9](#9-practical-issues-and-fixes).
 
---
 
## 5. DHO: Damped Harmonic Oscillator
 
### 5.1 Equation
 
$$
\ddot{x} + 2\zeta\omega_0 \dot{x} + \omega_0^2 x = 0
$$
 
| Regime | Condition | Behavior |
|--------|-----------|----------|
| Underdamped | $\zeta < 1$ | Decaying oscillation |
| Critically damped | $\zeta = 1$ | Fastest return to zero without oscillating |
| Overdamped | $\zeta > 1$ | Slow exponential return |
 
### 5.2 Circuit implemented
The SHO loop with one change: a **resistor $R_q$ is placed in parallel with the capacitor of integrator 1**, which turns it into a lossy integrator. The leakage produces a term proportional to velocity, which is exactly the damping term.
 
$$
\zeta = \frac{R}{2R_q}, \qquad Q = \frac{1}{2\zeta} = \frac{R_q}{R}
$$

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/dho.png" width="100%"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/x0_trim_pot_connection_to_supply.png" width="100%"></td>
  </tr>
</table>
 
**Example settings ($R = 10\ \text{k}\Omega$)**
 
| Target $\zeta$ | $R_q$ | $Q$ | Regime |
|----------|-----|---|--------|
| 0.1 | 50 kΩ | 5 | Underdamped |
| 0.5 | 10 kΩ | 1 | Underdamped |
| 1.0 | 5 kΩ | 0.5 | Critical |
| 2.0 | 2.5 kΩ | 0.25 | Overdamped |
 
A potentiometer for $R_q$ lets you sweep through all regimes on one board.
 
### 5.3 Measurements
 
Logarithmic decrement:
 
$$
\delta = \ln\frac{x_n}{x_{n+1}} = \frac{2\pi\zeta}{\sqrt{1-\zeta^2}}
$$
 
Damped frequency:
 
$$
\omega_d = \omega_0\sqrt{1-\zeta^2}
$$
 
Decay time constant:
 
$$
\tau = \frac{1}{\zeta\omega_0}
$$
 
### 5.4 Results
| $R_q$ | $\zeta$ (theory) | $\zeta$ (measured) | $Q$ (theory) | $Q$ (measured) | $f_d$ (measured) |
|-----|-----------|--------------|-----------|--------------|----------------|
| 50 kΩ | 0.1 | _fill in_ | 5 | _fill in_ | _fill in_ |
| 10 kΩ | 0.5 | _fill in_ | 1 | _fill in_ | _fill in_ |
| 5 kΩ | 1.0 | _fill in_ | 0.5 | _fill in_ | n/a |
| 2.5 kΩ | 2.0 | _fill in_ | 0.25 | _fill in_ | n/a |
 
Waveform screenshots: `images/dho_underdamped.png`, `images/dho_critical.png`, `images/dho_overdamped.png`
 
### 5.5 Observations
- Smaller $R_q$ means more damping, since more current leaks away from the capacitor.
- The phase portrait spirals inward toward the origin for $\zeta < 1$.
 
---
 
## 6. FHO: Forced Harmonic Oscillator
 
### 6.1 Equations
Two kinds of external force are studied:
 
**(a) Sinusoidal force**
 
$$
\ddot{x} + 2\zeta\omega_0 \dot{x} + \omega_0^2 x = F_0\cos(\omega t)
$$
 
**(b) Constant force (step input)**
 
$$
\ddot{x} + 2\zeta\omega_0 \dot{x} + \omega_0^2 x = F_0
$$
 
### 6.2 Circuit implemented
The DHO circuit plus an **extra input resistor $R_f$** on integrator 1 that brings in the external force. The force amplitude is scaled by $R_f$.
 
- **Case (a):** connect the function generator (sine wave) to $R_f$.

  <table>
  <tr>
    <td width="50%">
     <img width="60%" height="50%" src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/forced_oscillator_analog_computer.png">width="100%"></td>
    <td width="50%">
     <img width="60%" height="50%" src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/complete_forced_damped_oscillator_schematic.png">width="100%"></td>
  </tr>
</table>

- **Case (b):** apply a DC level to $R_f$, or use a low-frequency square wave (well below $f_0$) so the scope shows repeated step responses.

  <img width="60%" height="50%" src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/forced_oscillator_constant_force_A_schematic.png">

 
### 6.3 Theory: sinusoidal force
Steady-state amplitude:
 
$$
A(\omega) = \frac{F_0}{\sqrt{(\omega_0^2 - \omega^2)^2 + (2\zeta\omega_0\omega)^2}}
$$
 
Phase lag of the response behind the drive:
 
$$
\varphi(\omega) = \arctan\!\left(\frac{2\zeta\omega_0\omega}{\omega_0^2 - \omega^2}\right)
$$
 
- Peak amplitude occurs near $\omega_r = \omega_0\sqrt{1 - 2\zeta^2}$
- At $\omega = \omega_0$, the phase lag is $90^\circ$ and $A = \dfrac{F_0 Q}{\omega_0^2}$
- Higher $Q$ gives a taller, narrower peak, with bandwidth $\Delta f \approx \dfrac{f_0}{Q}$
 
### 6.4 Theory: constant force (step response)
The equilibrium shifts from $x = 0$ to
 
$$
x_\text{eq} = \frac{F_0}{\omega_0^2}
$$
 
For $\zeta < 1$ with $x(0) = \dot{x}(0) = 0$:
 
$$
x(t) = \frac{F_0}{\omega_0^2}\left[1 - e^{-\zeta\omega_0 t}\left(\cos\omega_d t + \frac{\zeta}{\sqrt{1-\zeta^2}}\sin\omega_d t\right)\right], \qquad \omega_d = \omega_0\sqrt{1-\zeta^2}
$$
 
| Quantity | Formula |
|----------|---------|
| Final value | $F_0/\omega_0^2$ |
| Overshoot | $M_p = e^{-\pi\zeta/\sqrt{1-\zeta^2}}$ |
| Peak time | $t_p = \pi/\omega_d$ |
| Settling time (2%) | $t_s \approx 4/(\zeta\omega_0)$ |
 
Without damping ($\zeta = 0$) this becomes $x(t) = \dfrac{F_0}{\omega_0^2}\,(1 - \cos\omega_0 t)$, an oscillation around the shifted equilibrium.
 
### 6.5 Experiment procedure
 
**Sinusoidal force**
1. Set a fixed damping (for example $\zeta = 0.1$).
2. Apply a sinusoidal drive and sweep frequency from about $0.2f_0$ to $2f_0$.
3. At each frequency, record the output amplitude and the phase difference between the drive and $x$.
4. Plot amplitude vs. frequency (resonance curve) and phase vs. frequency.
5. Repeat for several damping values to compare peak heights and widths.
 
**Constant force**
1. Apply a DC step (or a low-frequency square wave) through $R_f$.
2. Record the output on the scope and measure the final value, overshoot, peak time and settling time.
3. Repeat for several damping values ($\zeta = 0.1,\ 0.5,\ 1,\ 2$) and compare with theory.
 
### 6.6 Results
 
**(a) Sinusoidal force: resonance**
 
| $f / f_0$ | Amplitude (V) | Phase (°) |
|--------|---------------|-----------|
| 0.25 | _fill in_ | _fill in_ |
| 0.50 | _fill in_ | _fill in_ |
| 0.90 | _fill in_ | _fill in_ |
| 1.00 | _fill in_ | _fill in_ |
| 1.10 | _fill in_ | _fill in_ |
| 1.50 | _fill in_ | _fill in_ |
| 2.00 | _fill in_ | _fill in_ |
 
Plots: `images/fho_resonance_curve.png`, `images/fho_phase_curve.png`
 
**(b) Constant force: step response**
 
| $\zeta$ | $M_p$ (theory) | $M_p$ (measured) | $t_p$ (theory) | $t_p$ (measured) | $t_s$ (theory) | $t_s$ (measured) | Final value (measured) |
|---------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
| 0.1 | 72.9% | _fill in_ | 0.316 ms | _fill in_ | 4.0 ms | _fill in_ | _fill in_ |
| 0.5 | 16.3% | _fill in_ | 0.363 ms | _fill in_ | 0.8 ms | _fill in_ | _fill in_ |
| 1.0 | 0% | _fill in_ | n/a | _fill in_ | _calc_ | _fill in_ | _fill in_ |
| 2.0 | 0% | _fill in_ | n/a | _fill in_ | _calc_ | _fill in_ | _fill in_ |
 
Theory values use $\omega_0 = 10^4\ \text{rad/s}$ (example values $R = 10\ \text{k}\Omega$, $C = 10\ \text{nF}$).
 
Plots: `images/fho_step_response.png`
 
### 6.7 Observations
- **Sinusoidal force:** response peaks at resonance, and the phase swings from $0^\circ$ (far below $f_0$) through $90^\circ$ (at $f_0$) toward $180^\circ$ (far above $f_0$).
- Just after switching on a sinusoidal drive there is a **transient**, a beat between the natural and driven frequencies, that dies out at the damping rate and leaves the steady state.
- **Constant force:** the output settles at $F_0/\omega_0^2$, overshooting and ringing when $\zeta < 1$. Less damping gives more overshoot and a longer settling time.
- With $\zeta \ge 1$ there is no overshoot, and the response creeps up to the final value.

#### Combined Circuit Implementation :

   <img width="50000" src="https://raw.githubusercontent.com/Chaks1603/Harmonic-Oscillator-in-Analog-Circuit-readme.md/refs/heads/main/Circuits/forced%20oscillator%20schematic.png">

---
 
## 7. CHO: Coupled Harmonic Oscillators
 
### 7.1 Equations
 
$$
\ddot{x}_1 + \omega_0^2 x_1 + \kappa(x_1 - x_2) = 0
$$
 
$$
\ddot{x}_2 + \omega_0^2 x_2 + \kappa(x_2 - x_1) = 0
$$
 
### 7.2 Circuit implemented
Two identical oscillator loops, each built as in the SHO (optionally with light damping). A **coupling resistor $R_c$** connects the two loops so that each loop receives a signal proportional to $(x_1 - x_2)$ at its integrator-1 summing node.
 
$$
\kappa = \omega_0^2\,\frac{R}{R_c}, \qquad \frac{\kappa}{\omega_0^2} = \frac{R}{R_c}
$$
 
**Example ($R = 10\ \text{k}\Omega$, $R_c = 100\ \text{k}\Omega$):** $\kappa/\omega_0^2 = 0.1$
 
### 7.3 Normal modes
| Mode | Motion | Frequency |
|------|--------|-----------|
| In-phase | $x_1 = x_2$ | $\omega_1 = \omega_0$ |
| Out-of-phase | $x_1 = -x_2$ | $\omega_2 = \sqrt{\omega_0^2 + 2\kappa}$ |
 
For the example values: $f_1 = 1.59\ \text{kHz}$ and $f_2 = f_0\sqrt{1.2} \approx 1.74\ \text{kHz}$.
 
### 7.4 Beats
Excite only oscillator 1. Energy then transfers back and forth between the loops at the beat frequency:
 
$$
f_\text{beat} = f_2 - f_1 \approx 152\ \text{Hz} \qquad \text{(example values)}
$$
 
so the energy completely hands over roughly every $\dfrac{1}{2 f_\text{beat}} \approx 3.3\ \text{ms}$.
 
### 7.5 Experiment procedure
1. **Beats:** give an initial amplitude to loop 1 only and watch both outputs on the scope.
2. **In-phase mode:** start both loops with equal amplitude and the same sign; measure $f_1$.
3. **Out-of-phase mode:** start with equal amplitude and opposite sign; measure $f_2$.
4. **Coupling sweep:** change $R_c$ and plot the mode splitting ($f_2 - f_1$) against $R/R_c$.
 
### 7.6 Results
| $R_c$ | $\kappa/\omega_0^2$ | $f_1$ theory | $f_2$ theory | $f_1$ measured | $f_2$ measured | $f_\text{beat}$ measured |
|-----|-------|-----------|-----------|-------------|-------------|-----------------|
| 200 kΩ | 0.05 | 1.59 kHz | _calc_ | _fill in_ | _fill in_ | _fill in_ |
| 100 kΩ | 0.10 | 1.59 kHz | 1.74 kHz | _fill in_ | _fill in_ | _fill in_ |
| 50 kΩ | 0.20 | 1.59 kHz | _calc_ | _fill in_ | _fill in_ | _fill in_ |
 
Waveform screenshots: `images/cho_beats.png`, `images/cho_normal_modes.png`
 
### 7.7 Observations
- Stronger coupling (smaller $R_c$) pushes the two normal-mode frequencies further apart and speeds up the beating.
- Weak coupling gives slow, clear energy exchange, the electrical version of two pendulums linked by a spring.
 
---
 
## 8. Comparison of All Four Cases
 
| Feature | SHO | DHO | FHO | CHO |
|---------|-----|-----|-----|-----|
| Energy loss | None | Yes ($R_q$) | Yes ($R_q$) | Optional |
| External input | No | No | Yes ($R_f$) | No |
| Number of loops | 1 | 1 | 1 | 2 |
| Key parameter | $f_0$ | $\zeta$, $Q$ | Resonance curve | $\kappa$, normal modes |
| Key phenomenon | Sustained oscillation | Decay | Resonance | Beats, mode splitting |
| Added component | none | $R_q$ | $R_f$ + generator | $R_c$ |
 
---
 
## 9. Practical Issues and Fixes
 
| Problem | Cause | Fix |
|---------|-------|-----|
| Amplitude slowly grows or decays in SHO | Offset, finite GBW, tolerances | Use a large $R_q$ (for example 1 MΩ) for slight decay, or add a diode / JFET amplitude limiter |
| Output saturates at the rails | DC offset integrating up | Add a large resistor across each integrator capacitor; trim offset |
| Measured $f_0$ off from theory | Component tolerance | Use 1% resistors, film or NP0 capacitors; measure actual values |
| Oscillation distorted | Op-amp slew-rate limits at high amplitude | Reduce amplitude or use faster op-amps |
| Mismatch between coupled loops | Different $R$ or $C$ in each loop | Match components, use matched pairs, verify $f_0$ of each loop separately |
| Noisy output | Supply ripple, long wires | Decouple supplies with 100 nF caps at each op-amp, keep leads short |
 
---
 
## 10. Simulation and Usage
1. Open the schematics in `simulation/` with LTspice.
2. **SHO / DHO / CHO:** run a transient analysis (for example 0 to 20 ms), with the initial condition set on the integrator capacitor (`.ic V(x)=1`).
3. **FHO:** run an AC sweep (`.ac dec 100 100 20k`) for the resonance curve, or a transient run with a sine source for the switch-on transient.
4. Probe position, velocity and drive nodes together to see phase relationships.
5. Change $R$, $C$, $R_q$, $R_f$ or $R_c$ and compare against the formulas in this README.
 
For hardware: build on a breadboard or perfboard, power with ±12 V, trim the offset, then apply the initial condition and observe on the oscilloscope.
 
---
 
## 11. Repository Structure
```
├── 1_SHO/
│   ├── schematic/
│   └── simulation/
├── 2_DHO/
│   ├── schematic/
│   └── simulation/
├── 3_FHO/
│   ├── schematic/
│   └── simulation/
├── 4_CHO/
│   ├── schematic/
│   └── simulation/
├── images/              # Waveforms, phase portraits, photos of the build
├── data/                # Measured values (CSV)
├── LICENSE
└── README.md
```
 
---
 
## 12. Applications
- Teaching vibrations, resonance and normal modes in physics and engineering labs
- Demonstrating analog computing and state-variable design
- Modeling mass-spring-damper systems and RLC resonators
- Basis for active filters (state-variable filter) and function generators
- Intuition for coupled systems: molecular vibrations, coupled pendulums, mechanical structures
 
---
 
## 13. Conclusion
The same mathematics governs a mass on a spring and an op-amp circuit. The SHO shows sustained oscillation, the DHO shows how a single resistor sets the decay and $Q$, the FHO shows resonance and the phase shift through it, and the CHO shows how coupling splits one frequency into two normal modes and produces beats. Comparing simulation and bench measurements with theory shows where the ideal equations hold and where real components change the behavior.
 
---
 
## 14. References
- Horowitz, P. and Hill, W., *The Art of Electronics*, Cambridge University Press
- French, A. P., *Vibrations and Waves*, MIT Introductory Physics Series
- Sedra, A. and Smith, K., *Microelectronic Circuits*, Oxford University Press
- LTspice documentation, Analog Devices
 
---
 
## 15. License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
 
---
 
## 16. Author
**Souvik Chakraborty**
Solo project: design, simulation, build, measurement and documentation.
 
