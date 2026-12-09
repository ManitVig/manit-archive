---
title: Optimization, Simulation and Real-Time Control
parent: Mechatronics
nav_order: 6
---
# Unit 6 — Design Optimization, Simulation and Real-Time Control

> **Learning path:** formulate a design problem before selecting an algorithm; apply the workflow to induction-motor design; understand parameter identification and simulation; then connect real-time hardware, networks, embedded controllers and PLCs. The supplied PE317 outline defines this unit. Professor PDFs available here cover earlier units, so the named books are used as secondary references for topics without a dedicated lecture handout; instructor-specific design procedures should be checked against class notes.

## 1. Parametric optimization: formulate first

Optimization chooses design variables $\mathbf{x}=(x_1,\ldots,x_n)$ to minimize or maximize an objective while satisfying constraints. A general minimization problem is

$$\min_{\mathbf{x}} J(\mathbf{x})\quad\text{subject to }g_i(\mathbf{x})\le0,\;h_j(\mathbf{x})=0,\;\mathbf{x}_{min}\le\mathbf{x}\le\mathbf{x}_{max}.$$

Variables are controllable design choices (dimensions, turns, material, controller gains); parameters are fixed inputs (supply, ambient temperature, required load); outputs are predicted results. The **objective function** expresses what “best” means: cost, mass, energy loss, settling time or a weighted combination. **Constraints** are mandatory limits: stress, temperature rise, current, size, safety, performance and manufacturability. A feasible design satisfies all constraints; an optimum is best only for the specified model, objective and feasible set.

**Simple example:** choose a rectangular beam thickness $t$ to minimize material cost $J=ct$ subject to bending stress $\sigma=K/t^2\le100$ MPa and $1\le t\le10$ mm. The stress condition imposes a minimum feasible thickness; because cost rises with thickness, the optimum occurs at the smallest thickness satisfying the constraint. Numerical constants must use consistent units. This illustrates why optimization is not “make every variable as small as possible.”

### 1.1 Constraints, scaling and trade-offs

Equality constraints describe required relationships; inequality constraints set limits. Bound constraints define allowed variable ranges. Discrete choices (motor type, pole count, material grade) make the search mixed/discrete. Some constraints are active at the optimum; others have slack. Normalize variables/objectives where scales differ dramatically, and use engineering units consistently. If objectives conflict, a weighted sum can conceal priorities; a Pareto frontier displays designs where no objective can improve without worsening another.

## 2. Optimization methods and selection

- **Analytical calculus:** set derivatives to zero for smooth unconstrained scalar objectives; inspect boundaries and second-order behavior. Simple and interpretable, but rarely sufficient for complex constrained designs.
- **Enumeration/grid search:** evaluate a finite set of discrete alternatives. Transparent but grows combinatorially with dimension.
- **Gradient-based methods:** use derivatives for smooth problems; efficient for large continuous problems, generally find local optima and require good scaling/initialization.
- **Linear/quadratic programming:** exploit linear constraints/objectives or quadratic structures.
- **Derivative-free methods:** pattern search, simplex-style or evolutionary methods handle noisy, discontinuous or black-box models, but can require many costly evaluations and do not guarantee a global optimum.
- **Multiobjective/Pareto methods:** preserve explicit trade-offs instead of forcing arbitrary weights.

Choose based on variable type/dimension, continuity, differentiability, noise, constraint structure, evaluation cost, need for global exploration, available gradients and validation requirements. A practical workflow: define requirements → formulate variables/objectives/constraints → check units and feasible region → create/verify model → select solver → inspect convergence and sensitivity → validate candidate independently → document assumptions and margin. Algorithm output is not proof of a physically valid design.

## 3. Classical induction-motor design as an optimization problem

An induction motor is constrained electromagnetic, thermal, mechanical and manufacturing co-design. Inputs include rated output, voltage/frequency, phase, speed/pole count, duty, enclosure, cooling, environment and standards. Design choices may include stator/rotor dimensions, air gap, slots, winding turns/conductor area, materials, cooling path and rotor geometry. Performance outputs include efficiency, power factor, starting torque/current, slip, temperature rise, noise, vibration, mass and cost.

A generic objective could minimize lifecycle cost or losses, subject to rated torque/speed, current and temperature limits, insulation, mechanical strength, manufacturable slot fill and supply constraints. No universal optimum exists: a high-efficiency continuous-duty motor differs from a low-cost intermittent motor. Electromagnetic loading and dimensions affect torque capability; winding resistance and flux influence losses/heating; cooling and enclosure affect thermal limits; starting behavior can conflict with low current and high efficiency.

**Classical workflow:** (1) translate specification into rated conditions and duty; (2) select poles/synchronous speed and preliminary dimensions; (3) estimate magnetic/electric loading and winding; (4) analyze equivalent-circuit/performance and losses; (5) check starting, torque-speed behavior and power factor; (6) compute thermal rise/cooling and mechanical stresses; (7) adjust variables and constraints/optimization; (8) validate with refined simulation, standards checks and prototype/test data. Use the exact design equations taught by the instructor and textbook conventions; this chapter explains the optimization framing rather than prescribing a single formula set.

## 4. Parameter identification and neural networks

A model has parameters (mass, damping, stiffness, motor resistance, friction, gains) that may be unknown. **Identification** estimates them from input-output observations. Apply an informative input, measure response, select a model structure, define an error/cost (e.g. sum of squared residuals), estimate parameters, then validate on independent data. Parameters may be unidentifiable if the experiment does not excite the relevant dynamics; noise, bias and sensor delay can distort estimates.

Neural networks can approximate nonlinear input-output maps or dynamic systems and may support parameter identification. A dynamic network can use current/past inputs and outputs as features; training minimizes a loss, but generalization requires representative data across operating conditions. Split training/validation/test data, normalize features, prevent leakage, inspect residuals and compare against physical baselines. Networks can extrapolate poorly and may fit sensor artifacts rather than physics; enforce physical constraints or retain a physics-based model where safety/interpretability matters.

**Illustration:** a mass-spring-damper receives known force $F(t)$ and measured displacement $x(t)$. Estimate $m,c,k$ by minimizing $J=\sum_t[F(t)-m\ddot x(t)-c\dot x(t)-kx(t)]^2$. Numerical differentiation amplifies noise, so filtering/state-space methods may be preferable. A neural network can learn residual nonlinear friction, but requires data and independent validation.

## 5. Computer modeling and simulation

A model represents the plant/controller using algebraic equations, differential equations, logic or data-driven relations. Simulation numerically predicts responses for specified inputs and initial conditions. Continuous-time systems may be integrated with fixed/adaptive time-step solvers; discrete control introduces sampling and hold behavior. Smaller steps improve resolution but cost computation; large steps can miss fast dynamics or destabilize numerical integration.

**Reliable simulation workflow:** define scope and assumptions → derive equations → estimate parameters → verify units/limits → choose solver and tolerances → simulate nominal, boundary and fault scenarios → check conservation/physical plausibility → compare with experiment → refine and document. Verification asks whether equations/code were implemented correctly; validation asks whether the model represents the real system sufficiently for intended use. A visually plausible curve is not validation.

For a first-order system $\tau\dot y+y=Ku$, explicit Euler gives $y_{k+1}=y_k+(T_s/\tau)(Ku_k-y_k)$. If step size is too large relative to $\tau$, numerical behavior can be inaccurate or unstable. Simulation should include sensor dynamics, saturation, actuator limits, delays, quantization and disturbances when they affect the question being studied.

## 6. Real-time computers, embedded control and PLCs

A real-time system must produce a correct result **within a deadline**; late computation can be incorrect even if numerically accurate. A sampled controller reads sensors, computes, then updates outputs every sample interval $T_s$, with sampling frequency $f_s=1/T_s$. For $T_s=1$ ms, $f_s=1000$ Hz. A 20 Hz oscillation has 50 samples per cycle at that rate, but sample count alone does not guarantee stable control: computation delay, jitter, filtering, actuator bandwidth and control design matter.

Real-time implementation includes ADC/sample-and-hold, task scheduling, execution time, interrupts, timers, memory, watchdogs, output update and fault handling. Worst-case execution time must fit the deadline with margin. **Latency** is elapsed time from event to response; **jitter** is variation in timing. Deterministic scheduling and bounded communication are important for control. Use anti-alias filters, adequate sensor bandwidth, appropriate sampling, and account for zero-order hold and delay in stability analysis.

Embedded computers/MCUs suit dedicated control with integrated I/O and tight resource budgets. PLCs suit industrial logic, I/O and maintainability in harsh environments; scan time and specialized high-speed modules matter. Industrial PCs offer greater computing flexibility but require careful real-time/robustness architecture. The appropriate choice depends on timing, safety, environment, lifecycle, interfaces and maintainability—not simply processing speed.

## 7. Communications and computer networks

Networks connect sensors, drives, controllers, HMIs and supervisory systems. A protocol specifies framing, addressing, error detection and exchange rules; examples appearing in industrial practice include fieldbus, CAN-based networks, Modbus and industrial Ethernet variants. Selection considers deterministic timing, bandwidth, distance, noise immunity, topology, interoperability, safety/security, diagnostics and ecosystem support.

Networked control introduces sampling and transport delay, jitter, packet loss, out-of-order data and clock synchronization issues. Buffering can smooth jitter but adds latency. Define what happens on communication loss: hold last value, controlled stop, safe torque off or alternate local control, according to hazard analysis. Separate time-critical control from noncritical monitoring where appropriate; use watchdogs, sequence counters and plausibility checks.

## 8. Control implementation and verification

An embedded control loop typically follows: acquire inputs → validate/scale/calibrate → estimate state if needed → compute control law → apply limits/interlocks → update outputs → log/communicate → check faults. The continuous-time design must be discretized carefully; saturation can cause integrator windup, quantization affects small signals, and timing delays reduce stability margins. Test normal operation, boundaries, sensor faults, actuator faults, startup/shutdown, communication loss and power restoration.

PLCs and embedded controllers may both implement logic/control. Use safety-rated controllers and independent protective circuits where risk requires; ordinary application software is not automatically a safety function. Maintain traceability between requirements, code, simulation, tests and operating procedures.

## 9. Integrated worked example: sampled position control

Suppose a motorized axis is measured by an encoder and commanded every 1 ms ($f_s=1$ kHz). The controller compares target and measured position, computes a drive command, limits it to current/voltage constraints, and updates PWM. The model should include motor electrical time constant, load inertia, friction, encoder quantization, sampling, computation delay and saturation. Simulation first explores gains and disturbances; hardware tests then verify response and safety. If networked sensing adds 4 ms variable delay, that delay is not negligible merely because the nominal sample rate is high; closed-loop stability and deadline behavior must be re-evaluated.

## 10. Review checklist

- Can you formulate variables, objective and constraints for a design task?
- Why can an optimizer return a mathematically optimal but unusable design?
- How do local gradient methods differ from derivative-free global-search heuristics?
- Explain how motor efficiency, starting torque and temperature create trade-offs.
- Distinguish model verification, validation and parameter identification.
- Calculate sample rate from interval and explain why Nyquist alone is not a control-design rule.
- Define latency, jitter and deadline; state a safe response to lost communications.
- Describe why neural-network identification needs independent validation.

**Source trail:** supplied PE317 course outline lists parametric optimization, method selection, classical induction-motor design, neural-network parameter identification, modeling/simulation, real-time computers, networks, embedded computers and PLC control. No dedicated professor lecture handout for these topics was present among the supplied PDFs. Supplementary: Bolton; Alciatore & Histand, 5th ed.; follow the instructor’s specific motor-design equations and terminology when provided.