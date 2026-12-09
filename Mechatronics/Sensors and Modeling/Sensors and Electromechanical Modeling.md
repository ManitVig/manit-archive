---
title: Sensors and Electromechanical Modeling
parent: Mechatronics
nav_order: 3
---
# Unit 3 — Sensors, Measurement and Electromechanical Modeling

> **Learning path:** begin with measurement language and errors; learn the operating principles of the sensors in the class material; then connect physical laws to dynamic models. Professor’s *Unit 3.pdf* is primary. Textbooks supplement modeling and topics not developed fully in the lecture.

## 1. Measurement chain and transduction

A **measurand** is the physical quantity intended to be measured. A sensor responds to it; a transducer converts energy or information into a signal; conditioning and calibration make the signal interpretable. For example, force deforms a load-cell beam, strain changes a gauge’s resistance, a bridge converts resistance change to voltage, and calibration relates voltage to force. Every stage can add error, noise, delay or drift.

Measurement is not exact knowledge of the true value. State units, range, calibration conditions, uncertainty and environmental limits. A sensor that measures displacement may also respond undesirably to temperature, vibration or supply variation (cross-sensitivity).

## 2. Static performance terminology

- **Range:** lower and upper input limits, e.g. 0–50 kN. **Span** is upper minus lower limit (50 kN here).
- **Error:** $e=x_m-x_t$, measured minus true. Positive means indication is high. A reading of 25°C for a true 24°C gives +1°C.
- **Accuracy:** closeness to true value, normally specified as a maximum error under stated conditions. A specification ±0.5% full span for a 0–200°C instrument means ±1°C (not ±0.5% of the current reading).
- **Sensitivity:** change in output per unit input, locally $S=dy/dx$ or over an interval $\Delta y/\Delta x$. Units are essential (e.g., mV/N).
- **Hysteresis:** different output at the same input depending on whether input approached from above or below; report maximum loop separation under a stated convention.
- **Non-linearity:** maximum departure from a stated reference straight line. Reference may be end-point, best-fit or zero-based; values differ, so state method and percent basis.
- **Repeatability:** closeness of repeated readings under the same method, instrument, operator and conditions. **Reproducibility** tests agreement when specified conditions such as operators, instruments or laboratories vary.
- **Dead band/dead space:** input interval over which output does not change. **Dead time:** delay before output begins responding after input change.
- **Resolution:** smallest input change that produces a detectable output change. Digital display resolution is not the same as accuracy.
- **Drift:** output changes over time for constant input, often due to temperature, aging or electronics.

**Full-span example:** a 0–50 kN load cell reads 12.4 kN when true load is 12.0 kN. Error = +0.4 kN. If accuracy is ±0.5% of full span, bound = $0.005(50)=0.25$ kN; the observed error exceeds that bound under the specification’s test conditions. Do not conflate a single error with an accuracy specification.

## 3. Dynamic response

A static calibration describes steady input-output relation. A dynamic sensor may lag, overshoot or filter changing input. For a first-order sensor, $\tau\dot y+y=Kx$, where $K$ is static sensitivity and $\tau$ is time constant. For a step from 0 to $X$, $y(t)=KX(1-e^{-t/\tau})$. At $t=\tau$, output reaches about 63.2% of its final change; after roughly $5\tau$, it is near 99.3%. A sensor’s bandwidth summarizes how rapidly it can track variations. Sensor time constant should be small compared with the event timescale being measured.

For a sinusoidal input, dynamic gain and phase shift depend on frequency. A temperature probe can be accurate after equilibrium yet fail to report a brief temperature spike. Mounting, thermal mass, sampling and filtering all affect the measurement chain.

## 4. Position, proximity and speed sensors

### 4.1 Inductive proximity sensor

A high-frequency oscillator energizes a coil and creates an alternating magnetic field. A nearby conductive target develops eddy currents, which draw energy from the field and change oscillator amplitude/Q. Detection circuitry recognizes the change and switches the output. It is contactless, fast and robust against dust/oil, but principally detects metal and sensing range depends on target alloy, size, orientation and mounting. Use for metal-part presence, gear teeth and limit detection.

### 4.2 Capacitive proximity sensor

The sensing electrode and its environment form a capacitor. A target changes effective capacitance through permittivity, geometry or field distribution; electronics detect the change. It can detect nonmetals, powders and liquids, sometimes through nonmetallic walls. Approximate parallel plate model: $C=\varepsilon A/d$. Fringing fields make actual proximity geometry more complex. Humidity, deposits and nearby objects can cause drift/false detection; adjust sensitivity and validate at installation.

### 4.3 Potentiometer

A wiper slides on a resistive track. For an ideal uniform linear track excited by $V_s$, wiper position fraction $\alpha$ gives $V_o≈\alpha V_s$. A rotary potentiometer similarly maps shaft angle to output over its electrical travel. It is inexpensive and simple, but contact wear, loading, track nonuniformity, backlash and wiper noise limit life/precision. Avoid applying excessive mechanical force to the wiper.

### 4.4 LVDT

A linear variable differential transformer has an AC-excited primary and two secondary windings arranged symmetrically, with a movable ferromagnetic core. At the center/null, induced secondary voltages are ideally equal; the differential output is $E_o=E_{s1}-E_{s2}$. Moving the core increases one coupling and reduces the other. Near null, magnitude indicates displacement and phase relative to excitation indicates direction. Demodulation/conditioning yields a signed DC output. LVDTs offer contactless friction-free measurement and good resolution, but require AC excitation, demodulation, alignment and a calibrated range.

```text
 AC excitation → [Primary coil]
                 [Secondary 1] — movable magnetic core — [Secondary 2]
                       └──── differential: Es1 − Es2 ────┘ → conditioner
```

### 4.5 Optical encoders

An incremental encoder uses a slotted/marked disk and optical source-detector pair to generate pulses as the shaft turns. Counting pulses from a known reference gives relative angle; pulse frequency gives speed. Direction requires two channels offset by 90° electrical (quadrature): which channel leads indicates direction. An index pulse may mark once-per-revolution reference. If a 600-line encoder is decoded at four edges per line, there are 2400 counts/rev and each count is $360/2400=0.15°$. Counting 1500 decoded edges from zero gives $225°$ modulo a revolution. Always specify whether “PPR” means lines, pulses or decoded counts.

An absolute encoder assigns a unique code to each angular position and retains position information after power loss (within its design). With $n$ tracks it can represent $2^n$ positions; 12 tracks yield 4096 codes/rev. Gray coding changes one bit between adjacent positions, reducing ambiguity if tracks switch at slightly different instants. Incremental encoders are simpler; absolute devices provide direct coded position but may cost more.

## 5. Force and strain measurement

Normal strain is $\epsilon=\Delta L/L$. For a uniform conductor, $R=\rho L/A$. Stretching changes length and cross-sectional area; the fractional resistance change is related to strain by gauge factor $GF=(\Delta R/R)/\epsilon$. Thus $\Delta R/R=GF\epsilon$. If $GF=2$ and strain is $500\,\mu\epsilon=500×10^{-6}$, then $\Delta R/R=0.001=0.1\%$. For a 120 Ω gauge, $\Delta R=0.12$ Ω.

A Wheatstone bridge converts small resistance changes into differential voltage. A quarter bridge uses one active gauge; half/full bridge arrangements use additional active gauges to increase sensitivity and/or compensate temperature and bending effects. Strain gauges must be bonded with correct orientation, surface preparation and protection. A load cell uses a deliberately elastic element; applied load produces repeatable strain within its rated range. Four gauges commonly occupy tension/compression regions in a bridge for higher signal and temperature compensation. Overload, creep, hysteresis, eccentric loading and temperature can compromise accuracy.

## 6. Temperature measurement: thermocouple

Two dissimilar conductors joined at two junctions generate a thermoelectric electromotive force when the junction temperatures differ: the **Seebeck effect**. Equal junction temperatures give approximately zero net thermocouple emf. One junction is the measurement junction; the other is the reference/cold junction. In the lecture’s simplified calibration with reference held at 0°C, $E=at+bt^2$, where coefficients depend on metal pair and valid temperature interval. In practice, standardized nonlinear tables/polynomials and cold-junction compensation are used.

**Example:** for a calibrated pair, suppose $E=0.040t+0.00001t^2$ mV over its specified range. At $t=100$°C, $E=4.0+0.1=4.1$ mV. Coefficients here illustrate calculation only; use the actual thermocouple type’s calibration, not these sample values. Type J, K, T and others differ in materials, sensitivity, temperature range and atmosphere suitability. Thermocouples are rugged and broad-range but produce small signals and need reference-junction compensation.

## 7. From physical laws to system models

A model is a mathematical approximation that predicts behavior for a defined purpose and operating range. Modeling starts with boundaries, assumptions, variables, constitutive laws and conservation laws. A rigid-body translational system obeys $\sum F=m\ddot x$; rotation obeys $\sum\tau=J\ddot\theta$. A linear mass-spring-damper with applied force is $m\ddot x+c\dot x+kx=F(t)$, where $m$ is mass, $c$ viscous damping and $k$ stiffness.

For constant force at static equilibrium, velocity and acceleration are zero, so $kx=F$ and $x=F/k$. With $F=10$ N and $k=200$ N/m, $x=0.05$ m. For $m=2$ kg, $k=200$ N/m, undamped natural frequency is $\omega_n=\sqrt{k/m}=10$ rad/s (about 1.59 Hz). Damping ratio is $\zeta=c/(2\sqrt{mk})$. Resonance and flexible modes matter when excitation approaches natural frequencies; a rigid-body model alone then fails.

Electrical elements: resistor $v=Ri$, inductor $v=L\,di/dt$, capacitor $i=C\,dv/dt$. Magnetic circuit analogy: magnetomotive force $Ni$, flux $\Phi$, reluctance $\mathcal R$, with $\Phi≈Ni/\mathcal R$ for a linearized circuit; saturation makes permeability and reluctance nonlinear. Electromechanical systems couple domains: a motor converts electrical input into torque/speed while back emf couples speed back to voltage/current.

Micro/nanotechnology miniaturizes sensors and actuators. Scaling changes relative importance of inertia, surface forces, friction, heat transfer, fabrication tolerances and fluid effects; familiar macroscale assumptions may not scale directly. Electromagnetic/electrostatic micro-actuators need careful treatment of forces and stability. Earnshaw’s theorem limits stable static levitation using only inverse-square electrostatic or magnetostatic interactions under its assumptions; feedback or other physical effects can alter the problem.

## 8. Model development and validation

1. State purpose: sizing, controller design, prediction or diagnosis.
2. Draw energy/signal paths and choose state/input/output variables.
3. Apply force/torque/charge/flux conservation and element laws.
4. State assumptions (linear, rigid, lumped, small deflection, constant parameters).
5. Check units, limiting cases, signs and energy plausibility.
6. Estimate parameters from geometry/material data or experiments.
7. Compare predictions with measured data; quantify residuals and refine only as needed.

**Review:** distinguish sensitivity from resolution; explain why an accurate static sensor can be poor for fast transients; derive encoder angular resolution; calculate strain-gauge resistance change; explain why a spring-mass model needs damping to describe settling.

**Source trail:** Professor’s *Unit 3.pdf* is primary for performance terms, inductive/capacitive proximity, potentiometer, strain gauge/load cell, LVDT, encoders and thermocouple. The original 14 lecture pages are exported in the adjacent `Attachments` folder. Supplementary: Bolton; Alciatore & Histand, 5th ed.

### Professor’s Unit 3 slides (original figures)

![Unit 3 class slide 1](Attachments/Unit3-p1.jpg) ![Unit 3 class slide 2](Attachments/Unit3-p2.jpg) ![Unit 3 class slide 3](Attachments/Unit3-p3.jpg) ![Unit 3 class slide 4](Attachments/Unit3-p4.jpg) ![Unit 3 class slide 5](Attachments/Unit3-p5.jpg) ![Unit 3 class slide 6](Attachments/Unit3-p6.jpg) ![Unit 3 class slide 7](Attachments/Unit3-p7.jpg) ![Unit 3 class slide 8](Attachments/Unit3-p8.jpg) ![Unit 3 class slide 9](Attachments/Unit3-p9.jpg) ![Unit 3 class slide 10](Attachments/Unit3-p10.jpg) ![Unit 3 class slide 11](Attachments/Unit3-p11.jpg) ![Unit 3 class slide 12](Attachments/Unit3-p12.jpg) ![Unit 3 class slide 13](Attachments/Unit3-p13.jpg) ![Unit 3 class slide 14](Attachments/Unit3-p14.jpg)