---
title: Physical System Analogies
parent: Mechatronics
nav_order: 5
---
# Unit 5 — Physical System Analogies

> **Purpose:** use familiar circuit methods to analyze mechanical, electrical, fluid and thermal systems with similar equations. The analogy is mathematical, not a claim that the physical quantities are identical. This chapter develops both force–current and Maxwell force–voltage conventions and the thermodynamic effort/flow basis.

## 1. Why analogies work

Different physical systems obey conservation laws and constitutive relations that often have the same differential-equation form. A mass stores kinetic energy, a capacitor stores electric-field energy, and a thermal body stores internal energy; each opposes rapid change in a corresponding state variable. A damper dissipates mechanical energy, like a resistor dissipates electrical energy. Mapping variables lets us transfer network-solving methods, combine domains and reason about dynamic response.

An analogy must preserve the governing equations, element relationships, topology and units. There are two common mechanical-electrical mappings; they are dual alternatives. Never combine element mappings from one with topology rules from the other.

## 2. Effort and flow variables; power

Many domains have an **effort** variable and a **flow** variable whose product is power:

| Domain | Effort | Flow | Power |
|---|---|---|---|
| Translational mechanics | Force $F$ (N) | Velocity $v$ (m/s) | $Fv$ (W) |
| Rotation | Torque $\tau$ (N·m) | Angular speed $\omega$ (rad/s) | $\tau\omega$ (W) |
| Electrical | Voltage $V$ | Current $i$ | $Vi$ (W) |
| Hydraulic | Pressure $p$ | Volume flow $Q$ | $pQ$ (W) |
| Thermal (entropy formulation) | Temperature $T$ | Entropy flow $\dot S$ | $T\dot S$ (W) |

In simplified heat-flow networks, temperature difference and heat-flow rate are often used as effort/flow-like variables, but their product is not power in the same direct way; thermal-resistance analogies are useful lumped models, not a literal electrical identity. Energy consistency helps select mappings.

## 3. Maxwell force–voltage (impedance) analogy

Map mechanical effort to electrical effort and mechanical flow to electrical flow:

$$F\leftrightarrow V,\qquad v\leftrightarrow i.$$

Then $F=m\,dv/dt$ maps to $V=L\,di/dt$, so mass $m\leftrightarrow$ inductance $L$. Viscous damping $F=cv$ maps to $V=Ri$, so $c\leftrightarrow R$. A spring obeys $F=kx$ and $x=\int vdt$; capacitor voltage is $V=q/C$ and $q=\int i dt$, hence $k\leftrightarrow 1/C$, or compliance $1/k\leftrightarrow C$.

| Mechanical translational element | Force-voltage electrical equivalent |
|---|---|
| Mass $m$ | Inductance $L=m$ |
| Damper $c$ | Resistance $R=c$ |
| Spring stiffness $k$ | Capacitor $C=1/k$ |
| Displacement $x$ | Charge $q$ |
| Velocity $v$ | Current $i$ |
| Force $F$ | Voltage $V$ |

Units are analogous after dimensional scaling; numeric equality is a modeling convention and does not mean 2 kg physically equals 2 H. In this analogy, common velocity at a mechanical junction maps to common current in the electrical network, while force balance resembles voltage-loop summation; topology is series/parallel dual to the mobility analogy.

**Worked mapping:** $m=2$ kg, $c=6$ N·s/m, $k=50$ N/m gives $L=2$ H, $R=6$ Ω and $C=1/k=0.02$ F. Mechanical equation $m\ddot x+c\dot x+kx=F(t)$ corresponds to $L\,di/dt+Ri+q/C=V(t)$ with $i\leftrightarrow\dot x$, $q\leftrightarrow x$.

## 4. Force–current (mobility) analogy

The mobility analogy maps force to current and velocity to voltage:

$$F\leftrightarrow i,\qquad v\leftrightarrow V.$$

Mass: $F=m\,dv/dt$ maps to $i=C\,dV/dt$, so $m\leftrightarrow C$. Damper: $F=cv$ maps to $i=V/R$, thus $c\leftrightarrow 1/R$ (or $R=1/c$). For a spring, $F=kx$ and $v=dx/dt$; differentiating gives $dF/dt=kv$. Capacitor current is $i=C\,dV/dt$, so $k\leftrightarrow 1/L$ under this force-current convention (spring maps to inductor with $L=1/k$). Therefore:

| Mechanical translational element | Force-current electrical equivalent |
|---|---|
| Mass $m$ | Capacitance $C=m$ |
| Damper $c$ | Conductance $G=c$ (resistance $R=1/c$) |
| Spring stiffness $k$ | Inverse inductance $1/L=k$ |
| Displacement $x$ | Flux linkage-like state (scaled) |
| Velocity $v$ | Voltage $V$ |
| Force $F$ | Current $i$ |

Here common velocity maps to common voltage, and force balance at a node maps to current summation (KCL), hence “mobility.” This mapping is especially convenient for preserving mechanical junction topology. As above, analog values may require dimensional scaling.

## 5. Derive before drawing a circuit

For a mass–damper–spring with external force, write Newton’s law:

$$F(t)=m\ddot x+c\dot x+kx.$$

For the force-voltage analogy, substitute $V\leftrightarrow F$, $i\leftrightarrow\dot x$, $q\leftrightarrow x$: inductor voltage $L\,di/dt=m\ddot x$, resistor voltage $Ri=c\dot x$, capacitor voltage $q/C=kx$. The series RLC equation matches term by term.

For the force-current analogy, write the element relations at the mechanical node and map force summation to KCL: mass force corresponds to capacitor current, damper force to conductance current and spring force to inductor current (with $L=1/k$). The mechanical topology maps directly in mobility form; check the exact junction structure before substituting equivalent circuit symbols.

This derive-first method catches common mistakes: swapping force and velocity, assigning spring to the wrong element, or importing series/parallel connections from the other analogy.

## 6. Rotational, hydraulic and thermal extensions

For rotation, map torque $\tau$ and angular velocity $\omega$ just as force and linear velocity. Moment of inertia $J$ replaces mass; torsional stiffness and rotational damping replace linear spring and damper. Gear ratios transform effort and flow inversely to conserve ideal power.

Hydraulic effort/flow are pressure and volume flow: fluid inertance stores kinetic energy, compliance stores pressure-related energy, and restrictions dissipate energy. Compressibility and line dynamics may matter, so simple lumped equivalents are valid only over the chosen frequency/length range.

A lumped thermal model often uses temperature as state, thermal capacitance $C_{th}=mc_p$ as stored thermal energy per degree, and thermal resistance $R_{th}=\Delta T/\dot Q$ as opposition to heat flow. For a body with heat input $\dot Q_{in}$ and ambient loss $(T-T_a)/R_{th}$:

$$C_{th}\frac{dT}{dt}=\dot Q_{in}-\frac{T-T_a}{R_{th}}.$$

The time constant is $\tau=R_{th}C_{th}$. For $R_{th}=2$ K/W and $C_{th}=10$ J/K, $\tau=20$ s. This analogy is excellent for first-order thermal transients but may miss distributed conduction, radiation nonlinearity and temperature-dependent properties.

## 7. Modeling checklist and common errors

1. Define system boundary, reference directions and variables.
2. Identify effort/flow variables and check power consistency.
3. Write physical laws and element equations first.
4. Choose one analogy and write its mapping table explicitly.
5. Map each element and verify differential equations term by term.
6. Map topology correctly; distinguish common effort/flow junctions.
7. Check initial energy (initial velocity/current, displacement/charge) and signs.
8. Use the equivalent circuit to solve, then interpret results in physical units.

Common errors: treating the analogy as literal equality; using mass↔inductor from force-voltage but force↔current from mobility; forgetting spring compliance is inverse stiffness; ignoring initial conditions; assuming an analogy preserves every physical nonlinearity.

## 8. Practice

1. For $m=1$ kg, $c=4$ N·s/m, $k=25$ N/m, list both analog equivalents.
2. A thermal node has $R_{th}=3$ K/W and $C_{th}=4$ J/K. Find its time constant.
3. Explain why force × velocity and voltage × current are power-like products.
4. Derive the force-voltage circuit equation from the mechanical ODE rather than memorizing it.
5. State one situation where a lumped thermal analogy is inadequate.

**Source trail:** course outline emphasizes physical basis, force-current analogy, Maxwell force-voltage analogy and thermodynamic basis. Supplementary treatment: Bolton; Alciatore & Histand, 5th ed. Diagrams/equivalent mappings here are explanatory redraws; compare with instructor notation where it differs.