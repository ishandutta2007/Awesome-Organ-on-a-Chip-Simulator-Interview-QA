# Topic 01: OoC/MPS Fundamentals

## Overview
Organ-on-a-chip architecture, physiological relevance principles, and the range of organ/tissue types modeled — the biological and engineering foundation a simulator specialist must understand before building computational models.

---

### Q1: What defines an "organ-on-a-chip," and what design principles distinguish it from traditional 2D cell culture or standard microfluidic devices?

**A:** An organ-on-a-chip (OoC) is a microfluidic device containing living cells arranged to recapitulate key functional units of human tissue/organ physiology — typically incorporating multiple cell types in a physiologically relevant 3D or compartmentalized architecture, dynamic fluid flow (mimicking blood/interstitial flow), and often mechanical cues (e.g., cyclic stretch mimicking breathing motion in lung-on-a-chip designs) that static 2D culture cannot provide.

**Key distinguishing design principles:**
1. **Physiologically relevant microenvironment:** Compartmentalization (e.g., separate vascular and tissue/epithelial channels divided by a porous membrane) recreating tissue-level architecture, not just cells in a dish — this structural realism is central to the OoC value proposition over traditional culture
2. **Dynamic flow, not static media:** Continuous or pulsatile perfusion delivering nutrients/oxygen and removing waste, generating physiologically relevant shear stress and concentration gradients that static culture cannot replicate — this is simultaneously a major source of the model's biological value and a major source of computational modeling complexity (Topic 02)
3. **Multi-cellular, often multi-tissue-type architecture:** Co-culture of relevant cell types (e.g., endothelial cells lining a vascular channel alongside parenchymal cells in a tissue channel) capturing cell-cell signaling and barrier function absent from monoculture
4. **Mechanical/physical cues where physiologically relevant:** Cyclic mechanical strain (lung, gut peristalsis), fluid shear (vasculature), or other physical stimuli matched to the specific organ's native mechanical environment

**Why this matters for the simulator's role:** Each of these design principles introduces a corresponding computational modeling challenge — flow dynamics require CFD/transport modeling (Topic 02), multi-cellular architecture requires spatially-resolved or compartmental biological models (Topic 03), and mechanical cues require coupled mechanobiology considerations — the simulator's job is building models that capture the specific physiological features the chip was engineered to provide, not a generic "cells in a box" abstraction that would ignore the chip's actual designed value.

### Q2: Survey the major organ/tissue types commonly modeled in OoC systems and the primary physiological function each is designed to capture.

**A:**
- **Liver-on-a-chip:** Models hepatocyte metabolic function (drug metabolism/clearance, CYP450 enzyme activity), often the single most common OoC application given the liver's central role in drug clearance and hepatotoxicity — a major cause of drug attrition. Key modeled processes: xenobiotic metabolism, bile acid transport, hepatocyte zonation (metabolic gradients across the liver lobule)
- **Gut/intestine-on-a-chip:** Models intestinal barrier function and drug absorption, often incorporating peristaltic mechanical motion and sometimes a microbiome co-culture component. Key modeled processes: paracellular/transcellular transport, barrier integrity (tight junction function), first-pass intestinal metabolism
- **Kidney-on-a-chip:** Models renal tubular reabsorption/secretion and nephrotoxicity, particularly relevant for drugs with renal clearance or known nephrotoxic risk. Key modeled processes: transporter-mediated reabsorption, tubular fluid dynamics
- **Lung-on-a-chip:** Models the alveolar-capillary barrier, incorporating cyclic mechanical stretch simulating breathing motion — a landmark early OoC application (Ingber lab) demonstrating mechanically-induced physiological responses not observable in static culture. Key modeled processes: gas/particle exchange, barrier permeability, inflammatory response
- **Blood-brain-barrier (BBB)-on-a-chip:** Models the highly selective BBB, critical for CNS drug development given the BBB's role as a major barrier to CNS drug delivery. Key modeled processes: tight-junction-mediated barrier function, efflux transporter activity (e.g., P-glycoprotein)
- **Heart-on-a-chip:** Models cardiac tissue contractility and electrophysiology, particularly relevant for cardiotoxicity screening (e.g., QT-prolongation risk assessment). Key modeled processes: contractile force generation, action potential propagation
- **Tumor-on-a-chip:** Models tumor microenvironment including vascularization, immune cell infiltration, and drug penetration into tumor tissue — relevant for oncology drug development and personalized medicine applications using patient-derived cells

**Simulator's cross-cutting insight:** While each organ system has distinct biology, the underlying computational modeling patterns share substantial structure (transport modeling, compartmental/spatial biological response models, calibration against functional readouts) — an effective simulator develops reusable modeling frameworks/software infrastructure (Topic 06) applicable across organ types rather than building each organ model as a fully bespoke one-off effort.

### Q3–Q16: (Representative additional topics)
- Membrane/scaffold design considerations and their role in compartmental transport modeling
- Multi-organ "body-on-a-chip" interconnected systems and their design rationale
- Physiological relevance validation — what benchmarks establish a chip model is "physiologically relevant"
- iPSC-derived vs. primary cell sources and their implications for model generalizability
- Chip fabrication methods (soft lithography, 3D printing) and their relationship to achievable model geometry
- Readout/sensor modalities integrated into OoC platforms (electrical, optical, biochemical) and their data characteristics
- Historical development and landmark papers in the OoC/MPS field
- Comparison of OoC systems to organoids and other 3D culture approaches
- Physiological scaling challenges (chip-scale vs. whole-organ vs. whole-body)
- Standardization efforts and platform comparability challenges across different commercial/academic OoC systems
- Disease modeling applications (patient-derived cells, genetic disease models) on OoC platforms
- Barrier tissue models beyond gut/BBB (skin-on-a-chip, cornea-on-a-chip)

---

## Summary
A strong foundation in OoC/MPS biological and engineering design principles — what physiological features each chip is engineered to capture and why — is essential before building meaningful computational models; the simulator's models are only as good as their fidelity to what the underlying chip is actually designed to represent.
