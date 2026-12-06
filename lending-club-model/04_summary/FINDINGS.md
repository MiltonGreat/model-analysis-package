# Findings

The findings across the three registers, concatenated for a reader who wants
the full picture. The registers themselves are in `03_evidence/`.

## Summary

| Register | Total | CRITICAL | HIGH | MEDIUM | LOW | RESOLVED | OPEN |
|---|---|---|---|---|---|---|---|
| NB01 (data) | 8 | 1 | 5 | 2 | 0 | 2 | 6 |
| NB02 (model development) | 6 | 1 | 2 | 3 | 0 | 1 | 5 |
| NB03 (validation) | 5 | 0 | 4 | 1 | 0 | 1 | 4 |
| **Combined** | **19** | **2** | **11** | **6** | **0** | **4** | **15** |

## NB01 findings (data)

From `03_evidence/nb01/findings_register.csv`.

| ID | Severity | Finding | Status |
|---|---|---|---|
| F-01.01 | CRITICAL | Data leakage — 6 features contain post-origination information | OPEN |
| F-01.02 | HIGH | No temporal variable audit documented in v1.0 | RESOLVED |
| F-01.03 | HIGH | No feature inventory documented in v1.0 | RESOLVED |
| F-01.04 | HIGH | No macroeconomic factors — missing economic cycle risk | OPEN |
| F-01.05 | HIGH | Foreign data applicability — U.S. data only | OPEN |
| F-01.06 | HIGH | IFRS 9 staging misalignment — 16+ day threshold | OPEN |
| F-01.07 | MEDIUM | High-missing features present (>20% diagnostic; >50% exclusion) | OPEN |
| F-01.08 | MEDIUM | emp_years guard hand-off (for NB02) | OPEN |

## NB02 findings (model development)

From `03_evidence/nb02/findings_register_v2.csv`.

| ID | Severity | Finding | Status |
|---|---|---|---|
| F-02.01 | CRITICAL | Data leakage removed (6 features) | RESOLVED |
| F-02.02 | HIGH | Walk-forward split not implemented — random split used | OPEN |
| F-02.04 | MEDIUM | Poor per-model HL calibration in 4 models | OPEN |
| F-02.05 | MEDIUM | Indeterminate / suspicious HL results in 4 models | OPEN |
| F-02.07 | MEDIUM | Per-state DI below 0.80 in at least one state | OPEN |
| F-02.08 | HIGH | IFRS 9 staging misalignment (16+ day threshold) | OPEN |

## NB03 findings (validation)

From `03_evidence/nb03/validation_findings_register.csv`.

| ID | Severity | Finding | Status |
|---|---|---|---|
| F-03.03 | HIGH | KS below floor (< 0.30) for all four models | OPEN |
| F-03.04 | HIGH | Aggregate HL calibration failure (0 of 4 pass) | OPEN |
| F-03.05 | HIGH | SHAP direction reversal for `debt_to_income` | OPEN |
| F-03.06 | MEDIUM | LC-G6 scope guard: split is random, not walk-forward | RESOLVED |
| F-03.07 | HIGH | No model meets all pre-registered criteria; selection rule selects none | OPEN |

## Which finding maps to which specification

| Finding | Specification that owns the rule |
|---|---|
| F-01.01 | LC-A03-DS §5 (leakage list) |
| F-01.04 | LC-A01-PDR §7 (macro excluded) |
| F-01.05 | LC-A01-PDR §7 (Canadian portfolios excluded) |
| F-01.06 | LC-A01-PDR §5 (16+ day threshold; documented scope restriction) |
| F-01.08 | LC-A04-FDL §3 (emp_years guard) |
| F-02.02 | LC-A05-MD §7 (split exception) |
| F-02.04, F-02.05 | LC-A07-DCR §3.2 (calibration rule) |
| F-02.07 | LC-A05-MD §8 (per-state DI is a diagnostic, not the 4/5ths test) |
| F-03.03 | LC-A01-PDR §6 (KS floor); LC-A07-DCR §3.1 (KS band) |
| F-03.04 | LC-A01-PDR §6 (calibration rule); LC-A07-DCR §3.2 |
| F-03.05 | LC-A01-PDR §6 (SHAP direction); LC-A07-DCR §3.5 |
| F-03.06 | LC-A07-DCR §4 (LC-G6 scope guard) |
| F-03.07 | LC-A05-MD §1 (selection rule); LC-A01-PDR §6 |

## What the findings do not say

The findings do not say the model is invalid. They say the model does not meet
some of its pre-registered criteria. The verdict (APPROVE WITH CONDITIONS) is
the risk-score mapping for the findings; the conditions are the remediation
plan. A reader who treats a HIGH finding as a REJECT has misread the DCR's
mapping.
