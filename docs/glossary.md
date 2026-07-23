# Glossary: Organ-on-a-Chip Simulation Terminology

## Terms A–M

**ABM (Agent-Based Model)** – Computational model representing individual cells as autonomous agents, with population behavior emerging from individual agent rules/interactions.

**ADMET** – Absorption, Distribution, Metabolism, Excretion, Toxicity; key pharmacological properties predicted using OoC-informed models.

**ASME V&V 40** – Standard framework for verification, validation, and uncertainty quantification credibility assessment of computational models supporting medical device decisions, increasingly referenced for broader computational model contexts.

**Body-on-a-chip** – Multi-organ interconnected OoC system modeling systemic drug disposition and cross-organ interactions.

**CFD (Computational Fluid Dynamics)** – Numerical simulation of fluid flow, used to characterize shear stress and transport phenomena in microfluidic chip geometries.

**Chronaxie / Rheobase** – (Cross-reference to Bioelectronic Medicine repo) Not typically OoC-specific, but relevant where electrical stimulation is incorporated into chip designs (e.g., heart-on-a-chip electrophysiology).

**DILI (Drug-Induced Liver Injury)** – Hepatotoxicity, particularly idiosyncratic/rare-event DILI, a key liver-on-a-chip prediction application.

**Identifiability (structural/practical)** – Property determining whether model parameters can be uniquely estimated from available/planned measurement data.

**IVIVE (In Vitro-to-In Vivo Extrapolation)** – Methodology for scaling in vitro (including OoC-derived) data to predict whole-organism physiological behavior.

**Mechanistic model** – Model structure derived from known biochemical/physiological mechanism (e.g., enzyme kinetics), as opposed to purely data-driven/statistical model structure.

**MPS (Microphysiological System)** – Broader term encompassing organ-on-a-chip and related in vitro systems recreating physiologically relevant tissue microenvironments.

---

## Terms N–Z

**NAMs (New Approach Methodologies)** – FDA's umbrella term for non-animal-based technologies (including OoC and computational models) that can inform drug safety/efficacy assessment.

**OED (Optimal Experimental Design)** – Formal methodology for designing experiments to maximize information gain (e.g., parameter uncertainty reduction) given limited experimental resources.

**PBPK (Physiologically-Based Pharmacokinetic) model** – Whole-body compartmental model representing organ-level physiology and blood flow to predict drug distribution/exposure.

**PDMS (Polydimethylsiloxane)** – Common OoC chip substrate material; notable for non-specific absorption of hydrophobic small molecules, a frequent confound in chip transport modeling.

**Péclet number** – Dimensionless number characterizing the relative importance of convective versus diffusive transport.

**QSP (Quantitative Systems Pharmacology)** – Modeling framework extending PBPK to explicitly incorporate mechanistic pharmacodynamic/disease biology models connecting dose to clinical effect.

**Reynolds number** – Dimensionless number characterizing flow regime (laminar vs. turbulent); microfluidic OoC systems typically operate at very low Reynolds numbers (laminar flow).

**SBML (Systems Biology Markup Language)** – Standard file format for exchanging mechanistic biological/systems biology models.

**Sensitivity analysis** – Methodology characterizing how model output responds to changes in input parameters; local or global.

**Shear stress** – Frictional force per unit area from flowing fluid on a channel wall/cell surface; a critical mechanobiological parameter in OoC design and modeling.

**Surrogate model** – Fast-to-evaluate approximate model (often ML-based) trained to reproduce a computationally expensive mechanistic model's input-output behavior.

**UQ (Uncertainty Quantification)** – Methodology characterizing how parameter/input uncertainty propagates to prediction uncertainty.

**Zonation** – Spatial gradient in metabolic/functional gene expression across a tissue (e.g., across the liver lobule), sometimes explicitly represented in liver-on-a-chip models.

---

## Abbreviations Reference

| Abbr | Full Form |
|------|-----------|
| ABM | Agent-Based Model |
| ADMET | Absorption, Distribution, Metabolism, Excretion, Toxicity |
| ASME V&V 40 | Verification/validation/UQ credibility framework |
| CFD | Computational Fluid Dynamics |
| DILI | Drug-Induced Liver Injury |
| IVIVE | In Vitro-to-In Vivo Extrapolation |
| LC-MS/MS | Liquid Chromatography-Tandem Mass Spectrometry |
| MPS | Microphysiological System |
| NAMs | New Approach Methodologies |
| OED | Optimal Experimental Design |
| OoC | Organ-on-a-Chip |
| PBPK | Physiologically-Based Pharmacokinetic |
| PDMS | Polydimethylsiloxane |
| QSP | Quantitative Systems Pharmacology |
| SBML | Systems Biology Markup Language |
| UQ | Uncertainty Quantification |

---

**Note:** This glossary is not exhaustive. Refer to topic files and primary sources (FDA, ASME, systems biology/pharmacometrics literature) for authoritative definitions.
