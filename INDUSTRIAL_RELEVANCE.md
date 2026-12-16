# Industrial relevance

**Industrial applicability was not demonstrated.** This note explains why the question may matter, not that the study solves it.

## The practical issue

Acceptance and qualification evidence for BESS often combines:

- a measured current, or a quantity derived from it;
- a BMS-reported SOC;
- an energy balance.

If the BMS SOC and the energy balance both depend on the same current measurement, they can agree with each other while sharing the same error. Agreement is then weaker evidence of accuracy than it appears.

## Who may find it useful

| Audience | Possible use of the idea |
|---|---|
| BESS manufacturers and integrators | Check which measurements in a test report are independent of each other |
| BMS developers | Understand which parts of an SOC estimate inherit current-sensor error |
| Commissioning and FAT/SAT engineers | Decide whether an extra reference measurement is justified |
| Due-diligence teams and asset owners | Ask what a drift or energy claim actually rests on |
| AI data-centre infrastructure developers | Consider evidence quality when BESS supports AI load buffering and grid-event response |

## Illustrative sources of independence

These are examples to consider, not a validated procedure:

- a calibrated reference current channel;
- a zero-current rest check;
- a separate capacity test;
- independent energy metering.

Whether any of them is sufficient or proportionate for a given project was not studied.

## Limits of transfer

The study uses an idealised synthetic model. Real systems have voltage- and temperature-dependent estimators, losses, timing effects and sensor errors that are not modelled here. No real-system SOC drift detection or compliance conclusion should be drawn.
