# Compliance

The compliance scorecard (`03_evidence/nb04/compliance_scorecard_v2.json`)
maps the validation findings to four regulatory frameworks. This summary is
one row per framework.

Authored by NB04. Inherits the verdict from NB03. Does not re-derive it.

## Summary

| Framework | Compliant | Partially Compliant | Non-Compliant |
|---|---|---|---|
| OSFI E-23 | 1 | 3 | 0 |
| SR 11-7 | 2 | 1 | 0 |
| ECOA / Regulation B | 2 | 1 | 0 |
| IFRS 9 | 0 | 0 | 1 |

## OSFI E-23

| Section | Status | Gap |
|---|---|---|
| §3 Conceptual Soundness | PARTIALLY COMPLIANT | SHAP reversal for `debt_to_income` (F-03.05); no model meets all criteria (F-03.07) |
| §3 Model Performance | PARTIALLY COMPLIANT | KS below floor (F-03.03); aggregate HL failure (F-03.04) |
| §4 Data Quality and Limitations | PARTIALLY COMPLIANT | No temporal validation (LC-A03-DS L3); snapshot-horizon limitation (L4) |
| §5 Model Risk Governance | COMPLIANT | Verdict inheritance and component provenance verified |

## SR 11-7

| Section | Status | Gap |
|---|---|---|
| §III Model Development | COMPLIANT | Method, data, and assumptions documented |
| §IV Model Validation | COMPLIANT | Independent validation; conceptual soundness checked; findings recorded |
| §V Ongoing Monitoring | PARTIALLY COMPLIANT | No temporal validation; PSI not computable in-sample |

## ECOA / Regulation B

| Section | Status | Gap |
|---|---|---|
| Disparate Impact | COMPLIANT | Region-level DI 0.9519, passes 4/5ths floor |
| Residual Risk Note | PARTIALLY COMPLIANT | Fairness PASS is statistically weak (36 defaults across 2,000 rows) |
| Adverse Action | COMPLIANT | Model is a prioritization aid, not an automated decision-maker |

## IFRS 9

| Section | Status | Gap |
|---|---|---|
| §5.5 Expected Credit Loss | NON-COMPLIANT | 16+ day threshold vs 30+ day Stage 3 requirement; documented scope restriction, not a defect |

## The one compliance finding that matters most

OSFI E-23 §3 Conceptual Soundness is PARTIALLY COMPLIANT because of two
findings: the SHAP reversal for `debt_to_income` (F-03.05) and the absence of
a model that meets all pre-registered criteria (F-03.07). Both are HIGH
findings, both are open, and both are conditions on the APPROVE WITH
CONDITIONS verdict. A reader who is looking at the compliance status should
start here.

## What the compliance scorecard does not say

The scorecard does not say the model is non-compliant. It says the model is
partially compliant with OSFI E-23 and SR 11-7, compliant with ECOA on the
disparate-impact test (with a residual-risk note), and non-compliant with
IFRS 9 by design. The verdict (APPROVE WITH CONDITIONS) is the risk-score
mapping for the scorecard; the conditions are the remediation plan.
