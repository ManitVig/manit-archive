---
title: System Interfacing and Controllers
parent: Mechatronics
nav_order: 2
---
# Unit 2 — System Interfacing, Instrumentation and Control Systems

> **Learning path:** understand signals and why interfaces are needed; learn instrumentation and conditioning; then study computer/controller architecture and PLC logic. The professor’s Unit 2 lecture is primary, including its ladder-logic examples. Textbook material supplements explanations.

## 1. Why systems need interfaces

A sensor, controller and actuator rarely speak the same electrical “language.” A sensor may produce microvolts, a controller may accept only a bounded ADC voltage, and an actuator may require high current. A digital output can be logically correct but electrically unable to drive a relay coil. A robust mechatronic interface reconciles **signal magnitude, signal type, impedance, timing, grounding/isolation, noise environment, connector and protocol**.

An instrumentation chain is commonly:

```text
measurand → sensor/transducer → signal conditioning → conversion/acquisition
          → controller/processing → display, record or control command
```

Instrumentation is the organized measurement of a physical quantity. It includes not only the sensing element but also calibration, conditioning, conversion, data handling and presentation. A control system adds a decision/action path based on the measurement.

### 1.1 Signal categories

- **Analog:** continuously variable amplitude, such as 0–10 V or 4–20 mA. Real sensors are often analog; noise and drift affect the value.
- **Digital/binary:** discrete logic states represented by voltage ranges (logic 0/1), not arbitrary voltages. Thresholds and noise margins matter.
- **Discrete-time/sample values:** measurements taken at distinct sampling instants; the physical signal between samples is not directly known.
- **Pulse train:** information may be in pulse count, width or timing. Encoder pulses encode incremental movement.
- **Frequency/period:** the rate or interval between events represents a measurand, as in a tachometer.

A signal can be analog in amplitude and sampled in time; “analog/digital” and “continuous/discrete time” are related but not interchangeable descriptions. **Outputs** include digital ON/OFF commands (for relays, solenoids, valves and lamps), analog commands (for speed, valve position, heater power or servo drives), pulse outputs (where count/width/timing carries information), and frequency outputs (where repetition rate encodes a command or measured rate). Select the output module/driver to match the receiving device’s voltage, current, isolation and timing requirements; a logic pin normally cannot drive a motor or solenoid directly.

## 2. Signal conditioning and acquisition

### 2.1 Amplification and attenuation

An amplifier scales a signal. For voltage gain $G_v=V_o/V_i$, an ideal linear amplifier gives $V_o=G_vV_i$. If a bridge sensor produces $20$ mV and gain is $50$, then $V_o=1.0$ V. Real circuits have input-offset voltage, finite bandwidth, noise, output limits and common-mode constraints. If gain is too high, the signal clips at the supply rails; if too low, ADC resolution is wasted. Attenuation reduces a signal using a divider or amplifier configuration, while preserving safe input limits.

### 2.2 Impedance, loading and buffering

A real sensor has output impedance and the next stage has input impedance. If the load impedance is not sufficiently larger, the measured voltage can be reduced. For a source $V_s$ with series resistance $R_s$ feeding load $R_L$, $V_L=V_sR_L/(R_s+R_L)$. With $V_s=5$ V, $R_s=10$ kΩ, $R_L=10$ kΩ, the output is only $2.5$ V. A high-input-impedance buffer reduces this loading error.

### 2.3 Filtering, isolation and linearization

Filters separate frequencies into a **pass band** and **stop band**, with a cutoff/boundary region. A low-pass passes frequencies below its cutoff; a high-pass passes those above it; a band-pass passes a selected interval; a band-stop (notch, for a narrow rejected interval) suppresses a selected interval. A first-order RC low-pass has cutoff $f_c=1/(2\pi RC)$. If $R=10$ kΩ and $C=1$ μF, $f_c≈15.9$ Hz. Lower cutoff smooths noise but also slows the response; filter choice must preserve the dynamics of interest. Aliasing cannot be fixed by software after sampling; an analog anti-alias filter is applied before the ADC.

Electrical isolation transfers information without a direct conductive path, helping protect operators/equipment and interrupt ground loops. Isolation amplifiers and transformers are common means; isolation does not automatically remove every noise source, so layout, shielding, grounding and common-mode ratings still matter. **Linearization** converts a nonlinear calibration relation $y=f(x)$ into a convenient estimate or lookup table. It can be implemented with analog circuits, polynomial approximations or software lookup/algorithms. Calibrate across the working range; a straight-line approximation may be poor outside it.

### 2.4 ADCs and DACs

An analog-to-digital converter (ADC) samples an analog input and assigns a finite code. For an ideal $n$-bit unipolar ADC over $0$ to $V_{ref}$, there are $2^n$ possible codes and nominal step size is approximately $V_{ref}/2^n$ (endpoint conventions sometimes use $2^n-1$). For a 10-bit, 5 V ADC, $2^{10}=1024$ codes and one LSB is approximately $5/1024=4.88$ mV. Ideal quantization error is approximately ±½ LSB, before sensor, reference, noise and calibration errors. The sampled voltage must remain in the permitted input range.

Sampling at frequency $f_s$ creates samples separated by $T_s=1/f_s$. To reconstruct a band-limited signal of maximum frequency $f_{max}$ without aliasing, the ideal Nyquist condition is $f_s>2f_{max}$; practical systems sample faster and filter first. A digital-to-analog converter (DAC) maps a code to an analog output. PWM can approximate analog power after filtering or through actuator dynamics, but its switching frequency and ripple must be considered.

### 2.5 Common interface checklist

1. What quantity and range must be measured/commanded?
2. What are the output type, amplitude, polarity, source impedance and bandwidth?
3. What controller input/output range and resolution apply?
4. Is amplification, attenuation, filtering, isolation or linearization needed?
5. What are the grounding, shielding, cable, EMC and safety requirements?
6. What conversion rate/latency and communication protocol are needed?
7. How will calibration, diagnostics and sensor failure be handled?

## 3. Microprocessor systems and embedded controllers

A processor executes stored instructions. Its **ALU** performs arithmetic/logic; the **control unit** sequences operations; registers hold fast working values. The **program counter (PC)** identifies the next instruction, the **instruction register (IR)** holds the current instruction, and status/flag registers record conditions such as zero or carry. Memory and peripherals communicate over buses: an **address bus** selects a location/device, a **data bus** carries values and a **control bus** coordinates read/write/timing signals.

The instruction cycle is conceptually **fetch → decode → execute → update state**. The CPU fetches an instruction from the address in the PC, interprets it, carries out an operation (possibly reading/writing memory or I/O), and advances/changes the PC. In the classic microprocessor architecture shown in the lecture, registers include the **accumulator** (ALU operands/results), **status/condition-code register** (flags such as zero, negative, carry and overflow), **program counter** (next instruction address), **memory address register** (address being accessed), **instruction register** (current instruction), **general-purpose registers** (temporary data/address storage) and **stack pointer** (top of the RAM stack, used in calls/returns). Exact register names and sets vary by processor. Interrupts allow a peripheral to request service; timers support periodic tasks and event measurement.

Memory stores instruction codes and data in addressable binary locations. Program memory may be non-volatile; working data commonly uses RAM. The lecture distinguishes ROM, user-programmable PROM, erasable/reprogrammable EPROM (UV-erased), electrically erasable EEPROM, and read/write RAM (volatile in the simple model). Modern devices use variants, so choose memory based on retention, rewrite needs, capacity, endurance and speed.

A **microcontroller (MCU)** usually integrates CPU, program memory, RAM, digital I/O, timers, ADC and serial interfaces in one chip for dedicated embedded tasks. A **microprocessor-based system** often uses external memory and peripherals and may target more general/high-compute applications. These labels are not absolute: compare actual architecture, peripherals, performance, safety and cost. Embedded design also considers watchdogs, startup behavior, power budget, real-time deadlines and fault recovery.

## 4. Programmable logic controllers

A PLC is an industrial controller designed for reliable machine/process control. Typical architecture includes CPU, clock, program/data memory, input/output modules, power supply and communication interfaces. Inputs may be digital switches/proximity sensors or analog measurements; outputs may drive contactors, solenoids, lamps or analog commands through appropriate interface modules. PLC electrical ratings and isolation must match field devices.

### 4.1 Scan cycle and response

A simplified scan is:

```text
read/sample inputs → execute user program → update output image/terminals
       ↑                                                   ↓
       └──────── diagnostics, communications, repeat ──────┘
```

If an input changes just after it is sampled, it may wait nearly one scan before the logic sees it; the output may then be updated in that or a following phase. Add input filtering, communication delay, output switching and actuator response to estimate total latency. An 8 ms scan does **not** mean every event is acted on exactly 8 ms later. High-speed counters/interrupt inputs may be needed for pulses faster than normal scanning.

### 4.2 Ladder logic: contacts, coils and Boolean logic

Ladder diagrams resemble relay-control schematics: two rails bound horizontal **rungs**. A contact tests a Boolean input/state; a coil represents an output or internal bit. A normally-open (NO) instruction is true when its addressed bit is true; a normally-closed (NC) instruction is true when the bit is false. “Normally” describes the instruction/contact’s logical state, not a guarantee of the physical device’s safe condition.

- Series contacts implement AND: $Y=A\land B$.
- Parallel branches implement OR: $Y=A\lor B$.
- An NC contact tests NOT: $\neg A$.
- NAND: $Y=\neg(A\land B)$; NOR: $Y=\neg(A\lor B)$.
- XOR: $Y=A\oplus B$, true when inputs differ.

| A | B | AND | OR | NAND | XOR |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 |

**Reading ladder logic:** evaluate each contact as true/false for the present input values; determine whether there is a conducting logical path from left rail to the coil; then determine the coil state. Multiple rungs can interact through internal bits and scan ordering. Real programs also require latching/unlatching logic, interlocks, timers, counters and fault states. Never rely on a software interlock alone for hazardous machinery; use suitable safety-rated hardware and risk assessment.

**Example:** a guard switch $G$ and start command $S$ permit motor output $M$ only when both are true: $M=G\land S$. A stop/overload condition can be included as an NC permissive in series. Verify what happens on broken wires, power loss and PLC restart; fail-safe design often uses energized-to-run conventions and independent safety circuits.

## 5. Worked signal-chain example

A load cell produces 2 mV/V and is excited at 5 V. At rated load its differential output is $2\times5=10$ mV. An instrumentation amplifier of gain 100 gives 1.0 V. A 12-bit ADC with 3.3 V reference has an approximate step of $3.3/4096=0.806$ mV at the ADC input; the amplified signal therefore spans about $1.0/0.000806≈1241$ codes. The bridge must be powered and wired correctly; amplifier common-mode range and offset must be checked; calibration converts code to force; filtering must not erase fast load events.

## 6. Review questions

1. Distinguish analog signal, digital signal and discrete-time signal.
2. Why can high amplifier gain reduce rather than improve measurement quality?
3. Calculate the RC cutoff for $R=4.7$ kΩ, $C=10$ μF.
4. Explain aliasing and why an anti-alias filter precedes conversion.
5. Compare CPU, MCU and PLC in intended use and interface needs.
6. Draw ladder logic for $Y=\neg A\lor B$ and verify using a truth table.
7. Describe why PLC scan time alone is insufficient to determine machine response time.

**Source trail:** Professor’s *Unit 2.pdf* is primary for system interfacing, signal types, microprocessor/controller concepts and PLC ladder logic (including NAND and XOR). Original lecture slides are exported in the adjacent `Attachments` folder. Supplementary: Bolton; Alciatore & Histand, 5th ed.

### Professor’s Unit 2 slides (original figures)

![Unit 2 class slide 1](Attachments/Unit2-p1.jpg) ![Unit 2 class slide 2](Attachments/Unit2-p2.jpg) ![Unit 2 class slide 3](Attachments/Unit2-p3.jpg) ![Unit 2 class slide 4](Attachments/Unit2-p4.jpg) ![Unit 2 class slide 5](Attachments/Unit2-p5.jpg) ![Unit 2 class slide 6](Attachments/Unit2-p6.jpg) ![Unit 2 class slide 7](Attachments/Unit2-p7.jpg) ![Unit 2 class slide 8](Attachments/Unit2-p8.jpg) ![Unit 2 class slide 9](Attachments/Unit2-p9.jpg) ![Unit 2 class slide 10](Attachments/Unit2-p10.jpg) ![Unit 2 class slide 11](Attachments/Unit2-p11.jpg) ![Unit 2 class slide 12](Attachments/Unit2-p12.jpg) ![Unit 2 class slide 13](Attachments/Unit2-p13.jpg) ![Unit 2 class slide 14](Attachments/Unit2-p14.jpg) ![Unit 2 class slide 15](Attachments/Unit2-p15.jpg)