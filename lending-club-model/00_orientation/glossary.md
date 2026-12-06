# Glossary

The package uses short codes throughout. This is the single place they are
defined.

## Decisions (LC-A01-PDR §2)

| Code | Meaning |
|---|---|
| D1 | Whether the model may be used for portfolio risk assessment (Model Risk Committee, annual) |
| D2 | Whether the model's stated performance claim is accurate (Model owner, once) |
| D3 | Whether the model's disparate-impact exposure is acceptable (Compliance, once) |

Decisions the validation does **not** support are in LC-A01-PDR §3: individual
loan approval or rejection, loan pricing, regulatory capital, compensation,
and any borrower-affecting decision without human review.

## Data limitations (LC-A03-DS §6)

| Code | Meaning |
|---|---|
| L1 | Data is conditional on prior credit approval (declined/unfunded applications absent) |
| L2 | Historical draw mechanism of the 10,000-row sample is undocumented |
| L3 | No usable date column remains after leakage removal; time-based OOT validation excluded; PSI not computable |
| L4 | Snapshot-horizon limitation: Q1 2018 extract, most loans are `Current`; default count small |

## Methodological limitations (LC-A05-MD §9)

| Code | Meaning |
|---|---|
| M1 | Random stratified split instead of walk-forward (consequence of L3) |
| M2 | Four-model comparison is not exhaustive |
| M3 | SHAP computed on a sub-sample, not the full held-out set |
| M4 | HL calibration may be degenerate for some model classes |
| M5 | Region is a proxy for protected attributes not directly observed |
| M6 | DI computed at a single operating threshold |
| M7 | Grade-sensitivity diagnostic measures discrimination only, not fairness or calibration |

## Automated guards (LC-A07-DCR §4)

| Code | Triggers when | Finding type |
|---|---|---|
| LC-G1 | Leakage features present in the feature matrix | CRITICAL |
| LC-G2 | DI < 0.60 | CRITICAL |
| LC-G3 | HL aggregate fails (≥ 2 of 4 models with HL p ≤ 0.05) | HIGH |
| LC-G4 | KS < 0.30 | HIGH |
| LC-G5 | ≥ 1 counterintuitive SHAP direction | HIGH |
| LC-G6 | Split method is non-temporal (random) | Scope guard; records limitation once, no points |

## Finding ID prefixes

| Prefix | Notebook | Register |
|---|---|---|
| F-01.xx | NB01 (data) | `03_evidence/nb01/findings_register.csv` |
| F-02.xx | NB02 (model development) | `03_evidence/nb02/findings_register_v2.csv` |
| F-03.xx | NB03 (independent validation) | `03_evidence/nb03/validation_findings_register.csv` |

## Risk score components (LC-A07-DCR §3.6)

| Component | Max points | Source |
|---|---|---|
| Performance | 3 | AUC band + KS band, capped at 3 |
| Stability | 2 | PSI points (0 if not assessable) |
| Calibration | 2 | 2 if aggregate HL fails, else 0 |
| Fairness | 3 | DI band points |
| Leakage | 3 | 3 if LC-G1 fires, else 0 |

Total 10. Rating bands in LC-A07-DCR §2.5: 0–2 LOW / 3–4 MODERATE / 5–7 HIGH / 8–10 CRITICAL.

## Framework abbreviations

| Code | Meaning |
|---|---|
| OSFI E-23 | Office of the Superintendent of Financial Institutions, Guideline E-23 (Model Risk Management) |
| SR 11-7 | Federal Reserve Supervisory Letter 11-7 (Guidance on Model Risk Management) |
| ECOA | Equal Credit Opportunity Act (Regulation B) |
| IFRS 9 | International Financial Reporting Standard 9 (expected credit loss; Stage 3 requires 30+ days) |
| FD-03 | Group-size sufficiency: N ≥ 30 per group for DI |
| FD-05 | Cardinality cap: ≤ 50 groups for the 4/5ths test |
| DI | Disparate Impact ratio (4/5ths rule: ≥ 0.80 to pass) |
| HL | Hosmer–Lemeshow calibration test |
| KS | Kolmogorov–Smirnov statistic (tail separation) |
| PSI | Population Stability Index |
| SHAP | SHapley Additive exPlanations (feature attribution) |
