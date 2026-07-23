# Topic 03: Cell & Tissue-Scale Biological Modeling

## Overview
Mechanistic ODE/PDE and agent-based models of cellular/tissue response, and the role of machine learning surrogate models for computationally expensive biological simulation.

---

### Q1: Compare mechanistic (ODE/PDE-based) and agent-based modeling approaches for simulating cell population response in an OoC system. When would you choose each?

**A:**
**Mechanistic ODE/PDE models:** Represent cell population state via continuous variables (e.g., average intracellular drug concentration, fraction of cells in a given state) governed by differential equations derived from known biochemical/physiological mechanisms (enzyme kinetics, receptor binding, signaling pathway dynamics).
- Advantages: Computationally efficient (can be solved orders of magnitude faster than detailed agent-based simulation), parameters often have direct physical/biochemical interpretation aiding both calibration and mechanistic insight, well-suited to coupling with the transport models described in Topic 02 given shared mathematical structure (both are typically solved via ODE/PDE numerical methods)
- Limitations: Assumes population homogeneity or requires explicit sub-population structure to be added deliberately (e.g., separate equations for zonally-distinct hepatocyte subpopulations) — doesn't naturally capture cell-to-cell heterogeneity or emergent spatial pattern formation from individual cell behavior/interaction rules

**Agent-based models (ABMs):** Represent each cell (or a representative subset) as an individual computational agent with its own state and behavior rules, with population-level behavior emerging from the aggregate of individual agent interactions and, often, spatial position.
- Advantages: Naturally captures cell-to-cell heterogeneity, spatial pattern formation, and emergent collective behaviors (e.g., barrier formation via individual cell-cell junction dynamics, immune cell migration/infiltration patterns) that are difficult or impossible to represent in a well-mixed ODE framework
- Limitations: Substantially higher computational cost (simulating potentially thousands to millions of individual agents), often requires more extensive parameterization (individual agent behavior rules) that can be harder to calibrate/identify from typically population-level-averaged experimental readouts

**Selection framework:**
1. **Choose ODE/PDE when the biological question is fundamentally about population-average dynamics:** E.g., predicting bulk drug clearance rate or average cytotoxicity response — where cell-to-cell heterogeneity, while real, isn't the primary phenomenon of interest and a well-mixed/homogeneous approximation is scientifically adequate
2. **Choose agent-based modeling when spatial pattern formation or heterogeneity is the core phenomenon being studied:** E.g., modeling immune cell infiltration into a tumor-on-a-chip, or barrier integrity dynamics arising from individual cell junction behavior — where the emergent spatial/heterogeneous behavior is precisely what needs to be captured, and a homogeneous approximation would miss the essential biology
3. **Hybrid approaches are increasingly common and often optimal:** E.g., using an ABM for a specific subsystem where heterogeneity matters (immune cell behavior) coupled with a computationally efficient ODE/PDE model for the surrounding well-characterized transport/metabolism physiology — the simulator should be comfortable designing such hybrid architectures rather than treating ABM and ODE approaches as mutually exclusive choices for an entire model

### Q2: How would you build and validate a mechanistic model of hepatocyte drug metabolism for a liver-on-a-chip system, from initial model structure through parameter calibration?

**A:**
**Model structure development:**
1. **Start from known biochemical mechanism, not a generic curve-fit:** For CYP450-mediated drug metabolism, the appropriate starting structure is typically Michaelis-Menten (or more complex, if warranted by known enzyme kinetics — e.g., accounting for multiple competing metabolic pathways or cooperative kinetics) enzyme kinetics: `v = Vmax·[S] / (Km + [S])`, with parent compound depletion and metabolite generation as coupled ODEs, rather than an atheoretical statistical curve fit that might interpolate training data well but extrapolate poorly (directly connecting to the overfitting failure mode in the README's quick-start example)
2. **Incorporate known transport processes explicitly:** If the compound requires active transporter-mediated uptake into hepatocytes (common for many drugs), this should be represented as an explicit model component (e.g., a saturable transporter term) rather than folded implicitly into an apparent "effective" metabolic rate constant that would not generalize to compounds with different transporter dependence
3. **Represent hepatocyte zonation if relevant to the specific application:** Since native liver hepatocytes show metabolic gradient across the lobule (zonation), and some OoC designs explicitly aim to capture this, the model structure may need explicit zonal compartments with position-dependent enzyme expression rather than treating the hepatocyte population as uniform, depending on whether the specific chip design and application require this level of physiological fidelity

**Parameter calibration approach:**
1. **Leverage literature/in-vitro prior data where available, rather than calibrating entirely from scratch:** Known Km/Vmax values from conventional hepatocyte in vitro assays (e.g., microsome or hepatocyte suspension studies) provide informative priors that constrain the OoC-specific calibration, particularly valuable given that OoC experiments are typically far more resource/time-intensive to generate than conventional in vitro data, making efficient use of available prior information important
2. **Design calibration experiments deliberately, not just fit whatever data happens to be available:** Since Topic 03 Q1's mechanistic structure has specific identifiable parameters, calibration experiments should be designed (dose-response curves spanning an appropriate concentration range, time-course sampling capturing the relevant kinetic timescales) to actually constrain those specific parameters — this requires the simulator's active involvement in experimental design (Topic 07), not passive receipt of whatever data the wet-lab team happened to generate
3. **Formal parameter estimation with uncertainty quantification, not just point-estimate curve fitting:** Use appropriate parameter estimation methods (nonlinear least squares, or Bayesian approaches providing full posterior parameter distributions) that also characterize parameter uncertainty and identifiability (Topic 05) — a fitted parameter value without an associated uncertainty/confidence characterization provides an incomplete and potentially misleading picture of model reliability

**Validation:** Held-out validation against data not used in calibration — ideally including at least one compound/condition genuinely different from the calibration set (e.g., a different clearance mechanism, as in the README's quick-start scenario) to test genuine generalization rather than merely interpolation within the calibration data's range.

### Q3–Q16: (Representative additional topics)
- Systems biology markup language (SBML) and standard model exchange formats for mechanistic biological models
- Machine learning surrogate models for computationally expensive detailed simulations (when and how to build them)
- Physiologically-based pharmacokinetic (PBPK) sub-model structure for individual organ compartments
- Signaling pathway modeling approaches (e.g., inflammatory signaling in gut-on-a-chip disease models)
- Stem cell differentiation and maturation state modeling for iPSC-derived tissue models
- Barrier function/tight junction dynamics modeling for epithelial/endothelial barrier tissues
- Immune cell behavior modeling (chemotaxis, activation states) for immune-competent OoC systems
- Cell death/apoptosis pathway modeling for cytotoxicity prediction
- Model parsimony principles — avoiding over-parameterized models given typically limited OoC calibration data
- Multi-scale model coupling (molecular/pathway scale to cell scale to tissue scale)
- Population variability modeling (representing inter-donor or inter-chip biological variability, not just a single "average" model)
- Digital twin concept as applied to individual chip/patient-derived cell models

---

## Summary
Cell and tissue-scale biological modeling requires choosing an appropriately structured mechanistic or agent-based approach matched to the specific biological question, building model structure from genuine biochemical/physiological mechanism rather than atheoretical curve-fitting, and treating calibration as a deliberately-designed, uncertainty-aware process rather than passive data fitting.
