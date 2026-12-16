# Limitations

Read these before relying on any statement in this repository.

## Scope of the result

- The result concerns a **bounded synthetic model**. It says nothing quantitative about real BESS.
- It holds **only under the declared assumptions**, including a constant current-offset bound. Outside them the decision rule produced both false PASS and false FAIL outcomes in reviewer-designed cases.
- The model is idealised: ideal voltage, unit coulombic efficiency, no losses, and a BMS SOC that integrates the same current as the charge count.

## What was not demonstrated

- **SOC drift detection.** The FAIL branch was not reached on the study's own trace.
- **Identification of causes** of drift or of any discrepancy.
- **Industrial applicability.** Not demonstrated, and not assessed on real systems.
- **Novelty.** Not demonstrated. No new SOC estimator, BMS or general theory of observability is claimed.
- **NVIDIA Test 11 compliance.** Not established. NVIDIA is cited only to identify a published criterion that motivated the question.

## Quality of the work itself

- Pilot controls had limited discriminating power; 3 of 19 non-equivalent seeded defects survived all of them.
- The timing of the pilot's pre-registration is self-attested and was not independently anchored.
- Review counts describe selected reviewer-designed cases, not field failure probabilities.

## Nature of the review

- The review used **separately written implementations** but was **not a blind review** and **not human certification**. It was AI-assisted and conducted in a separate session from the pilot.
- A numerical reproduction of figures from a public dataset was **numerical reproduction only**. No real-system conclusion follows from it.

## Reproducibility

This repository is **not a reproduction package**. Implementation, inputs, traces and review scripts are withheld, so third parties cannot re-execute the study from here. Reported numbers are statements by the authors, supported by an internal review record that is not public.

## Affiliation

No NVIDIA endorsement, affiliation, accreditation or certification is implied.
