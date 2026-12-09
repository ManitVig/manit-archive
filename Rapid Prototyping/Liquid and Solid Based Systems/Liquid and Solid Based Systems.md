---
title: Liquid- and Solid-Based Systems
parent: Rapid Prototyping
nav_order: 4
tags:
  - PE311
  - SLA
  - SGC
  - LOM
  - FDM
---

# Liquid- and Solid-Based Systems

> Syllabus focus: SLA, Solid Ground Curing (SGC), Teijin Seiki Soliform, Laminated Object Manufacturing (LOM) and Fused Deposition Modelling (FDM). Reference: Chua, Leong & Lim, Chs. 3–4.

## 1. Stereolithography (SLA)

**Line diagram (build cycle)**

```text
CAD / slices → laser scans resin surface → exposed layer cures
                    ↑                         ↓
              recoater spreads resin ← platform indexes down
                    └──────── repeat until complete ────────┘
                         → clean → support removal → post-cure
```

![SLA schematic extracted from Ch. 3, Fig. 3.2, printed p. 43](../Attachments/Book%20figures/SLA-schematic-p43.png)

**Principle.** SLA uses a vat of liquid photopolymer resin. A computer-controlled laser scans the cross-section of the current slice. The exposed resin polymerizes and becomes solid. The platform then moves down by one layer increment, a recoater spreads fresh resin, and the next cross-section is scanned. The cycle repeats until the part is complete.

**Process sequence:** (1) Prepare CAD model and slice it. (2) Fill vat with photo-curable resin. (3) Scan and cure the first layer. (4) Lower platform by layer thickness and recoat. (5) Repeat layer exposure. (6) Raise the part, drain/clean it, remove supports and post-cure as specified.

**Support and post-processing.** Overhangs and isolated features need support structures. Supports anchor the part and reduce distortion but must later be removed. Uncured resin is drained/cleaned; additional curing may be used to improve conversion and properties.

**Strengths:** good detail and surface finish; can form complex shapes; directly builds from CAD data. **Limitations:** resin handling and post-cure; supports and finishing add work; material behaviour may differ from conventional engineering plastics; build size, orientation and process settings constrain the result.

### SLA build-time idea

Total time is not just the laser exposure time. It includes scanning/vector time for each layer, recoating/platform motion, and setup/post-processing. For a simplified calculation, determine the number of layers from part height divided by layer thickness, estimate scan length per layer divided by scan speed, then add the stated non-scan times. State assumptions and units. Do not mix mm/min with mm/s.

## 2. Solid Ground Curing (SGC)

SGC also cures liquid photopolymer layer by layer, but uses a **masked exposure** approach rather than tracing every contour with a single scanning spot. A mask corresponding to the layer is prepared; the exposed area is cured together. The layer is then processed and the cycle repeats.

**Principle.** Both use liquid photo-curable resin and layerwise curing. SLA selectively traces the layer with a laser; SGC exposes a full layer pattern through a mask. Thus, exposure strategy and layer-processing sequence differ. Explain the actual machine sequence from lecture/textbook if asked for a detailed schematic; avoid saying SGC is simply “a faster SLA,” because the equipment and support/cleanup sequence also differ.

## 3. Teijin Seiki Soliform

Soliform is a commercial stereolithography system. For course answers, connect it to the SLA family: CAD data is sliced, a laser selectively cures resin in a vat, the platform indexes between layers, and supports/cleaning/post-curing complete the part. When asked about the named system, add the specific machine features or workflow emphasized in class rather than inventing specifications.

## 4. Laminated Object Manufacturing (LOM)

**Line diagram (one-layer cycle)**

```text
sheet roll → place new sheet → bond to stack → cut slice outline
     ↑                                            ↓
     └── platform lowers ← cross-hatch waste ← repeat layers
                                      → remove part from block
```

![LOM layer-bonding and cutting cycle from Ch. 4, Fig. 4.2, printed p. 115](../Attachments/Book%20figures/LOM-sequence-p115.png)

LOM starts with sheet material, commonly supplied as a roll. A fresh sheet is brought over the build area and bonded to the previous layer (by heat/adhesive, depending on the system). A laser or cutting tool cuts the outline of the current slice and may cross-hatch surrounding waste. The platform indexes down and the next sheet is laminated. The completed part is removed from the surrounding block; cross-hatched waste is separated.

**Remember the cycle:** feed sheet → bond → cut slice boundary/waste grid → lower platform → repeat → remove part and waste.

**Advantages:** uses readily handled sheet stock; no separate powder bed or liquid vat; large parts can be produced in a block. **Limitations:** internal waste may be difficult to remove; layer bonds and material properties are direction-dependent; the part is enclosed in a laminated block during building; cutting/adhesive and finishing influence quality.

## 5. Fused Deposition Modelling (FDM)

**Line diagram (material path)**

```text
filament spool → drive rollers → heated nozzle
                                    ↓ deposits bead
                           layer on build platform
                                    ↓ cools / bonds
                           next layer deposited → part
                         → remove support → finish
```

FDM feeds a thermoplastic filament through a heated liquefier/nozzle. The nozzle moves along the slice path and deposits a softened bead. The bead cools and bonds to the previous road/layer. A second material or a breakaway/soluble support may be used for overhangs, depending on the machine.

**Sequence:** heat nozzle → feed filament → trace each layer as adjacent roads → build up layers → remove supports → finish if needed.

**Advantages:** relatively straightforward feedstock handling; thermoplastic parts; support can be designed into the build; useful for functional prototypes and fixtures. **Limitations:** visible bead/layer texture; anisotropic strength; support removal and nozzle/process settings affect quality; small features and thin walls are constrained by bead size.

## 6. Compare the five syllabus systems

| System | Starting material | Layer-forming mechanism | Typical support/cleanup point |
|---|---|---|---|
| SLA | Liquid photopolymer | Laser selectively cures resin | Supports, resin cleaning, post-cure |
| SGC | Liquid photopolymer | Masked exposure cures layer pattern | Follow machine-specific layer/support and cleanup route |
| Soliform | Liquid photopolymer | SLA-family laser curing | SLA-family supports and post-processing |
| LOM | Bondable sheet | Bond sheet, then cut slice | Remove cross-hatched waste/block |
| FDM | Thermoplastic filament | Extrude and fuse deposited roads | Remove breakaway/soluble supports |

## Process description framework

For any process, describe **material/feedstock → principle → working steps → support and post-processing → advantages → limitations → applications**. A labelled schematic should show the material source, energy/tool, platform/build direction and layer sequence. Connect with [[Powder Based Systems]].