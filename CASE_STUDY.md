# Case study: what SOC drift evidence can and cannot establish

This is the full technical write-up. [README.md](README.md) is the two-minute version.

## 1. Summary

A BESS acceptance test often asks whether net state-of-charge (SOC) drift over a long mission stays inside a tolerance. The evidence is usually a set of recorded quantities. This case study examines what such evidence can establish when the quantities share one current measurement. It uses a deliberately small synthetic model and an adversarial review of that model.

1. Agreement between SOC, charge count and energy balance is not evidence of accuracy if all three are built from the same current signal. They have different units and scales, so their errors are not numerically identical, but they share one error source and can move together.
2. A constant current offset integrates into a drift error that grows with time. Comparisons among outputs that all rest on that one measurement cannot isolate it; an independent reference can.
3. Under the conservative bounded-error decision rule adopted in this study, a PASS is justified only if the whole interval lies inside the tolerance and the assumptions behind the interval hold. When the interval overlaps the boundary, INDETERMINATE is the supported result. This is the rule of this study, not a universally mandatory industrial rule.
4. The way "declared DR events" are excluded can change a verdict on the same data.
5. The pilot's own controls all passed, yet they could not detect three implementation defects that a reviewer seeded on purpose.

All of this is shown on a bounded synthetic model. Section 8 states what is not claimed.

## 2. The engineering problem

NVIDIA's published DSX BESS qualification material includes Test 11, "SOC Drift and Energy Management Under Combined Missions". As published, it asks for a long mission with AI-load buffering, demand-response (DR) events and a grid disturbance. The pass criteria are net SOC drift within ±5% of usable capacity excluding declared DR events, operation inside a declared SOC window, and explicit de-prioritisation near reserve thresholds. The deliverables include time-series plots, an energy balance table, a state diagram and an event log.

Drift is computed from recorded data. If the SOC figure, the charge count and the energy balance all derive from one current measurement, then an agreement among them says less than it appears to. This study uses the ±5% tolerance as the acceptance criterion. It does not test compliance with Test 11.

**Established background.** The propagation of measurement uncertainty and its role in conformity assessment are established metrology; JCGM 106:2012 is a standard reference (see section 9). This case study does not claim novelty there. It is a worked, reviewed example of how a shared measurement dependency, unstated assumptions and weak software controls affect whether a decision is justified.

## 3. What was studied

- A synthetic 24-hour mission in normalised charge accounting, with AI-load buffering, DR events, a grid-disturbance element and a reserve floor.
- Charge accounting with an ideal, normalised voltage, unit coulombic efficiency and no losses. Usable capacity is a usable charge capacity (A·h). In real batteries charge-based SOC accounting and energy-based accounting are not generally interchangeable: voltage varies with SOC, current and temperature, efficiencies are below one, and charge capacity and energy capacity both depend on conditions. The model removes those differences on purpose, so that the effect of the shared current measurement can be seen alone.
- A BMS SOC that integrates the same measured current as the charge count, which is the shared dependency under study.
- A constant current offset, within a declared bound, as the only unknown.
- A three-valued decision rule (PASS, FAIL, INDETERMINATE) and exact arithmetic.

A synthetic model was chosen because the true drift is known exactly, so a verdict can be judged right or wrong. The exact bounds, the scenario construction, the implementation and the traces are not published.

The model and its controls were then reviewed adversarially. The review was AI-assisted and ran in a separate session from the pilot. It used separately written implementations, reviewer-designed counterexamples and seeded code defects.

## 4. Findings

![Measurement dependency](assets/fig1-measurement-dependency.png)

### Finding 1. Outputs that share a sensor agree for the wrong reason

- **Examined:** which recorded quantities in a drift test depend on the same current measurement.
- **Found:** the charge count, the current-integrating part of the BMS SOC and the energy balance are all computed from the same measured current, so a constant offset δ enters each of them. They share one error source, the integral of δ over time, but their errors are not identical: they have different units and scale factors.
  - Charge count: error δ · t, in A·h.
  - BMS SOC: error δ · t / C_BMS, a fraction, where C_BMS is the capacity the BMS normalises by (often the nominal or configured capacity).
  - Energy balance: error ∫ V(t) · δ dt, in Wh. This reduces to V · δ · t only if the voltage is constant; in general it depends on the voltage the offset current flows at.
  - The synthetic model uses normalised charge accounting, so these unit differences do not arise in it. They matter in real systems.
- **Why it matters:** drift expressed relative to usable capacity is ΔSOC = δ · T / C_usable: linear in time and inversely proportional to usable capacity. This equals the error in a BMS SOC only if C_BMS equals C_usable. If the BMS normalises by nominal capacity and usable capacity is smaller (for example 90% of nominal), the same charge error is a larger fraction of usable capacity than the BMS SOC shows, by the factor C_nominal / C_usable. A comparison between such outputs checks consistency, not current accuracy.
- **Decision affected:** accepting "SOC, Coulomb count and energy balance agree" as evidence that drift is inside tolerance.
- **What would address it:** at least one quantity that does not pass through the same sensor: a calibrated reference current channel (zero and span), an independent energy meter, or a zero-current rest check.
- **Caveat:** real estimators may also use voltage, temperature or other inputs, and a real system may have independent cross-checks. How far its outputs depend on one current measurement has to be established for that system; the dependency can be partial.

![Uncertainty interval versus acceptance tolerance](assets/fig2-uncertainty-vs-tolerance.png)

### Finding 2. A verdict is justified only by the position of the whole interval

- **Examined:** which verdicts are justified when the only unknown is a bounded constant offset.
- **Found:** the reported drift, expressed relative to usable capacity, carries an interval of half-width equal to the offset bound times the duration, divided by usable capacity. Under the decision rule adopted here, PASS is justified when the whole interval is inside the tolerance, FAIL when it is entirely outside, and INDETERMINATE when it overlaps the boundary. In the synthetic study, a narrow declared bound gave PASS and a wider one gave INDETERMINATE, because offsets inside the wider bound were compatible with both outcomes.
- **The decision rule is a choice.** PASS / FAIL / INDETERMINATE is the conservative bounded-error rule adopted in this study. It is not a universally mandatory industrial decision rule. Other acceptance rules exist, depending on the agreed risk allocation, how the uncertainty is treated and the applicable specification (JCGM 106 discusses the options). The tolerance is treated as a closed band, [−5%, +5%]: an interval that touches a boundary is not outside it, so it is INDETERMINATE rather than FAIL, and an interval ending exactly on the boundary is still inside.
- **What the offset bound must be.** The bound used in the rule has to be a justified deterministic bound on a constant offset, supported by calibration and zero-current evidence. It is not the same thing as a manufacturer's general accuracy specification, which can combine gain, offset, linearity, temperature and drift terms on a stated basis, and it is not a statistical uncertainty interval (for example a standard uncertainty with a coverage factor), which does not bound the error with certainty. A datasheet figure can be used only with a stated argument that it bounds the constant offset.
- **Why it matters:** under this rule a sensor specification becomes a decision. If the half-width is larger than the margin to the tolerance, the test cannot be conclusive however carefully it is run.
- **Decision affected:** whether a given test, with the given instrumentation, can produce a conclusive PASS at all, and whether to report INDETERMINATE instead of forcing a verdict.
- **What would address it:** establish and justify the offset bound, compute the interval before the test, and agree the decision rule with the owner of the acceptance criterion. If the interval is too wide, add independent evidence rather than repeat the test.
- **Illustrative versus actual:** the three cases in Figure 2 are illustrations of the rule. In the synthetic study the FAIL branch was never reached on the study's own trace, so detection of drift outside tolerance was not demonstrated.

### Finding 3. A PASS depends on assumptions the records cannot test

- **Examined:** whether the rule could be broken. The reviewer built 42 counterexamples, including cases outside the declared model.
- **Found:** 32 were correct, 1 was a correct abstention, 8 gave a false PASS and 1 a false FAIL. The false PASS cases arose when the actual offset exceeded the declared bound, when usable capacity was far below the assumed value, when a hidden energy source acted for a limited time, and when a hidden load mirrored the trace. In one family, an offset, a hidden source and a capacity error produced identical records and identical outputs. In a separate case, an initial SOC error left the drift verdict correct while the true minimum SOC went below the reserve level unnoticed.
- **Why it matters:** the interval covers only the mechanism that was declared. Other mechanisms leave the records unchanged, so nothing inside the test can signal that the assumption failed.
- **Decision affected:** treating a PASS as unconditional, and treating a drift PASS as evidence about window or reserve compliance.
- **What would address it:** report PASS as conditional on a written assumption list (source of the offset bound, measured usable capacity, losses, timing alignment, attribution of DR energy), and use an independent absolute SOC anchor for window and reserve checks.
- **Reading the numbers:** these counts come from selected reviewer-designed cases. They are not failure rates.

### Finding 4. "Excluding declared DR events" has more than one reading

- **Examined:** how the choice of excluded DR energy and its time window affects the verdict.
- **Found:** on the same synthetic trace the verdict was PASS when the delivered DR energy was excluded, and FAIL when the requested energy was excluded or when nothing was excluded. Separately, when the declared DR windows were displaced by a few minutes in one direction, the verdict became a false FAIL.
- **Why it matters:** the excluded energy is of the same order as the tolerance, so the convention decides the outcome. As paraphrased here, the criterion does not say which convention applies; the full specification may.
- **Decision affected:** how the event log and the energy balance table are built, and what counts as "declared".
- **What would address it:** agree the convention with the owner of the applicable test specification before the test, and state it in the report. One candidate convention is to exclude the measured delivered DR energy inside time-synchronised event windows, and to check that measurement and event-log timestamps agree. This is an engineering proposal, not a universal requirement: the specification may define it differently. Where the convention is not settled, report the verdict under the alternatives as well.

![Seeded defects](assets/fig3-seeded-defects.png)

### Finding 5. Passing controls did not show the script was checked

- **Examined:** whether the pilot's 17 controls would notice an implementation mistake. The reviewer inserted 20 single-point defects, one at a time, into copies of the code.
- **Found:** 16 were caught. Three non-equivalent defects were not, and a fourth was behaviourally equivalent to the original. The three are in the table above and in Figure 3. They are **deliberately seeded defects. They are not defects found in the original implementation**, which matched an independent re-implementation exactly. Of the 17 controls, 2 were constants and 1 was an identity.
- **Why it matters:** "all controls pass" was offered as support for correctness. Controls that compare labels instead of magnitudes, or that use a tolerance wider than the effect they should detect, pass whether the code is right or not.

Observed results are what the mutation test recorded. Potential consequences are reasoning about other conditions and were not observed.

| Seeded defect | Observed in the mutation test | Potential consequence under other conditions (not observed) | Missing test coverage |
|---|---|---|---|
| Capacity normalisation removed from the interval half-width | Survived all 17 controls. Changed the interval endpoints (narrower) but not the verdicts. The controls compared verdict labels, not endpoints | Interval narrower than it should be when usable capacity is below the reference value, so an INDETERMINATE case could be reported as PASS | Assert interval width against a hand calculation, with usable capacity different from nominal |
| Different integration rule (left-hand sum instead of trapezoid) | Survived all 17 controls. Changed the numerical integration results in the real-data reproduction slightly, within the control tolerance | Could matter for coarse sampling or fast power ramps such as AI-load buffering | Tolerance derived from the required accuracy, plus a ramped input where the rules differ |
| Reserve threshold shifted slightly | Survived all 17 controls. Changed the final SOC, the delivered DR charge and the discharged charge. No control crosses the reserve boundary | In other missions, de-prioritisation could start at a SOC other than the declared one while the drift check still passes | A case that crosses the reserve boundary, asserting the SOC at which the transition occurs |

- **Decision affected:** how much trust to place in an automated acceptance-calculation script or test bench.
- **What would address it:** a seeded-defect check of the script itself, assertions on intermediate quantities, tolerances derived from the required accuracy, and no constant or identity checks counted as controls.

## 5. Implications for Acceptance Test Design

| Finding | Question for your test design | Recommended verification check |
|---|---|---|
| 1. Shared dependency | Which of my SOC, charge and energy figures pass through the same current sensor? | Draw the dependency map. Add an independent reference: calibrated reference current channel, independent energy meter, zero-current rest check |
| 2. Interval versus tolerance | Can this test, with this instrumentation, give a conclusive PASS under the agreed decision rule? Is my offset bound justified, or is it only a datasheet accuracy figure? Is that figure a percentage of reading or of full scale? | Compute the interval before the test. Justify the offset bound from calibration and zero-current evidence. Resolve the basis of the accuracy figure. Log the zero-current offset before and after. Agree the decision rule |
| 3. Conditional PASS | What does my PASS rest on? | Write the assumption list. Measure usable capacity at test conditions. Report PASS as conditional |
| 3. Drift is not window or reserve | Does a drift PASS say anything about the SOC window or the reserve? | Independent absolute SOC anchor, and separate checks for window and reserve |
| 4. DR exclusion | What exactly is excluded as a declared DR event, and does the applicable specification say? | Agree the convention with the specification owner. One candidate: delivered, measured energy in time-synchronised windows. State the convention and show the alternatives |
| 5. Weak controls | Would my verification script notice if it were subtly wrong? | Seeded-defect check. Assert intermediate quantities and boundary cases. Remove constant and identity controls |

**Illustrative arithmetic, not a parameter of this study.** Here 1 C is the current that would charge or discharge the nominal capacity in one hour (for a 100 Ah battery, 1 C is 100 A). Assumptions: the offset is constant throughout the 24 hours, and capacities are charge capacities in A·h (nominal charge capacity, and usable charge capacity taken as 90% of it). An offset of 0.0005 C, which is 0.05% of the 1 C current, integrates over those 24 hours to 0.0005 × 24 = 0.012 of nominal charge capacity, 1.2%. Relative to the usable charge capacity that is about 1.3%, more than a quarter of a ±5% budget, from an error nobody saw. A time-varying offset, or an energy-based capacity, would change the result.

Whether an accuracy figure is a percentage of reading or of full scale decides whether it can behave as an offset. A gain error g scales the measured current, so the integrated error is g times the signed integral of the true current, that is, g times the net charge transferred over the mission. How much of it cancels therefore depends on the signed current integral and on the mission profile: a mission that ends near its starting SOC has a small net charge and the gain error largely cancels, while a mission with a large net charge or discharge, or a gain that differs between charge and discharge directions, does not cancel in the same way. In the synthetic mission a gain error of about 0.2% of reading moved net drift negligibly; that is a result for that mission only.

## 6. What was checked and held

Several things were verified and were not a problem: units and sign convention, the integration of measured data against exact references, alignment of the time grid across meters in the public dataset used, and the exactness of the decision-rule arithmetic against an independent re-implementation. The weaknesses above concern what the evidence can support and how well the controls test the code, not arithmetic slips.

## 7. A scoped evidence-review engagement

VolMax Studio Lab offers independent technical evidence review: focused investigation of measurement dependencies, numerical consistency, verification logic and the evidence behind engineering performance claims.

**What you supply**

- The acceptance test procedure, or the relevant section of the specification.
- The instrumentation list with accuracy specifications and calibration records.
- Recorded data for the test or a representative day: current, voltage, SOC, power, state and event logs.
- The scripts or calculation sheets that produce the verdict.
- Your declared assumptions: usable capacity, DR event definitions, reserve and window settings.

**What VolMax delivers**

- A measurement dependency map showing which outputs are independent and which are not.
- An uncertainty-to-decision analysis showing which verdicts the evidence supports.
- An adversarial review of the verification scripts, including seeded-defect checks.
- A written report in which each finding states what was examined, what was found, why it matters, which decision it affects and which check would address it.
- A clear statement of scope and limits.

Engagements are scoped individually. Customer data is handled under an agreement agreed beforehand. The service is not certification, not an accredited assessment and not a statement that a system complies with any test. Contact: [volmax.core@gmail.com](mailto:volmax.core@gmail.com) · [www.volmax-studio.rs](https://www.volmax-studio.rs)

## 8. Scope and limits

- The study uses a **bounded synthetic model**. It makes no quantitative statement about real systems.
- **SOC drift detection was not demonstrated.** The FAIL branch was not reached on the study's own trace, and causes of drift were not identified.
- **Novelty is not claimed.** Offset integration, uncertainty propagation and conformity assessment under uncertainty are established (JCGM 106:2012). The contribution is a worked, reviewed example of how shared measurement dependency, assumptions and weak software controls affect whether a decision is justified.
- **Industrial applicability and validation are not demonstrated.** Nothing here is certified.
- **NVIDIA Test 11 compliance was not established.** NVIDIA is cited only for a published criterion. No affiliation, endorsement, accreditation or certification is implied.
- The review was **AI-assisted**, ran in a separate session, and used separately written implementations. It was **not blind** and is **not human certification**. The timing of the pilot's pre-registration is self-attested.
- A public dataset was used only to reproduce numbers for the integration and unit checks. That was **numerical reproduction only**, and no conclusion about real equipment follows.
- The model does not cover losses, auxiliary loads, rest-period behaviour, temperature effects or voltage-dependent estimators. These matter in real systems.
- This repository is **not a reproduction package**. Implementation, exact bounds, scenario construction, traces and review scripts are withheld, so the figures cannot be re-run from here.

## 9. Sources and rights

- JCGM 106:2012, *Evaluation of measurement data – The role of measurement uncertainty in conformity assessment*, Joint Committee for Guides in Metrology, DOI [10.59161/JCGM106-2012](https://doi.org/10.59161/JCGM106-2012). Cited as established background only.
- NVIDIA DSX facilities infrastructure documentation, BESS qualification tests, Test 11: <https://docs.nvidia.com/dsx/facilities-infra/bess/qualification-tests>. Paraphrased only; nothing is copied.
- Crawford, A. and Thompson, J., *Grid-Scale BESS Operational Datasets for Battery Modeling Research*, Zenodo, v1, 25 September 2026, DOI [10.5281/zenodo.22947521](https://doi.org/10.5281/zenodo.22947521), licensed CC BY 4.0. The dataset is not redistributed here.

No open-source licence has been applied. The material is shared for reading, and all rights are reserved.
