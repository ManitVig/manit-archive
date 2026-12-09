---
title: Powder-Based Systems
parent: Rapid Prototyping
nav_order: 5
tags:
  - PE311
  - SLS
  - 3DP
  - DSPC
  - MJS
---

# Powder-Based Systems

> Syllabus focus: Selective Laser Sintering (SLS), MIT Three-Dimensional Printing (3DP), Soligen DSPC and Fraunhofer MJS. Reference: Chua, Leong & Lim, Ch. 5.

## 1. Selective Laser Sintering (SLS)

**Line diagram (powder-bed cycle)**

```text
powder supply → recoater spreads layer → laser scans slice
      ↑                                        ↓
      └──── supply platform rises ← build platform lowers
                              repeat → cool → depowder
```

![SLS system illustration, Ch. 5, Fig. 5.2, printed p. 177](../Attachments/Book%20figures/SLS-machine-Fig5.2-p177.png)

SLS spreads a thin layer of powder over a build platform. A computer-controlled laser scans the cross-section and selectively sinters/fuses the powder particles. The platform lowers, a recoater spreads fresh powder, and the next slice is scanned. Unsintered powder around the part supports many overhangs during the build. After cooling, the part is excavated and loose powder is removed; material-specific infiltration or finishing may follow.

**Exam sequence:** spread powder → selectively scan/fuse slice → lower platform → recoat → repeat → cool → depowder and finish.

**Advantages:** complex shapes; powder provides support; broad material families are possible depending on the machine. **Limitations:** powder handling and cooling; surface roughness and shrinkage/warpage; powder and laser settings affect density and properties; post-processing may be needed.

## 2. MIT Three-Dimensional Printing (3DP)

**Line diagram**

```text
powder layer spread → binder printhead jets pattern → bound slice
         ↑                                            ↓
         └──────── platform lowers; repeat ───────────┘
                              → depowder → cure/infiltrate if needed
```

3DP is a powder-bed process in which a printhead deposits liquid binder selectively onto a powder layer. The bound cross-section forms the layer. The platform indexes, a new powder layer is spread, and binder is printed again. After the build, loose powder is removed. Depending on material and application, curing, infiltration or sintering may be needed to strengthen the part.

**Distinguishing point:** in SLS the laser supplies localized heat to fuse/sinter selected powder; in binder 3DP the printhead selectively deposits binder to join powder. Do not conflate the two merely because both use powder beds.

## 3. Soligen Direct Shell Production Casting (DSPC)

**Line process diagram**

```text
CAD mould data → powder spread + binder printing → ceramic shell
                                                    ↓ depowder / prepare
metal melt → pour into shell → solidify → break shell → casting
```

![DSPC process, Ch. 5, Fig. 5.18, printed p. 207](../Attachments/Book%20figures/DSPC-Fig5.18-p207.png)

DSPC uses binder-based 3DP to make a ceramic mould/shell directly from digital geometry for metal casting. Refractory powder is spread in layers, and binder is selectively deposited to define the mould cross-section. Once built, unbound powder is removed. The shell is then processed as required for casting, filled with molten metal, allowed to solidify, and the mould is broken away to retrieve the casting.

**Why it matters:** conventional casting requires a pattern and mould-making steps. DSPC creates the mould geometry directly from CAD, reducing intermediate tooling and enabling complex passages, while refractory shell quality and casting operations still govern the final result.

## 4. Fraunhofer Multi-phase Jet Solidification (MJS)

**Line diagram**

```text
feedstock → heated/metered nozzle → deposited bead paths
                                          ↓ cool / bond
                                    successive layers
                                          ↓
                              debind / sinter if required
```

![MJS working principle, Ch. 5, Fig. 5.20, printed p. 213](../Attachments/Book%20figures/MJS-Fig5.20-p213.png)

MJS forms a bead from a nozzle-fed material and deposits it in successive paths/layers. The feed may be a low-melting alloy or a powder-binder mixture, depending on the implementation. A controlled heating/nozzle system and motion platform place material along the programmed cross-section. Subsequent debinding, sintering or other thermal treatment depends on feedstock and machine route.

The exam distinction is that MJS is **extrusion/deposition through a nozzle**, unlike SLS’s laser-scanned powder bed or binder 3DP’s binder-printhead-on-powder-bed method. Carefully identify which MJS variant the question or lecture describes before stating its feedstock or post-processing.

## 5. Process comparison

| Process | Feedstock | Selective action | How the part becomes solid | Key post-step |
|---|---|---|---|---|
| SLS | Powder bed | Laser scans slice | Heat sinters/fuses particles | Cool, depowder; sometimes infiltrate/finish |
| 3DP | Powder bed + liquid binder | Printhead jets binder | Binder joins particles | Depowder; cure/infiltrate/sinter as applicable |
| DSPC | Refractory powder + binder | Binder defines mould/shell | Bound ceramic mould is built | Remove powder, prepare shell, cast metal, break out |
| MJS | Nozzle-fed melt or powder/binder feed | Nozzle deposits programmed bead | Beads bond/solidify; thermal treatment may follow | Debind/sinter or finish according to feed |

## How to sketch a powder-bed process

Draw a supply bed, recoater, build bed/platform, powder layer and selective tool (laser or binder head). Add arrows for platform lowering and recoater travel. Label “unbound powder supports surrounding region” only where appropriate. For DSPC, continue the flow to mould preparation → molten metal pouring → solidification → mould removal.

## Common exam pitfalls

- State exactly what the laser does in SLS and what the binder does in 3DP.
- SLS is not identical to melting in every machine; use “sinter/fuse” unless the specific material/system fully melts.
- DSPC produces a casting mould/shell; it is not simply the final metal component printed directly.
- For MJS, the material formulation affects whether debinding/sintering is required.
- Include depowdering, cooling and post-processing in the process description.

## Related textbook figures

The textbook’s SLS, DSPC and MJS figures should be viewed alongside the mechanism descriptions. Key course comparisons: [[Liquid and Solid Based Systems]] and [[Tooling and Manufacturing Applications]].