# Executive summary

## One-sentence result

In a bounded synthetic model, agreement between SOC-related quantities that depend on the same current measurement did not, by itself, establish whether net SOC drift was inside a stated tolerance.

## Why the question arose

A published BESS qualification test for SOC drift and energy management under combined missions asks that net SOC drift stay within ±5% of usable capacity, excluding declared demand-response events. Verifying that from recorded data raises a practical question: how independent are the recorded quantities?

## What was done

1. A small synthetic 24-hour model was built with a normalised charge-accounting view of a battery under a combined mission profile.
2. A three-valued decision rule (PASS / FAIL / INDETERMINATE) was applied to the recorded evidence under a declared bound on current-sensor offset. The rule abstains whenever the admissible interval supports both a passing and a failing outcome.
3. The work was reviewed adversarially (AI-assisted review, separate session, separately written implementations), including reviewer-designed counterexamples and seeded code defects.

## What was found

- Within the declared model, different true drift outcomes were compatible with identical recorded evidence. A decision rule that abstains when the evidence cannot separate them was exact within that model.
- The review reproduced the outputs exactly, and recorded 17 findings (0 critical, 3 major).
- Outside the declared model the rule produced false PASS and false FAIL outcomes in reviewer-designed cases.
- The pilot's own controls were weak at catching code defects: 3 of 19 non-equivalent seeded defects survived all of them.

## Disposition

**PASS_WITH_LIMITATIONS.** Novelty and industrial applicability were **not demonstrated**.

## What it does not claim

SOC drift detection, identification of drift causes, compliance with any NVIDIA test, a new SOC estimator, a new BMS, or a general theory. See [LIMITATIONS.md](LIMITATIONS.md).

## Takeaway

When several estimates share a sensor, ask what would add independent evidence, and consider reporting "indeterminate" instead of a verdict the evidence cannot support.
