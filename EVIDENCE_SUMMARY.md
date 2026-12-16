# Evidence summary

This summary gives enough scope, assumptions and results to interpret the public claims. It deliberately omits the implementation, parameter values, thresholds and traces.

## Scope

A bounded synthetic study of one evidence problem: whether recorded quantities that share a current measurement can support a SOC drift decision. It is inspired by a published NVIDIA DSX BESS qualification criterion but is not a test of it.

## Model assumptions (high level)

- Synthetic 24-hour mission, one-minute resolution, normalised charge accounting.
- Combined mission elements: AI-load buffering, demand-response events, a grid-disturbance element and a reserve floor.
- Ideal voltage, unit coulombic efficiency, no losses.
- The BMS SOC is the integral of the same measured current as the charge count (a deliberate shared dependency).
- A declared constant current-offset bound. Other error mechanisms are outside the model.
- Exact rational arithmetic, so results are not subject to floating-point noise.

## Decision rule

A three-valued rule (PASS / FAIL / INDETERMINATE) propagates the declared offset bound to a drift interval and compares it with the ±5% tolerance taken from the published criterion. The rule abstains (INDETERMINATE) whenever the admissible interval supports both a passing and a failing outcome, that is, whenever it overlaps both the inside and the outside of the tolerance.

## Results within the declared model

- Different true offsets, all inside the declared bound, were compatible with identical recorded evidence yet led to different true drift outcomes.
- The rule's outputs were reproduced exactly by a separately written implementation (60,516 decision comparisons, no disagreement).
- The FAIL branch was not reached on the study's own trace, so detection of drift outside tolerance was not demonstrated.

## Review results

| Item | Result |
|---|---|
| Findings recorded | 17 (0 critical, 3 major, 6 moderate, 4 minor, 4 informational) |
| Reviewer-designed probes | 42: 32 correct PASS, 8 false PASS, 1 false FAIL, 1 abstention |
| Seeded code defects | 16 of 19 non-equivalent defects detected; 3 survived all 17 pilot controls |
| Pilot controls | 17 reported as passing; several had limited discriminating power |
| Disposition | PASS_WITH_LIMITATIONS |

Probe counts describe selected reviewer-designed cases. They are not field failure probabilities.

The three major findings concerned weak controls, the lack of demonstrated drift detection, and the PASS verdict being unsound if the declared bound is misdeclared or other error mechanisms exist.

## Real-data component

A numerical reproduction of figures from a public dataset (see [SOURCES.md](SOURCES.md)) was part of the review. It was a numerical reproduction only; no conclusion about the cause of any discrepancy is drawn, and no data is redistributed here.

## Not independently reproducible from this repository

Implementation, inputs and review scripts are withheld. These numbers are reported, not offered for re-execution.
