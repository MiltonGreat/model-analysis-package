# Verdict

**Validation verdict: APPROVE WITH CONDITIONS**
**Risk score: 4 / 10 (MODERATE)**
**Recommendation: APPROVE WITH CONDITIONS**

Authored by NB03 (independent validation). Inherited by NB04 (governance).
The verdict is not re-derived in this summary; it is copied from
`03_evidence/nb03/performance_summary_v2.json`.

## Component points

| Component | Points | Basis |
|---|---|---|
| Performance | 2 / 3 | AUC 0.6458 (investigate band, 1 pt); KS 0.2439 (below floor, 1 pt) |
| Stability | 0 / 2 | PSI not assessable (no date column, LC-A03-DS L3) |
| Calibration | 2 / 2 | Aggregate HL failure: 0 of 4 models pass |
| Fairness | 0 / 3 | Min region-level DI 0.9519 (PASS) |
| Leakage | 0 / 3 | Set-equality removal passed (LC-G1 did not fire) |
| **Total** | **4 / 10** | **MODERATE** |

## What the model may and may not be used for

**May be used for:** Human-led early-warning collections prioritization,
subject to quarterly fairness monitoring and monthly performance monitoring.

**May not be used for:** Fairness-sensitive decisions without further
monitoring; IFRS 9 provisioning (16+ day threshold is a documented scope
restriction, not a defect); Canadian portfolios (U.S. data only); automated
decisions without human oversight (the model is a prioritization aid, not an
automated decision-maker).

## Conditions on the approval

The APPROVE WITH CONDITIONS verdict is conditioned on:

1. Redeveloping the model to meet the pre-registered performance floors
   (AUC ≥ 0.65, KS ≥ 0.30, HL p > 0.05 for ≥ 3 of 4 models). Carried by
   F-03.03, F-03.04, F-03.07.
2. Investigating the counter-intuitive SHAP direction for `debt_to_income`
   (F-03.05). The top-10 SHAP driver moves opposite to credit-risk theory.
3. Validation on Canadian data (LC-A03-DS L1, L2; not in scope of this
   engagement).
4. Walk-forward split implemented, or a documented DCR amendment
   (F-03.06, LC-G6 scope guard; LC-A03-DS L3, LC-A05-MD M1).
5. Post-deployment drift monitoring (PSI is not computable in-sample;
   no temporal validation).

## The one thing the verdict does *not* say

The verdict does not say the model is good. It says the model may be used
**with conditions**, and the conditions are the five above. A reader who
stops at "APPROVE" without reading "WITH CONDITIONS" has misread the verdict.

## Where the verdict lives

- **Authored:** `03_evidence/nb03/performance_summary_v2.json` (`authored_by: "NB03"`).
- **Inherited:** `03_evidence/nb04/compliance_scorecard_v2.json` (`verdict_inherited_from: "NB03"`).
- **Not re-derived:** this summary, and NB04.
- **Full findings:** `04_summary/FINDINGS.md`.
- **Full compliance mapping:** `04_summary/COMPLIANCE.md`.
