# Topic 11: Troubleshooting & Model Failure Modes

## Overview
Structured diagnostic approaches for common OoC computational model failure patterns — poor model-data agreement, numerical instability, and unexpected multi-organ integration behavior.

---

### Q1: Your CFD-transport model predicts a drug compound's concentration profile in a chip's tissue compartment, but experimental LC-MS/MS measurements consistently show substantially lower concentrations than predicted. Walk through your systematic troubleshooting approach.

**A:**
**Systematic troubleshooting framework:**
1. **Rule out non-biological/non-modeling explanations first, since these are often the actual root cause:** Check for compound-specific non-specific binding/adsorption to chip materials (PDMS, a common OoC substrate material, is well-known for absorbing small hydrophobic molecules — a frequently underappreciated confound that can dramatically reduce actual bioavailable/measurable compound concentration compared to naive transport model predictions that don't account for this material interaction) — this single, well-documented OoC-specific artifact is a leading candidate explanation that should be investigated early, not as an afterthought
2. **Verify the experimental measurement itself, not just the model:** Confirm LC-MS/MS extraction/recovery efficiency for this specific compound and chip compartment — measurement recovery issues (e.g., incomplete extraction from a specific tissue scaffold material) can produce artifactually low measured concentrations that have nothing to do with either transport modeling or material absorption, and this possibility should be checked via the analytical chemistry team before concluding the transport model itself is wrong
3. **Check model input parameters against actual experimental conditions, not just nominal/intended conditions:** Verify the model's assumed flow rate, channel dimensions, and other input parameters actually match the real experimental setup used (e.g., was the actual flow rate during this specific experiment run different from the nominal protocol value due to a pump calibration drift or setup error) — parameter mismatches between the model's assumed conditions and actual experimental execution are a common, easily-overlooked source of model-data discrepancy that should be verified before concluding there's a genuine model structural problem
4. **If the above are ruled out, consider genuine transport model structural gaps:** E.g., an unmodeled active efflux transport process actively removing compound from the tissue compartment, or a metabolic clearance process (if the tissue contains metabolically active cells) reducing measured parent compound concentration through active biotransformation rather than pure passive transport as the base model may have assumed — this points toward extending the model structure (Topic 03) rather than simply adjusting existing transport parameters to force-fit the discrepant data, since forcing a fit without addressing the actual missing mechanism risks exactly the generalization failure described in the README's quick-start scenario

**Key diagnostic principle:** This systematic ordering — ruling out experimental/measurement artifacts and parameter mismatches before concluding a genuine model structural problem exists — reflects the general principle that apparent "model failures" are frequently not actually failures of the model's core scientific structure but rather artifacts of measurement, material interactions, or parameter specification errors, and a rigorous troubleshooting process should systematically work through these more mundane explanations before undertaking more substantial model revision.

### Q2: A multi-organ chip integration model (Topic 04) produces numerically unstable or physically implausible results (e.g., negative concentrations, or wildly oscillating predicted values) when coupling the liver and kidney sub-models, even though each sub-model runs stably in isolation. How do you diagnose and resolve this?

**A:**
**Diagnostic approach:**
1. **Distinguish a genuine numerical/mathematical issue from a genuine biological/physical modeling error:** Negative concentrations or unbounded oscillation are strong signatures of a numerical integration problem (e.g., numerical stiffness from the timescale disparities discussed in Topic 04 Q3, inadequate solver step size, or an ill-posed coupling formulation) rather than a subtle biological mis-parameterization, which would more typically manifest as plausible-but-inaccurate results rather than physically impossible ones — this distinction should guide where troubleshooting effort is initially focused
2. **Test the coupling interface in isolation with simplified/controlled inputs:** Rather than debugging the full coupled system directly, construct a minimal test case (e.g., feeding a simple, known, well-behaved input signal into just the coupling interface between the two sub-models, without the full complexity of both complete biological models) to isolate whether the instability originates specifically in the coupling formulation itself versus emerging only from the full combined system's complexity
3. **Check numerical solver appropriateness for the combined system's stiffness properties:** As discussed in Topic 04 Q3, coupling sub-models with different characteristic timescales can create numerical stiffness that an explicit solver (appropriate and efficient for each individual non-stiff sub-model in isolation) cannot handle stably for the combined stiff system — switching to an implicit or stiffness-appropriate adaptive solver for the coupled system is a common and often sufficient resolution for exactly this failure pattern
4. **Verify conservation properties and physical bounds are explicitly enforced, not just implicitly assumed:** A well-designed coupled model should ideally include explicit checks/constraints ensuring physically required properties (non-negative concentrations, mass conservation across the coupled system) are maintained by construction (e.g., via appropriate numerical method choice or explicit bounding), rather than assuming the underlying continuous mathematical model's physical properties will be automatically preserved by whatever numerical scheme happens to be applied — this is a software/numerical-methods verification practice (Topic 06) that should be standard for any coupled multi-physics/multi-model simulation, not just applied reactively after instability is observed

### Q3–Q14: (Representative additional topics)
- Diagnosing systematic bias vs. random scatter in model-data residuals and their different implications
- Troubleshooting parameter estimation that fails to converge or produces implausible/non-physical parameter values
- Investigating unexpected batch-to-batch variability in model calibration results across different chip fabrication lots
- Debugging CFD simulation convergence failures for complex chip geometries
- Root-causing discrepancies between predicted and observed shear-stress-dependent cell phenotype
- Diagnosing when a machine learning surrogate model's predictions diverge from the underlying mechanistic model it's meant to approximate
- Investigating why a model validated on one cell donor/batch fails to generalize to a different donor
- Troubleshooting software/pipeline reproducibility failures (a result that can't be regenerated from supposedly identical inputs)
- Handling situations where wet-lab experimental data itself appears internally inconsistent or unreliable
- Diagnosing computational performance bottlenecks in large-scale sensitivity analysis or UQ studies

---

## Summary
Rigorous troubleshooting of OoC computational model failures requires systematically distinguishing measurement/experimental artifacts, parameter specification errors, numerical/mathematical issues, and genuine biological model structural gaps — resisting the temptation to immediately assume the most scientifically interesting explanation (a missing biological mechanism) before ruling out more mundane but common causes.
