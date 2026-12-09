---
title: PE311 Course Reference
parent: Rapid Prototyping
nav_order: 3
---

# PE311 Rapid Prototyping Tooling & Manufacturing — Project Reference

This note captures the user's supplied PE311 syllabus, textbook study map, and Nov-2025 exam analysis. Treat it as the working context for future PE311 study help and build on the linked topic notes rather than replacing them.

> **Source/verification note:** Course syllabus details were previously extracted from the user's DTU curriculum PDF. Textbook chapter/section references and the Nov-2025 exam analysis below are taken from the user's supplied study-plan and exam-summary text; they have not yet been checked against the actual textbook pages or original exam paper. Keep these mappings as working references and flag any uncertainty when exact pagination/section details matter.

## Course frame

- **Course:** PE-311, Rapid Prototyping Tooling & Manufacturing; DTU Production and Industrial Engineering.
- **Structure in the supplied curriculum:** 6 units, 42 contact hours: Units 1–3 are 8 hours each; Units 4–6 are 6 hours each.
- **Objective:** Study fundamentals of rapid prototyping and automated fabrication, suitable CAD model generation, and current RP fabrication technologies.
- **Study-plan format:** Two-day intensive schedule weighted by contact hours: Day 1 covers Units 1–3 (24 hours); Day 2 covers Units 4–6 (18 hours).
- Exam marking/format differs between the curriculum and supplied exam summary; use the actual paper/course instructions when deciding marks and attempt rules.

## Unit-to-book map and study priorities

### Unit 1 — Introduction and RP process chain (8 h)
**Syllabus:** Historical development; RP fundamentals and classification; process chains; 3D modelling and mesh generation; data conversion/transmission.

**Supplied textbook map:** *Rapid Prototyping: Principles and Applications* (Chua, Leong & Lim, stated as 2nd edition), Chapter 1 §§1.1–1.6 (prototype fundamentals/types/roles, history, RP Wheel, advantages/terms, system classification); Chapter 2 §§2.1–2.7 (subtractive/additive/formative processes; five-step chain; modelling; data conversion/transmission; checking/preparing; building; post-processing).

**Core deliverables to know/draw:** RP Wheel; five-stage chain — 3D modelling → data conversion/transmission → checking/preparing → building → post-processing; comparison of additive, subtractive and formative manufacture; RP's role in product development. Practice cited Ch. 1 Problems 1–14 and Ch. 2 Problems 1–8.

### Unit 2 — Liquid- and solid-based RP systems (8 h)
**Syllabus:** Liquid-polymer systems; Teijin Seiki Soliform and similar systems; solid-input systems; LOM; FDM.

**Supplied textbook map:** Chapter 3 §§3.1–3.8, with highest focus on SLA (3.1), SGC (3.2), and Soliform (3.5); briefly survey SCS, SOUP, E-Darts, Meiko and other systems for scanning/curing differences. Chapter 4 §§4.1–4.2 for LOM and FDM; overview §§4.3–4.9 for breadth.

**Core study:** For SLA, SGC, Soliform, LOM and FDM, learn schematic, material form, working principle, material/support approach, process parameters where relevant, post-processing, advantages and limitations. Review cited Ch. 4 Problems 5–8.

### Unit 3 — Powder-based RP systems (8 h)
**Syllabus:** Powder-based systems; SLS; Soligen DSPC; Fraunhofer MJS; MIT 3DP.

**Supplied textbook map:** Chapter 5 §§5.1 (SLS), 5.3 (3DP), 5.5 (DSPC), 5.6 (MJS). Optional context: EOSINT, LENS, TheriForm and ProMetal (listed as §§5.2, 5.4, 5.10, 5.11 in supplied plan).

**Core study:** Draw and explain SLS, 3DP and MJS; understand DSPC as well. Compare feedstock and binding/solidification mechanism, support/powder handling, post-processing and applications. Contrast powder binding by laser, binder jetting and powder-binder extrusion. Practice cited Ch. 5 Problems 1–7 and 10–12.

### Unit 4 — RP database and data formats (6 h)
**Syllabus:** RP formats; STL; STL problems and repair; network-based operations; digital inspection; data warehousing and learning from process data.

**Supplied textbook map:** Chapter 6 §§6.1–6.7: STL (ASCII/binary, facets/normals); defects and consequences; repair; translators; newer formats (SLC, CLI, RPI, LEAF); ISO 10303/STEP for layered manufacturing. Ch. 2 §§2.4–2.5 are additional context for transmission and preparation.

**Coverage gap to fill from lecture notes:** Network operations, digital inspection, data warehousing/process-data learning; also Euler's rule, generic cost/build-time equations and slice-profile algorithm are identified in supplied exam notes as lecture-note topics rather than adequately covered in the book.

**Core study:** Identify STL defects (gaps/missing facets, degenerate/overlapping facets, invalid normals, non-manifold topology), explain build consequences and repair logic; understand slicing. Practice the generic gap-detection/repair procedure and slice-profile algorithm from class materials.

### Unit 5 — RP applications, tooling and moulding (6 h)
**Syllabus:** Development of dies for moulding; RP for product prototypes.

**Supplied textbook map:** Chapter 7 §§7.1–7.5, especially §7.5 Applications in Manufacturing and Tooling: direct/indirect soft tooling and direct/indirect hard tooling. Study examples including Direct AIM, SL Composite Tooling, arc-spray metal tooling, silicone-rubber moulds/vacuum casting, RapidTool, laminated metal tooling, DMLS/ProMetal, 3D Keltool and EDM electrodes. Cross-reference Ch. 3 §3.5.5 for Soliform die workflows; §§7.6–7.11 are application case studies.

**Core study:** Classify tooling by direct/indirect and soft/hard; explain process flows for spray-metal tooling, silicone-rubber vacuum casting and investment casting using RP patterns. The supplied plan cites Ch. 7 Problems 9–14.

### Unit 6 — Medical RP and materials (6 h)
**Syllabus:** Medical applications; bone replacements and tissues; RP materials and biological acceptability.

**Supplied textbook map:** Chapter 7 §§7.4.7–7.4.8 and §7.8 biomedical applications (surgical planning from medical imaging, custom prostheses/implants, knee implants, tissue scaffolds, stents, intervertebral spacers and cranial implants); Chapter 5 §5.10 TheriForm; Ch. 5 §5.1.7 hydroxyapatite and Ch. 4 §4.6.6 PLA as cross-references in supplied plan.

**Coverage gap to fill from lecture notes:** A systematic classification of RP biomaterials and biological acceptability is not identified in the supplied book map. Supplement with course notes.

## Nov-2025 exam: supplied high-priority signals

The supplied exam summary describes a 50-mark, 3-hour paper with six questions and five to attempt, each 10 marks split into 5-mark subparts. Verify these rules against the original paper before relying on them.

Topics reported in that summary:
- **Fundamentals:** RP classification; additive vs. subtractive; importance of RP in product development; CAM/additive manufacturing; future trends.
- **Powder systems:** SLS, 3DP and MJS (descriptive/sketch questions); DSPC remains a syllabus priority.
- **Quantitative/algorithmic:** RP cost/build-time models; Euler rule and STL issues; slice-profile algorithm; SLA build-time numerical.
- **Tooling:** Arc-spray metal tooling principle.
- **Medical:** Medical applications of RP.

Reported pattern: powder-based processes appeared prominently; process questions explicitly requested sketches; quantitative/algorithmic topics were a substantial portion. Use this as a revision signal, not a prediction/guarantee of future papers.

The supplied practice-question set covers: RP Wheel/process-chain and process-classification; reverse engineering/CAM/trends; SLA build-time numerical; SLA vs SGC; FDM/LOM; DSPC vs SLS; MJS vs FDM/injection moulding; STL formats/defects/repair; SLC/CLI/RPI; tooling taxonomy and casting routes; Direct AIM/SL Composite Tooling/RapidTool; biomedical planning, implants and scaffolds.

## Last-pass revision checklist

1. Compare SLA, SGC, Soliform, LOM, FDM, SLS, 3DP, DSPC and MJS by feedstock state, energy/binding mechanism, support, post-processing and use.
2. Practise sketches: RP Wheel; five-step process chain; key process schematics; STL gap/repair logic; tooling classification; silicone-rubber/investment casting; arc-spray tooling.
3. Practise numericals/algorithms from lecture notes: generic cost/build-time models, SLA build time, Euler relation, slicing/profile calculation.
4. Revisit the relevant unit map above; use lecture notes for the identified coverage gaps.

## Existing project notes

- [[Fundamentals of Rapid Prototyping]]
- [[Rapid Prototyping Process Chain]]
