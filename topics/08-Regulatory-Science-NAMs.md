# Topic 08: Regulatory Science & NAMs

## Overview
FDA's New Approach Methodologies (NAMs) framework, model qualification pathways, and the regulatory science context shaping how OoC-derived computational models can support drug development and reduced animal testing.

---

### Q1: What are FDA's New Approach Methodologies (NAMs), and how do OoC systems and their associated computational models fit within this evolving regulatory framework?

**A:** New Approach Methodologies (NAMs) is FDA's umbrella term for non-animal-based technologies and approaches — including in vitro assays, organ-on-a-chip/microphysiological systems, and in silico/computational models — that can provide safety, efficacy, and pharmacokinetic information supporting drug development decisions, with growing regulatory and legislative interest (including the FDA Modernization Act 2.0's explicit acknowledgment that non-animal testing methods, including cell-based assays and computer models, may satisfy certain nonclinical testing requirements previously assumed to require animal studies) in reducing reliance on traditional animal testing where scientifically justified alternatives exist.

**How OoC and computational models fit in:**
1. **OoC systems as a generator of human-relevant mechanistic data:** As discussed in Topic 04, OoC systems' use of human cells in physiologically relevant architecture provides a potential advantage over animal models specifically regarding human translational relevance (avoiding cross-species translation uncertainty) — this is a central scientific argument underlying NAMs' regulatory interest in OoC technology
2. **Computational models as the integration and extrapolation layer connecting NAMs data to regulatory-relevant predictions:** Raw OoC experimental data alone typically isn't directly regulatory-decision-ready — the computational modeling layer (PBPK/QSP integration, Topic 04) is what translates chip-scale mechanistic data into the whole-body, clinically-relevant predictions (e.g., predicted human drug exposure, predicted toxicity risk) that actually inform regulatory decisions, making the simulator's modeling work a critical, not peripheral, component of any NAMs-based regulatory argument
3. **NAMs adoption remains gradual and context-dependent, not a wholesale regulatory shift:** Despite genuine regulatory and legislative momentum, NAMs-based approaches are being incorporated incrementally and for specific, well-justified contexts of use (often initially as supplementary/weight-of-evidence data alongside traditional approaches, rather than immediately as complete replacements) — the simulator should maintain realistic, well-calibrated expectations about the current state of regulatory acceptance rather than either dismissing NAMs' genuine regulatory momentum or overstating how fully established/routine NAMs-based regulatory submissions currently are

### Q2: How would you approach building the technical evidence package needed to support a NAMs-based regulatory argument (e.g., that OoC/computational model data can substitute for or supplement a specific traditional animal study) for a specific drug development context?

**A:**
**Evidence package development approach:**
1. **Establish the specific regulatory question and context of use precisely, connecting to Topic 05's credibility framework:** What specific traditional animal study or endpoint is the NAMs-based approach intended to inform, supplement, or replace, and for what specific decision (e.g., informing first-in-human starting dose selection, supporting a specific safety claim)? This precise scoping determines what validation evidence is actually required, directly applying the "context of use" principle from Topic 05's model credibility discussion
2. **Build a validation dataset explicitly connecting OoC/model predictions to known outcomes from the traditional method being supplemented/replaced:** The strongest evidence for a NAMs-based approach's regulatory credibility is direct, well-documented comparison showing the OoC/computational model approach produces predictions consistent with (or, where relevant, explains known limitations of) the traditional animal-based method's results across a reasonably diverse set of test compounds/conditions — this retrospective validation against known cases is typically a necessary (though not always sufficient) foundation for a prospective NAMs-based regulatory argument
3. **Proactive regulatory engagement, analogous to pre-submission strategies in other regulated domains:** Given the evolving and context-dependent nature of NAMs regulatory acceptance, early, direct engagement with the relevant FDA review division (analogous to the Q-Sub pre-submission strategy discussed in the AI Biotech Regulatory/GxP Liaison repository's Topic 08) to discuss the proposed NAMs-based approach and its supporting evidence package before full reliance on it in a formal submission is generally a much lower-risk strategy than presenting a fully-formed NAMs-based argument for the first time in a pivotal regulatory submission
4. **Transparent characterization of the approach's limitations alongside its strengths:** A credible NAMs evidence package should explicitly acknowledge where the OoC/computational model approach's validation evidence is strongest versus where genuine uncertainty or untested applicability domain limits remain (directly connecting to Topic 05's applicability domain discussion) — an evidence package that only presents supporting evidence without acknowledging genuine limitations is both less scientifically credible and more likely to face regulatory pushback than one that transparently frames its evidentiary strengths and remaining gaps

### Q3–Q14: (Representative additional topics)
- FDA Modernization Act 2.0 and its practical implications for NAMs regulatory pathway development
- ICH guidance documents relevant to computational model use in regulatory submissions
- Comparative analysis of NAMs regulatory acceptance across FDA, EMA, and other major regulatory bodies
- Case studies of successful (and less successful) NAMs-based regulatory submissions in the field to date
- The 3Rs framework (Replacement, Reduction, Refinement) and its relationship to NAMs/OoC regulatory strategy
- Building consortium/industry-wide validation datasets to accelerate NAMs regulatory acceptance broadly
- Qualification pathways for specific computational tools/models as regulatory-accepted methodologies (e.g., FDA's Biomarker Qualification or similar model-specific qualification programs)
- Managing the tension between rapid NAMs technology innovation and the necessarily more conservative pace of regulatory science evidence accumulation
- Cross-functional collaboration between simulator/modeling teams and regulatory affairs functions on NAMs strategy
- Publication and pre-competitive data sharing strategies supporting broader field-wide NAMs regulatory credibility

---

## Summary
NAMs regulatory science represents a genuine, evolving opportunity for OoC-derived computational models to inform drug development and reduce animal testing reliance, but requires the simulator to build rigorous, context-of-use-appropriate validation evidence and engage regulatory strategy proactively rather than assuming NAMs-based approaches are already routinely accepted without dedicated evidentiary and strategic investment.
