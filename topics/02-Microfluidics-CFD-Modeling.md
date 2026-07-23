# Topic 02: Microfluidics & CFD Modeling

## Overview
Shear stress characterization, transport phenomena, and computational fluid dynamics approaches for modeling flow and mass transport within chip-scale microfluidic geometries.

---

### Q1: Why is shear stress a critical design/modeling parameter in OoC systems, and how do you compute it for a given channel geometry and flow rate?

**A:** Shear stress — the frictional force per unit area exerted by flowing fluid on the channel wall/cell surface — is a critical parameter because many cell types (particularly endothelial cells) are directly mechanosensitive: physiologically appropriate shear stress promotes healthy phenotype and barrier function, while inappropriate shear (too high, too low, or non-physiological flow patterns) can induce pathological cell responses, confounding the intended disease/drug-response readout with a shear-artifact response.

**Computation for simple geometries (analytical):**
For fully-developed laminar flow in a rectangular microchannel (the most common OoC channel geometry), wall shear stress can be approximated analytically:
```
τ_wall ≈ 6μQ / (wh²)   (for a wide, shallow channel where w >> h)

where:
μ = fluid dynamic viscosity
Q = volumetric flow rate
w = channel width
h = channel height
```
This approximation is valid for simple straight-channel geometries with fully-developed laminar flow (low Reynolds number, typical for microfluidic scales) — the simulator should always verify the Reynolds number is indeed in the laminar regime (Re << 2000, and in practice usually Re << 1 for most OoC applications given the small length scales) before applying this simplified formula.

**Computation for complex geometries (numerical/CFD):**
For chip geometries with more complex features (channel junctions, membrane pores, cell-induced surface topology, non-rectangular cross-sections), analytical formulas are insufficient and full CFD simulation (solving the Navier-Stokes equations numerically, typically via finite element or finite volume methods) is required to accurately characterize the spatially-varying shear stress field — this is standard practice for any chip design where cells experience non-uniform or geometrically complex flow conditions, which is the common case for realistic OoC designs beyond simple straight channels.

**Simulator's design role:** Shear stress modeling isn't just descriptive/post-hoc — it's frequently used prospectively during chip design to select flow rates and channel geometry that will deliver a target physiological shear stress range for the specific cell type/organ being modeled (e.g., matching native vascular shear stress for an endothelial-lined channel), making CFD modeling an integral part of the chip design process, not solely an analysis tool applied after fabrication.

### Q2: How would you model solute transport (e.g., a drug compound and its metabolites) through a multi-compartment OoC device, accounting for both convective flow and diffusive/membrane transport?

**A:**
**Governing physics:** Solute transport in a flowing microfluidic system is governed by the convection-diffusion equation:
```
∂C/∂t + u·∇C = D∇²C + R(C)

where:
C = solute concentration
u = fluid velocity field (from the CFD solution, Q1)
D = diffusion coefficient
R(C) = reaction/consumption/generation term (e.g., metabolic clearance by cells)
```

**Multi-compartment modeling approach:**
1. **Coupled channel-membrane-tissue compartment structure:** A typical OoC has a flowing vascular/media channel, a porous membrane, and a tissue/cell compartment — each requiring appropriately different transport treatment: full convection-diffusion in the flowing channel, membrane transport typically modeled via an effective permeability coefficient (rather than resolving flow through individual membrane pores, which is usually computationally unnecessary detail for practical purposes) governing flux between compartments, and diffusion-dominated (often convection-negligible, given typically much slower interstitial flow) transport within the tissue compartment
2. **Reaction terms coupling to the biological model:** The R(C) term connects the transport model to the cell-scale biological model (Topic 03) — e.g., hepatocyte drug metabolism consuming parent compound and generating metabolite, requiring the transport and biological models to be solved as a coupled system (the biological model's output — a metabolic rate — feeds into the transport equation's reaction term, while the transport model's output — local concentration — feeds into the biological model's rate calculations, an inherently two-way coupling)
3. **Choosing appropriate model reduction/simplification level:** Full 3D CFD-coupled transport simulation is computationally expensive and often unnecessary for many practical modeling purposes — a well-designed simulator practice distinguishes when full spatially-resolved simulation is genuinely needed (e.g., characterizing spatial concentration gradients relevant to zonation-dependent hepatocyte function) versus when a well-parameterized compartmental (lumped-parameter) model, treating each chip compartment as a well-mixed volume connected by transport/exchange terms, provides adequate fidelity at dramatically lower computational cost — this reduction decision should be explicitly justified against the specific biological question being addressed, not defaulted to either extreme

**Validation consideration:** Transport model predictions (e.g., predicted concentration-time profiles in each compartment) should be validated against experimentally measurable data (e.g., LC-MS/MS-measured compound concentrations sampled from specific chip outlets/compartments) wherever feasible — a transport model that hasn't been validated against at least basic tracer/inert-compound transport data carries substantial risk of undetected error propagating into downstream biological predictions.

### Q3–Q16: (Representative additional topics)
- Reynolds number and laminar flow regime characterization for typical OoC length/velocity scales
- Péclet number and its role in determining convection- vs. diffusion-dominated transport regimes
- Finite element vs. finite volume CFD method trade-offs for microfluidic chip simulation
- Meshing strategy and mesh convergence verification for chip-geometry CFD models
- Membrane permeability characterization methodology (experimental measurement informing model parameters)
- Non-Newtonian fluid behavior considerations for blood-mimicking or viscous culture media
- Bubble/air entrapment modeling and its practical relevance to chip operation troubleshooting
- Concentration gradient/zonation modeling for organ systems with known functional gradients (e.g., liver lobule zonation)
- Coupled fluid-structure interaction modeling for mechanically active chips (lung stretch, cardiac contraction)
- Open-source and commercial CFD software landscape for microfluidic simulation (COMSOL, OpenFOAM, custom solvers)
- Computational cost/accuracy trade-offs and when reduced-order transport models are appropriate
- Validating CFD-predicted flow/shear fields against experimental flow visualization (particle imaging velocimetry)

---

## Summary
Microfluidics and CFD modeling provide the physical transport foundation coupling chip engineering to biological response — the simulator must both accurately characterize the physical microenvironment (shear, concentration gradients) cells experience and appropriately couple this transport physics to the biological models (Topic 03) that predict cell/tissue response, choosing a model fidelity level justified by the specific biological question at hand.
