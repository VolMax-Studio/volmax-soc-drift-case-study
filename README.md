# Battery SOC Drift Assessment: A Case Study in Measurement Dependency

*An independently reviewed synthetic investigation into the limitations of shared-sensor evidence.*

> **Status:** public research case study. Synthetic model, AI-assisted review, not an industrial validation.

![When SOC Agreement Is Not Enough](assets/fig1-measurement-dependency.png)

## The problem

A BESS acceptance test may ask that net state-of-charge (SOC) drift stay inside a tolerance. The evidence is usually recorded quantities: measured current, a BMS SOC estimate and an energy balance. If they all depend on one current sensor, their agreement says little about accuracy. A constant offset enters every one of them, as charge in A·h, as a SOC fraction and as energy in Wh. The errors differ in unit and scale, but they share one cause and integrate into drift together.

## What an engineer can take from it

- Agreement between outputs that share a sensor checks consistency, not accuracy. Their errors differ in units and scale but share one source.
- A constant current offset δ integrates to a drift of δ · T / C_usable relative to usable capacity. It grows with time and with smaller usable capacity, and it is larger than a SOC figure normalised by nominal capacity would show.
- Under the conservative bounded-error rule adopted in this study, PASS is justified only if the whole uncertainty interval is inside the tolerance, and INDETERMINATE is the supported result when it overlaps the boundary. This is the study's rule, not a universal industrial one, and the offset bound must be a justified bound, not just a datasheet accuracy figure.
- "Excluding declared DR events" can be read several ways, and on the same data they can give different verdicts.
- A control suite can pass completely and still be unable to detect a changed capacity normalisation, integration rule or reserve threshold.

Each point is developed in [CASE_STUDY.md](CASE_STUDY.md), with the evidence, the affected decision and a recommended check. The section **Implications for Acceptance Test Design** maps every finding to a question and a verification step.

## Independent Technical Evidence Review

VolMax Studio Lab offers focused technical investigations of measurement dependencies, numerical consistency, verification logic and the evidence supporting engineering performance claims. Engagements are individually scoped. What a customer supplies and what is delivered is described in [CASE_STUDY.md](CASE_STUDY.md#7-a-scoped-evidence-review-engagement).

Contact: [volmax.core@gmail.com](mailto:volmax.core@gmail.com) · [www.volmax-studio.rs](https://www.volmax-studio.rs)

## Scope and limits

This is a bounded synthetic model reviewed by an AI-assisted, non-blind review (not human certification). Uncertainty propagation and conformity assessment are established metrology (JCGM 106:2012). It does not demonstrate SOC drift detection, novelty, industrial applicability or industrial validation, and it is not a test of NVIDIA Test 11 compliance. NVIDIA is cited only for a published criterion; no affiliation or endorsement is implied. Implementation, exact parameters and traces are withheld, so this repository is not a reproduction package. Full list: [CASE_STUDY.md](CASE_STUDY.md#8-scope-and-limits).

No open-source licence has been applied. All rights reserved.
