# Battery SOC Drift Assessment: A Case Study in Measurement Dependency

*An independently reviewed synthetic investigation into the limitations of shared-sensor evidence.*

> **Status: release candidate, not yet approved for public visibility.** Findings, limits and withheld material are described below and in [RELEASE_CLEARANCE.md](RELEASE_CLEARANCE.md).

![When SOC Agreement Is Not Enough](assets/fig1-soc-agreement-not-enough.png)

## The question

A battery energy storage system (BESS) qualification test may require that net state-of-charge (SOC) drift stays inside a tolerance. The evidence for that is often a set of recorded quantities: measured current, the BMS SOC estimate and an energy balance.

If those quantities all depend on the same current measurement, does their agreement prove that drift is within tolerance?

## What this case study shows

In a deliberately small synthetic model, **no**. A small, unnoticed current-sensor offset can leave every recorded quantity looking consistent while the true drift is inside tolerance in one case and outside it in another. From the recorded evidence alone, the two cases cannot be told apart.

The study therefore frames the qualification decision as one with three outcomes, **PASS, FAIL or INDETERMINATE**, instead of forcing a verdict the evidence cannot support. The rule abstains (INDETERMINATE) whenever the admissible interval supports both a passing and a failing outcome. The point is a narrow one about evidence sufficiency, not a new way to estimate SOC.

![Shared measurement dependency](assets/fig2-shared-measurement-dependency.png)

## Independent review at a glance

The synthetic study was reviewed adversarially. The review was **AI-assisted** and conducted in a separate session from the pilot, with separately written implementations. It was not blind and is not human certification. The review disposition is **PASS_WITH_LIMITATIONS**.

![Independent review results and limits](assets/fig3-independent-review-results.png)

| Dimension | Review verdict |
|---|---|
| Evidence integrity | PASS_WITH_LIMITATIONS |
| Implementation correctness | PASS_WITH_LIMITATIONS |
| Scientific validity (narrow claim only) | PASS_WITH_LIMITATIONS |
| Novelty | NOT_DEMONSTRATED |
| Industrial applicability | NOT_DEMONSTRATED |

Details: [EVIDENCE_SUMMARY.md](EVIDENCE_SUMMARY.md) and [REVIEW_STATUS.md](REVIEW_STATUS.md).

## What this is not

- Not a complete BESS verification, and not a new BMS.
- Not a new SOC estimation method, and not a general theory of observability.
- Not a demonstration of SOC drift *detection*, and not an identification of its causes.
- Not a demonstration of industrial applicability or novelty.
- Not a test of NVIDIA Test 11 compliance, and not endorsed by, affiliated with or certified by NVIDIA.
- Not independently reproducible from this repository. Implementation and inputs are intentionally withheld.

The full list is in [LIMITATIONS.md](LIMITATIONS.md).

## Why it matters

Commissioning, factory and site acceptance tests, due diligence and asset-owner reviews all rely on recorded evidence. This case study is a reminder to ask which measurements are actually independent before treating agreement as confirmation. See [INDUSTRIAL_RELEVANCE.md](INDUSTRIAL_RELEVANCE.md) and [EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md).

## Independent Technical Evidence Review

VolMax Studio Lab offers focused technical investigations of measurement dependencies, numerical consistency, verification logic and the evidence supporting engineering performance claims.

Engagements are individually scoped according to available data, technical requirements and verification objectives. No accreditation, certification or industrial validation is claimed.

For technical collaboration and project enquiries: [volmax.core@gmail.com](mailto:volmax.core@gmail.com) · [www.volmax-studio.rs](https://www.volmax-studio.rs)

## Repository contents

| File | Purpose |
|---|---|
| [EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md) | One-page summary |
| [INDUSTRIAL_RELEVANCE.md](INDUSTRIAL_RELEVANCE.md) | Who may care and why, with limits |
| [EVIDENCE_SUMMARY.md](EVIDENCE_SUMMARY.md) | Scope, assumptions and reviewed results |
| [LIMITATIONS.md](LIMITATIONS.md) | What was not shown |
| [REVIEW_STATUS.md](REVIEW_STATUS.md) | Review disposition and nature of the review |
| [SOURCES.md](SOURCES.md) | External sources and attribution |
| [RELEASE_CLEARANCE.md](RELEASE_CLEARANCE.md) | Disclosure inventory and release status |
| `assets/` | Three figures, each as SVG and 2x PNG |
| `SHA256SUMS` | Checksums of the files in this repository |

## Disclaimer

This repository summarises a bounded synthetic study. NVIDIA is mentioned only to identify a published qualification criterion that motivated the question; no affiliation, endorsement, accreditation or certification is implied. No open-source licence has been applied; the material is shared for reading, and all rights are reserved.
