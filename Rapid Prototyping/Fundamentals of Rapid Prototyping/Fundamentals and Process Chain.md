---
title: Fundamentals and Process Chain
parent: Rapid Prototyping
nav_order: 2
tags:
  - PE311
  - rapid-prototyping
  - fundamentals
---

# Fundamentals and Process Chain

> Based primarily on Chua, Leong & Lim, *Rapid Prototyping: Principles and Applications*, 2nd ed., Chapters 1–2, aligned to the supplied PE311 syllabus. Page references below are the book’s printed pages.

## 1. What is a prototype?

A prototype is an early or representative version of a product used to learn about the product before committing to full production. It may represent the whole product or only one feature. A prototype need not be made by the final production process or material; its value is the information it gives the design team.

A prototype can be used to check **form** (appearance and shape), **fit** (assembly and interfaces), **function** (whether it performs as required), and **manufacturability** (whether it can be made reliably and economically). The needed fidelity depends on the question being tested. A visual model may be enough for an appearance review; a functional model needs appropriate geometry, material and loading conditions.

### Common prototype stages

- **Concept / proof-of-concept:** tests whether the basic idea is feasible.
- **Form / visual model:** checks appearance, size and ergonomics.
- **Engineering prototype:** checks interfaces, assembly and functional behaviour.
- **Pre-production prototype:** approximates the final product and supports process planning, tooling and validation.

These labels are useful categories, not rigid boundaries: one prototype can serve more than one purpose.

## 2. Rapid prototyping (RP)

Rapid prototyping is a group of computer-controlled processes that turn a digital description of a part into a physical model quickly. In the traditional RP route, a 3D model is divided into thin cross-sections and the part is formed layer by layer. This is why RP is commonly described as **layered manufacturing** or **additive manufacturing**.

The practical advantage is not simply speed. RP allows design changes to be tested early, supports complex shapes, and reduces the time between a CAD change and a physical review. It is especially useful when the quantity is small and dedicated production tooling would be costly or slow.

### RP compared with conventional process classes

| Process class | How shape is produced | Simple example | Typical contrast with RP |
|---|---|---|---|
| Subtractive | Remove material from a larger stock | Milling, turning | Often efficient for accessible geometry, but removes unused material and may require special access/tooling |
| Formative | Force or shape material in a die/tool | Forging, injection moulding | High productivity after tooling, but tooling takes time and money |
| Additive | Add/join material to build the shape | SLA, SLS, FDM | Tool-less geometry changes are convenient; surface, material and build-volume limits remain |

Do not claim that one class is universally superior. Selection depends on quantity, geometry, material, accuracy, finish, lead time and total cost.

## 3. The RP Wheel and system classification

The book’s RP Wheel organizes systems by **material starting state** (liquid, solid or powder) and **transformation mechanism** (for example, photo-curing, cutting/joining, melting/fusing or binding). Use it as a classification map: identify the feedstock first, then explain how each layer is selectively solidified, cut, deposited or bonded.

For a quick sketch, draw a circle divided into the three feedstock regions; place process families in the relevant region and annotate the mechanism. Focus on the material-state and transformation logic rather than memorizing vendor lists. *(Book: Ch. 1, Fig. 1.3; printed p. 20–21.)*

## 4. The five-step RP process chain

![Textbook process-chain figure, Ch. 2, Fig. 2.2, printed p. 26](../Attachments/Book%20figures/Process-chain-p26.png)

1. **3D modelling:** Create or acquire the digital geometry. The model may be designed in CAD or reconstructed from a physical object using measurement/reverse engineering. It must represent the intended surfaces and be suitable for downstream processing.
2. **Data conversion and transmission:** Convert the model to a machine-readable representation (traditionally STL), then send it to the RP system. Conversion can approximate curved surfaces and can introduce defects.
3. **Checking and preparation:** Check model integrity, choose orientation, generate supports if required, set build parameters and slice the model into layers. Good orientation balances support, surface quality, build time and strength direction.
4. **Building:** The machine forms the part layer by layer using its process-specific energy and material mechanism.
5. **Post-processing:** Remove supports or excess material, clean/cure/infiltrate/heat-treat where required, and finish the part. The part is not necessarily ready for use as soon as the machine stops.

**Process-chain summary:** “The RP process begins with a 3D CAD or acquired model. The geometry is converted into a machine-compatible file and transmitted to the RP system. After checking, orientation, support generation and slicing, the machine builds the cross-sections layer by layer. Finally, the part is removed, cleaned, finished and treated as required.”

## 5. Modelling, data and slicing

A **solid model** encloses a volume; a **surface model** describes bounding surfaces. In reverse engineering, a physical part is measured (for example, by a coordinate measuring machine or laser digitizer), and the measured points are reconstructed into a CAD model.

STL represents a surface as a collection of triangular facets. It is widely accepted, but it is an approximation: curved surfaces need many triangles for a close fit. Its limitations and repair are covered in [[RP Data Formats and STL]].

Slicing intersects the model with a sequence of parallel planes. Each intersection produces a 2D layer profile. Thin layers generally represent curvature more closely but increase the number of layers and processing/build effort. Layer thickness, orientation and geometric tolerance therefore matter together.

## 6. Why RP is used in product development

- Makes a physical design review possible before production tooling is finalized.
- Helps expose shape, clearance, assembly and ergonomic problems early.
- Supports communication among design, manufacturing, marketing and customers.
- Enables complex or customized geometry and low-volume parts without a dedicated hard tool.
- Can provide patterns or inserts for tooling routes, not only end-use prototypes.

### Limitations to mention for a balanced answer

RP machines have finite build envelopes and process-specific accuracy, surface finish, material properties and build speed. Supports, post-processing and orientation affect the result. A prototype made in a surrogate material may not predict final-product performance. RP is not automatically the cheapest route for high-volume production.

## Short-answer structure: “Explain the RP process chain”

Start with a one-sentence definition, draw the five boxes in order, explain each in one or two lines, and finish by noting that conversion/preparation and post-processing influence the quality of the final part. See also [[Rapid Prototyping Process Chain]] and [[PE311 Course Reference]].