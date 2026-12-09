---
title: Actuators and Mechanical Mechanisms
parent: Mechatronics
nav_order: 4
---
# Unit 4 — Actuators, Fluid Power and Mechanical Mechanisms

> **Learning path:** an actuator creates effort and motion; mechanisms transmit and transform it. This chapter builds from energy conversion to motor/fluid actuator families and mechanical transmissions. Professor-supplied *Mechanical Actuators.pdf* and *Electromechanical Actuators.pdf* are primary; textbook explanations supplement where the slide decks are image-based or brief.

## 1. Actuator fundamentals and selection

An actuator converts energy and a command into controlled force, torque or motion. Its chain is often controller → power stage/valve → actuator → transmission → load. The **command signal** is not the energy source: a small electrical control signal may regulate a large electrical, hydraulic or pneumatic power flow. Distinguish actuator from drive (power electronics) and mechanism (motion/force transmission).

Selection begins with required force/torque, stroke/angle, speed, acceleration, duty cycle, precision, bandwidth and load inertia. Also check supply, efficiency, heat, noise, environment, maintenance, safety, controllability and fail-safe state. Peak torque is not continuous torque; thermal limits and duty matter.

## 2. Electromechanical actuators

### 2.1 DC motor fundamentals

A current-carrying conductor in a magnetic field experiences Lorentz force; conductors around a rotor create torque. For a DC motor, idealized torque and back emf are $\tau=k_tI_a$ and $E_b=k_e\omega$. The armature circuit is $V_a=R_aI_a+L_a\,dI_a/dt+E_b$. Back emf opposes applied voltage and increases with speed, naturally limiting current. In consistent SI units, $k_t$ and $k_e$ have equal numerical values under ideal conventions, but verify units and motor specifications.

At steady state, $I_a=(V_a-k_e\omega)/R_a$. If $k_t=0.08$ N·m/A and $I_a=3$ A, ideal developed torque is 0.24 N·m. If $V_a=12$ V, $R_a=2$ Ω, $k_e=0.08$ V·s/rad and $\omega=100$ rad/s, then $I=(12-8)/2=2$ A and torque 0.16 N·m. Mechanical output power is $P=\tau\omega$; copper loss is $I^2R$. Actual delivered torque is lower after friction, iron and drive losses.

Brushed motors commutate armature current mechanically via commutator/brushes: simple drive, but brush wear and electrical noise. Brushless DC motors use electronic commutation and rotor-position/estimation; they offer long life and good speed control but need an electronic drive. Permanent-magnet DC motors use fixed field; wound-field types include separately excited, shunt, series and compound arrangements, each with different torque-speed characteristics. Laminated cores reduce eddy-current loss; coreless rotor designs reduce inertia for rapid response.

### 2.2 AC motors and induction motor basics

A polyphase stator creates a rotating magnetic field. Synchronous speed is $n_s=120f/P$ rpm, where $f$ is supply frequency and $P$ is number of poles. An induction rotor must have relative speed (slip) to induce rotor current and torque: $s=(n_s-n_r)/n_s$. At 50 Hz and 4 poles, $n_s=1500$ rpm. If rotor speed is 1440 rpm, $s=(1500-1440)/1500=0.04=4\%$. A variable-frequency drive changes frequency and voltage to regulate speed, subject to motor and drive limits.

Three-phase induction motors are self-starting in many configurations; single-phase motors need auxiliary starting arrangements because a single-phase field alone does not produce the same starting torque. A synchronous motor runs locked to field speed in steady synchronism; excitation affects power factor in appropriate designs. Motor choice depends on speed range, starting torque, efficiency, control, supply and duty.

### 2.3 Stepper motors

Stepper motors convert a sequence of phase excitations into discrete angular steps. Variable-reluctance motors align a toothed rotor to minimize magnetic reluctance; permanent-magnet designs use a magnetized rotor; hybrid designs combine features. Reversing phase sequence reverses direction. For $N_s$ full steps/revolution, step angle is $\theta_s=360°/N_s$. A 200-step/rev motor has 1.8° full steps; microstepping subdivides commanded current phases but does not guarantee proportional absolute accuracy under load.

Open-loop stepper positioning assumes commanded steps are completed; excess load/acceleration can cause missed steps and lost position. Holding torque exists while energized, with heating implications. Steppers are useful for moderate-speed positioning and simple control, but servo/encoder feedback may be required when load or reliability demands confirmation.

## 3. Smart-material actuators

- **Piezoelectric:** electric field causes strain (inverse piezoelectric effect); high force, fast response and fine resolution but small stroke. Stack/flexure amplification trades force for displacement. Used in precision positioning and ultrasonic motors.
- **Ultrasonic traveling-wave motor:** piezo elements excite traveling vibration in a stator; friction transfers motion to a rotor. Can provide low-speed, high-torque operation without conventional electromagnetic drive.
- **Magnetostrictive:** magnetic field changes dimensions of materials such as Terfenol-D; fast/high-force response but small strain, magnetic bias/coil and thermal considerations.
- **Shape-memory alloy (SMA):** material such as NiTi changes phase and recovers a trained shape when heated. Compact/high force but thermal response is slow, hysteretic and energy-intensive; cooling limits cycle rate.
- **Ionic polymer-metal composite (IPMC):** applied voltage moves ions/water within a polymer, producing bending; compliant motion is attractive in research/soft robotics, with force, dehydration and voltage constraints.

## 4. Fluid power actuators

Fluid-power systems transmit power through pressure and flow. Hydraulic systems use liquid, typically achieve high force and stiffness, and require pumps, reservoirs, valves, seals and leakage management. Pneumatic systems use compressed gas, are often clean and fast, but compressibility yields compliance and makes precise positioning harder. Both require careful pressure rating, energy isolation and safe maintenance.

For an ideal cylinder, force $F=PA$ (extend side) where $P$ is pressure and $A$ piston area. With $P=5$ MPa and $A=4×10^{-4}$ m², $F=2000$ N, ignoring friction/back pressure. On the rod side, effective annular area is $A_p-A_{rod}$, so retract force differs. Flow controls speed: ideal piston speed $v=Q/A$. A 4 L/min flow through area $4×10^{-4}$ m² gives $v≈0.167$ m/s.

Cylinder types include single-acting (pressure one direction, spring/load return), double-acting, double-rod, rodless and ram. Rotary outputs use hydraulic/pneumatic motors or rack-and-pinion arrangements. Pumps include gear, vane and axial-piston types; a swash plate changes piston displacement in variable axial-piston designs. Compressors may be positive-displacement, centrifugal or axial-flow types.

Directional valves route flow; 3-way valves serve single-acting circuits, 4-way valves commonly control double-acting actuators. Solenoid actuation enables electrical commands; pilot pressure may amplify switching. Pressure-relief valves limit overpressure; regulators/compensators control pressure or flow. “Loading valve” and differential-pressure regulation are circuit functions whose implementation depends on the specific schematic—read symbols and port states rather than infer physical appearance from the name. ISO/ANSI symbols describe functional connections and states.

## 5. Mechanisms and motion transmission

A **link** is a relatively rigid body; a **joint** constrains relative motion. Connected links form a kinematic chain; grounding one link produces a mechanism. Degrees of freedom count independent coordinates required to define configuration. Mechanisms transform motion, force, speed and direction; ideal power is conserved, so increased output torque usually means reduced speed (real mechanisms lose power to friction/deformation).

### 5.1 Four-bar and slider-crank mechanisms

A planar four-bar has four links connected by revolute joints. Depending on link lengths and which link is fixed, it may act as crank-rocker, double-crank or double-rocker. Grashof’s condition for a simple planar four-bar ($s+l\le p+q$, shortest $s$, longest $l$) indicates at least one link can make full rotation under ideal geometry; equality is a change-point case. Link selection and assembly branch determine the actual motion.

Slider-crank converts rotary motion to reciprocating translation (or vice versa), as in piston engines and pumps. Connecting-rod length relative to crank radius affects non-sinusoidal piston motion and side force. Quick-return mechanisms produce unequal forward and return times, useful where the working stroke is slower than the idle return.

### 5.2 Cams and followers

A cam’s profile imposes a prescribed follower displacement versus input angle. Motion comprises **rise**, **dwell** and **return**. Followers may be knife-edge, roller or flat-faced; cams may be disk/plate, grooved, barrel or end types. Motion laws include constant velocity, constant acceleration/deceleration and simple harmonic motion. Abrupt acceleration changes create shock; jerk (rate of acceleration change) also matters at speed. Cam design checks pressure angle, contact stress, lubrication, follower preload and manufacturing.

### 5.3 Gears and gear trains

For ideal external gears, angular speeds have opposite signs and $\omega_1/\omega_2=-N_2/N_1$ (where gear 1 drives gear 2). A 20-tooth driver engaging a 60-tooth gear gives $\omega_2=-\omega_1/3$: output turns at one-third speed in reverse; ideal torque magnitude triples. Spur gears are simple; helical gears run smoother but create axial thrust; double-helical balances thrust; bevel gears connect intersecting axes; rack-and-pinion converts rotation to translation.

Idler gears change direction/center spacing but do not alter magnitude of a simple overall ratio. Compound trains multiply stage ratios. Epicyclic/planetary trains have sun, planet gears, carrier and usually ring; one member fixed and another driven/output gives compact ratios. Use relative-motion or tabular methods and clearly specify which member is fixed.

### 5.4 Belts, chains, ratchets, clutches and brakes

Belts are simple and can absorb shock but may slip; chains provide positive engagement but need alignment/lubrication. For a belt with tight/slack tensions $T_1,T_2$ and speed $v$, transmitted power is $P=(T_1-T_2)v$. Ratchet-and-pawl allows indexed one-way motion. Clutches connect/disconnect rotating shafts: dog clutches engage positively at suitable speed alignment; friction plate/cone clutches transmit torque progressively; centrifugal clutches engage with speed. For a friction clutch, torque capacity scales with coefficient of friction, normal load, number of friction surfaces and effective radius. Common design assumptions include uniform pressure (new lining) and uniform wear (run-in lining).

Brakes dissipate kinetic energy as heat. Band brakes wrap a band around a drum; band tension ratio depends on wrap angle and friction and may be self-energizing depending rotation direction. Drum and disc brakes use friction surfaces; disc brakes dissipate heat effectively. Brake sizing includes stopping energy $E_k=\tfrac12J\omega^2$ (rotational) or $\tfrac12mv^2$ (translation), duty/cooling, torque, response and fail-safe requirements. A holding brake is not necessarily appropriate as a high-cycle dynamic brake.

## 6. Comparing actuator options: design example

A small positioning axis needs high precision and frequent direction reversals. A stepper may be simple and economical if torque margin is ample and missed-step risk acceptable. A servo motor with encoder provides feedback where load disturbances and certainty matter. A pneumatic cylinder is fast and simple for end-to-end motion but less suitable for smooth precise intermediate positioning without additional control. A piezo stage provides fine motion over a short stroke. Compare actual force-speed curves, inertia, duty, drive, sensor, environment and lifecycle cost—not only nominal peak force.

**Review:** calculate motor synchronous speed/slip; explain DC back emf; compare hydraulic and pneumatic compliance; sketch four-bar motions; calculate gear output speed/torque; distinguish clutch from brake.

**Source trail:** Professor-provided *Mechanical Actuators.pdf* and *Electromechanical Actuators.pdf* are primary references. Their original slide pages are exported as images in the adjacent `Attachments` folder because text extraction did not recover their figures. Supplementary: Bolton; Alciatore & Histand, 5th ed.

### Professor’s actuator slides (original figures)

The attachments retain the original slide pages for close inspection alongside the explanations above.

#### Mechanical Actuators.pdf (42 pages)

![Mechanical Actuators slide 1](Attachments/MechanicalActuators-p1.jpg) ![Mechanical Actuators slide 2](Attachments/MechanicalActuators-p2.jpg) ![Mechanical Actuators slide 3](Attachments/MechanicalActuators-p3.jpg) ![Mechanical Actuators slide 4](Attachments/MechanicalActuators-p4.jpg) ![Mechanical Actuators slide 5](Attachments/MechanicalActuators-p5.jpg) ![Mechanical Actuators slide 6](Attachments/MechanicalActuators-p6.jpg) ![Mechanical Actuators slide 7](Attachments/MechanicalActuators-p7.jpg) ![Mechanical Actuators slide 8](Attachments/MechanicalActuators-p8.jpg) ![Mechanical Actuators slide 9](Attachments/MechanicalActuators-p9.jpg) ![Mechanical Actuators slide 10](Attachments/MechanicalActuators-p10.jpg) ![Mechanical Actuators slide 11](Attachments/MechanicalActuators-p11.jpg) ![Mechanical Actuators slide 12](Attachments/MechanicalActuators-p12.jpg) ![Mechanical Actuators slide 13](Attachments/MechanicalActuators-p13.jpg) ![Mechanical Actuators slide 14](Attachments/MechanicalActuators-p14.jpg) ![Mechanical Actuators slide 15](Attachments/MechanicalActuators-p15.jpg) ![Mechanical Actuators slide 16](Attachments/MechanicalActuators-p16.jpg) ![Mechanical Actuators slide 17](Attachments/MechanicalActuators-p17.jpg) ![Mechanical Actuators slide 18](Attachments/MechanicalActuators-p18.jpg) ![Mechanical Actuators slide 19](Attachments/MechanicalActuators-p19.jpg) ![Mechanical Actuators slide 20](Attachments/MechanicalActuators-p20.jpg) ![Mechanical Actuators slide 21](Attachments/MechanicalActuators-p21.jpg) ![Mechanical Actuators slide 22](Attachments/MechanicalActuators-p22.jpg) ![Mechanical Actuators slide 23](Attachments/MechanicalActuators-p23.jpg) ![Mechanical Actuators slide 24](Attachments/MechanicalActuators-p24.jpg) ![Mechanical Actuators slide 25](Attachments/MechanicalActuators-p25.jpg) ![Mechanical Actuators slide 26](Attachments/MechanicalActuators-p26.jpg) ![Mechanical Actuators slide 27](Attachments/MechanicalActuators-p27.jpg) ![Mechanical Actuators slide 28](Attachments/MechanicalActuators-p28.jpg) ![Mechanical Actuators slide 29](Attachments/MechanicalActuators-p29.jpg) ![Mechanical Actuators slide 30](Attachments/MechanicalActuators-p30.jpg) ![Mechanical Actuators slide 31](Attachments/MechanicalActuators-p31.jpg) ![Mechanical Actuators slide 32](Attachments/MechanicalActuators-p32.jpg) ![Mechanical Actuators slide 33](Attachments/MechanicalActuators-p33.jpg) ![Mechanical Actuators slide 34](Attachments/MechanicalActuators-p34.jpg) ![Mechanical Actuators slide 35](Attachments/MechanicalActuators-p35.jpg) ![Mechanical Actuators slide 36](Attachments/MechanicalActuators-p36.jpg) ![Mechanical Actuators slide 37](Attachments/MechanicalActuators-p37.jpg) ![Mechanical Actuators slide 38](Attachments/MechanicalActuators-p38.jpg) ![Mechanical Actuators slide 39](Attachments/MechanicalActuators-p39.jpg) ![Mechanical Actuators slide 40](Attachments/MechanicalActuators-p40.jpg) ![Mechanical Actuators slide 41](Attachments/MechanicalActuators-p41.jpg) ![Mechanical Actuators slide 42](Attachments/MechanicalActuators-p42.jpg)

#### Electromechanical Actuators.pdf (21 pages)

![Electromechanical Actuators slide 1](Attachments/ElectromechanicalActuators-p1.jpg) ![Electromechanical Actuators slide 2](Attachments/ElectromechanicalActuators-p2.jpg) ![Electromechanical Actuators slide 3](Attachments/ElectromechanicalActuators-p3.jpg) ![Electromechanical Actuators slide 4](Attachments/ElectromechanicalActuators-p4.jpg) ![Electromechanical Actuators slide 5](Attachments/ElectromechanicalActuators-p5.jpg) ![Electromechanical Actuators slide 6](Attachments/ElectromechanicalActuators-p6.jpg) ![Electromechanical Actuators slide 7](Attachments/ElectromechanicalActuators-p7.jpg) ![Electromechanical Actuators slide 8](Attachments/ElectromechanicalActuators-p8.jpg) ![Electromechanical Actuators slide 9](Attachments/ElectromechanicalActuators-p9.jpg) ![Electromechanical Actuators slide 10](Attachments/ElectromechanicalActuators-p10.jpg) ![Electromechanical Actuators slide 11](Attachments/ElectromechanicalActuators-p11.jpg) ![Electromechanical Actuators slide 12](Attachments/ElectromechanicalActuators-p12.jpg) ![Electromechanical Actuators slide 13](Attachments/ElectromechanicalActuators-p13.jpg) ![Electromechanical Actuators slide 14](Attachments/ElectromechanicalActuators-p14.jpg) ![Electromechanical Actuators slide 15](Attachments/ElectromechanicalActuators-p15.jpg) ![Electromechanical Actuators slide 16](Attachments/ElectromechanicalActuators-p16.jpg) ![Electromechanical Actuators slide 17](Attachments/ElectromechanicalActuators-p17.jpg) ![Electromechanical Actuators slide 18](Attachments/ElectromechanicalActuators-p18.jpg) ![Electromechanical Actuators slide 19](Attachments/ElectromechanicalActuators-p19.jpg) ![Electromechanical Actuators slide 20](Attachments/ElectromechanicalActuators-p20.jpg) ![Electromechanical Actuators slide 21](Attachments/ElectromechanicalActuators-p21.jpg)