# Model Analysis Package — Executive Summary

---

## What this is

This repository contains a **Model Analysis Package (MAP)** — the standard set of
deliverables a model risk function produces when it validates a model or a
methodology. It is demonstrated on **two independent projects**, each with a
different dataset, audience, and validation paradigm:

| Project | Dataset | What's validated | Verdict |
|---|---|---|---|
| **Lending Club Credit Default Model** | Lending Club public loan data (10,000 records) | A **model** — fit for deployment? | **MODERATE / APPROVE WITH CONDITIONS** |
| **Fannie Mae IFRS 9 ECL Demonstration** | Fannie Mae Single-Family Loan Performance (100,000 records) | A **methodology** — fit to be cited? | **Accepted as a demonstration, with open reconciliation items** |

The two projects share a common structure — a specification set, an audit
discipline, the same regulatory framing (OSFI E-23, SR 11-7) — but they answer
different questions. **Read together, they demonstrate both paradigms of model
risk validation.**

---

## The two projects at a glance

### Lending Club — Model Validation

**The question:** Is this collections-prioritization model fit to be deployed?

**The story:** A model was built with a developer-claimed AUC of 0.865.
Independent validation found that six post-origination leakage features were
inflating the performance — realistic AUC is **0.6458**, a **25.3% drop**
(21.9 AUC points). With the leakage removed, the model **passes its fairness
screen** (region-level DI 0.9519, above the 4/5ths floor of 0.80) but **fails
its performance floor**: no model reaches AUC ≥ 0.65, no model reaches KS ≥
0.30, and none of the four models passes the HL calibration test. The verdict
is **MODERATE / APPROVE WITH CONDITIONS** (risk score 4/10), driven by the
performance and calibration components, not by fairness.

**What this demonstrates:**

- Leakage detection via pre-registered list (not post-hoc scan): the DS §5 set
  of six features, removed by **set equality**, not count.
- Independent recomputation of every metric from stored predictions (NB03 does
  not trust NB02's `performance_metrics.csv`; it re-derives and reconciles to
  1e-6).
- FD-05-compliant fairness testing (region grouping, reference group = highest
  selection rate, tie-break by larger N).
- Verdict-ownership chain (developer → validator → governance → committee),
  enforced by runtime assertions: NB02's `does_not_contain` list, NB03's
  `authored_by: "NB03"`, NB04's `verdict_inherited_from: "NB03"`.
- An **APPROVE WITH CONDITIONS** verdict that is **conditional, not
  permissive** — the model may be used in human-led collections prioritization
  subject to five named conditions, and may not be used for anything else.
- A **fairness caveat** that the original REJECT verdict did not carry: the DI
  of 0.9519 is statistically weak given 36 default-class observations across
  2,000 validation rows. The fairness PASS is indicative, not definitive, and
  the residual fair-lending risk is recorded in the compliance scorecard.

**Audience:** Model Risk Committee members.

**Bundle:** [Lending Club standalone →](https://github.com/MiltonGreat/credit-risk-model-validation/blob/main/README.md)

---

### Fannie Mae — Methodology Demonstration

*(unchanged — see the original summary for the full Fannie Mae section; the
only edits in this revision are to the Lending Club content)*

---

## The verdicts, side by side

| Dimension | Lending Club | Fannie Mae |
|---|---|---|
| **What's validated** | A model | A methodology |
| **Verdict** | MODERATE / APPROVE WITH CONDITIONS | Accepted as a demonstration, with open reconciliation items |
| **Primary driver** | Performance floor not met (AUC 0.6458 < 0.65; KS 0.2439 < 0.30) and aggregate calibration failure (0/4 models pass HL) | N/A — limitations and divergences documented |
| **Critical findings** | 0 CRITICAL in the validation register (the leakage finding is RESOLVED; the fairness finding is 0 points, PASS) | 0 critical; the divergences are reconciled, not unaddressed |
| **Findings total** | **5** validation findings (4 HIGH, 1 MEDIUM; 1 resolved, 4 open) — the NB03 register. **19** across all three registers (NB01: 8; NB02: 6; NB03: 5). | **16** (the A09 reconciliation register: 16 divergence rows; 11 closed, 5 open or partially compliant) |
| **The "killer" metric** | AUC ≥ 0.65 and KS ≥ 0.30 for at least one model (currently 0.6458 and 0.2439 — both fail) | AP-02 LGD ≥ 30% (currently 13.16% — FAILED, threshold retained) |
| **The "expected failure"** | None — all failures are remediable | AP-03 is expected on a young portfolio (A07 §3) |
| **Remediation** | 5 conditions (performance redevelopment, SHAP investigation, Canadian validation, walk-forward or DCR amendment, post-deployment drift monitoring), 90-day critical path | Remediation plan lists 3 closure paths and 1 out-of-scope item |
| **Verdict location** | In the pipeline (NB03), inherited by NB04 | In the analyst's Validation Opinion (not yet written) |
| **Approval authority** | Model Risk Committee Chair | *(not in this repository — see "Deliverables not included" below)* |

**On the findings totals.** The Lending Club total is **5** in the validation
register (NB03) — the count in
`outputs/reports/validation_findings_register.csv`. **19** is the count across
all three registers (NB01's data findings, NB02's development findings, NB03's
validation findings). The Fannie Mae total is **16** — the count in the A09
reconciliation register. **The two counts are not the same kind of count**: the
LC validation findings include HIGH findings that carry the risk score; the FM
rows are reconciliation divergences (0 critical, 11 closed, 5 open). The counts
are reported side by side to show the volume; the severities are reported side
by side to show the *kind*.

**The single-sentence distinction:**

> *Lending Club asks "is this model fit to be deployed?" and the answer is
> "yes, with conditions" — the model passes its fairness screen but fails its
> performance floor, so the conditions are the path to re-validation. Fannie
> Mae asks "is this methodology fit to be cited?" and the answer is yes, with
> open reconciliation items that are recorded, not hidden.*

---

## The Lending Club specification set (LC-A01–LC-A07)

The Lending Club project uses a **six-artifact** specification set. The
Fannie Mae project uses a seven-artifact set (A01–A09, with gaps at A02 and
A06). The two sets are related but not identical; the summary below is the
Lending Club set.

| # | Artifact | What it does | Status |
|---|---|---|---|
| **LC-A01** | Problem Definition Record (PDR) | Defines the problem, the decisions the validation supports (D1–D3), the population, the target, the pre-registered criteria, and the boundary | ✅ Complete (v2.1) |
| **LC-A03** | Data Specification (DS) | Documents data provenance, schema, missingness handling, leakage prevention, and limitations (L1–L4) | ✅ Complete (v2.1); §7 missingness profile and Appendix A schema config are the current state |
| **LC-A04** | Feature Decision Log (FDL) | Records every feature's inclusion/exclusion, with the four ordered rules, the core-factor exemption, and the engineered features | ✅ Complete (v2.3) |
| **LC-A05** | Methodology Document (MD) | Describes the four model candidates, the frozen parameters, the pipeline steps, the fairness and calibration methods, and the limitations (M1–M7) | ✅ Complete (v2.2) |
| **LC-A06** | Pipeline Specification (PS) | Records the five stages, their outputs, the artifact schemas, the acceptance criteria, the contract enforcement, and the seed owner (§6.2) | ✅ Complete (v1.2) |
| **LC-A07** | Decision Criteria Register (DCR) | Records the thresholds, bands, point weights, guards (LC-G1–LC-G6), and the change authority | ✅ Complete (v3.2) |

**On the artifact numbering.** The Lending Club project uses `LC-A01`, `LC-A03`,
`LC-A04`, `LC-A05`, `LC-A06`, `LC-A07` — with a gap at `LC-A02`. The gap is
intentional: the analytical specification is subsumed into LC-A01 (the problem
definition) and LC-A05 (the methodology). See `conventions/artifact-numbering.md`
for why a gap is a feature, not a bug.

### Deliverables not included in the Lending Club repository

The twelve-deliverable MAP structure lists four deliverables the Lending Club
project deliberately does not have, or has not yet produced:

| # | Deliverable | Status | Why not included |
|---|---|---|---|
| 8 | **Findings Register** (as a separate document) | Present, but as **three** registers | The three registers (NB01, NB02, NB03) are consolidated in `04_summary/FINDINGS.md`. A fourth "consolidated findings register" would duplicate the three. |
| 9 | **Remediation Plan** | **To be created** | The five conditions on the APPROVE WITH CONDITIONS verdict are the remediation plan's scope. The plan itself is the next artifact to write. |
| 10 | **Validation Opinion** | **Present, in the pipeline (NB03)** | The verdict is authored by NB03 (`authored_by: "NB03"`) and inherited by NB04 (`verdict_inherited_from: "NB03"`). The "Validation Opinion" as a standalone analyst-authored document is a **format choice**: the Lending Club project puts the opinion in the pipeline, not in a separate file. A reader who wants a single-page opinion should read `04_summary/VERDICT.md`, which is the summary of NB03's verdict. |
| 11 | **Approval Record** | **Not included** | The Lending Club project is a validation demonstration, not a production model. An approval record is an institutional artifact (who signed off, on what, with what conditions), and the demonstration does not have an institutional signing chain. The MRC decision that the verdict informs is named in LC-A01-PDR §2 (D1) but is not recorded in this package. |

**On the Validation Opinion.** Unlike the Fannie Mae project, where the
validation opinion is absent because NB03 has not been written, the Lending
Club project **has** an authored verdict. NB03 wrote it; NB04 inherited it. The
"Validation Opinion" deliverable is present, but its location is the pipeline
(`performance_summary_v2.json`, `authored_by: "NB03"`), not a separate
`governance/validation-opinion.md` file. This is a format choice: a pipeline-authored
verdict is auditable; a hand-authored opinion is not, unless it is
schema-checked. The Lending Club project chose the auditable form.

**On the Approval Record.** The current draft lists the LC approval record as ✅.
The revised summary marks it as not included, with the reason. An approval
record for a demonstration is a document with no signatories; producing one
would be the kind of over-claiming the project's claim-authorization discipline
exists to prevent.

---

## The two validation paradigms

Reading both projects side by side reveals the **two paradigms of model risk
validation**:

### 1. Model validation (Lending Club)

- **The verdict is in the pipeline.** NB03 authors the verdict; NB04 inherits
  it; NB05 reads it as context.
- **The verdict-ownership chain is the control.** No notebook can short-circuit
  the chain; the runtime assertions (NB02's `does_not_contain`, NB03's
  `authored_by`, NB04's `verdict_inherited_from`) enforce it.
- **The verdict is mechanical.** The risk score is 4/10; the APPROVE WITH
  CONDITIONS is the DCR §2.5 mapping for a MODERATE rating, not a judgment.
- **The verdict is conditional.** Five conditions, 90-day critical path,
  re-validation trigger.

**The story:** A model that passed its fairness screen but failed its
performance floor, with a clear path to re-validation.

### 2. Methodology reconciliation (Fannie Mae)

*(unchanged — see the original summary)*

---

## The portfolio-level insight

The most important thing this portfolio demonstrates is not a model or a
methodology — it's the **two paradigms**.

A model risk function that only does model validation would not know how to
validate a methodology. A model risk function that only does methodology
validation would not know how to validate a model. **The portfolio demonstrates
both.**

**The insight in one sentence:**

> *A model needs to be corrected; a methodology needs to be reconciled. The
> Lending Club project shows the correction path (APPROVE WITH CONDITIONS →
> five conditions → re-validation). The Fannie Mae project shows the
> reconciliation path (16 divergence rows → 11 closed, 5 open, recorded). Both
> are necessary; both are demonstrated here.*

**A second insight, new in this revision:** *A fairness PASS is not the same as
a fairness guarantee.* The Lending Club DI of 0.9519 is above the 4/5ths floor,
but with 36 default-class observations across 2,000 rows, the PASS is
statistically weak. The compliance scorecard records this as a residual-risk
note, not as a finding — the kind of distinction that separates a validation
that checks a box from one that knows what the box means.

---

## What a reader should look at first

**For Committee decision-makers:**

1. **This executive summary** — you're reading it.
2. **[Lending Club VERDICT](04_summary/VERDICT.md)** — one page: verdict, risk
   score, component points, the five findings that carry the score, the five
   conditions. This is the summary of NB03's verdict.
3. **[Lending Club FINDINGS](04_summary/FINDINGS.md)** — the three registers,
   concatenated: 19 findings, 4 resolved, 15 open. The validation findings
   (NB03) are the 5 that carry the verdict.
4. **[Lending Club COMPLIANCE](04_summary/COMPLIANCE.md)** — the four
   frameworks, one row each: OSFI E-23, SR 11-7, ECOA, IFRS 9.
5. **[Fannie Mae Methodology Document →](https://github.com/MiltonGreat/fannie-mae-ifrs9-portfolio/blob/main/governance/methodology-document.md)**
6. **[Fannie Mae Reconciliation Record →](https://github.com/MiltonGreat/fannie-mae-ifrs9-portfolio/blob/main/governance/reconciliation-record.md)**

**For a validator or model risk professional:**

1. **[Lending Club Decision Criteria Register](01_specifications/LC-A07-DCR.md)** —
   the thresholds that determine the verdict (v3.2; precision is a diagnostic,
   not a criterion; KS has two tiers; fairness blocks on every DI < 0.80).
2. **[Lending Club Pipeline Specification](01_specifications/LC-A06-PS.md)** —
   the pipeline contract (v1.2; NB03 owns the point mapping; NB02 emits no
   points; the seed is owned in §6.2).
3. **[Lending Club Problem Definition Record](01_specifications/LC-A01-PDR.md)** —
   the pre-registered criteria (v2.1; KS has two tiers; precision is
   deliberately not pre-registered).
4. **[Fannie Mae Decision Criteria Register →](https://github.com/MiltonGreat/fannie-mae-ifrs9-portfolio/blob/main/governance/decision-criteria-register.md)**
5. **[Fannie Mae Reconciliation Record →](https://github.com/MiltonGreat/fannie-mae-ifrs9-portfolio/blob/main/governance/reconciliation-record.md)**

**For a regulator or auditor:**

1. **[Lending Club REPRODUCTION](05_audit/REPRODUCTION.md)** — how to re-run the
   pipeline and compare hashes.
2. **[Lending Club ARTIFACT MANIFEST](05_audit/ARTIFACT_MANIFEST.tsv)** — every
   artifact, its producer, its SHA-256-16.
3. **[Lending Club Remediation Plan]** — *to be created.* The five conditions
   on the APPROVE WITH CONDITIONS verdict are the plan's scope.
4. **[Fannie Mae Reconciliation Record →](https://github.com/MiltonGreat/fannie-mae-ifrs9-portfolio/blob/main/governance/reconciliation-record.md)**

---

## Status

| Project | Status | Next milestone |
|---|---|---|
| Lending Club | Verdict authored (APPROVE WITH CONDITIONS), compliance scorecard written, **remediation plan to be created** | Remediation plan; MRC decision; re-validation after remediation |
| Fannie Mae | Methodology documented and reconciled | Remediation plan drafted; NB03 (independent validation) written |

**Nothing here is production-ready.** The Lending Club model is approved **with
conditions** — it may be used in human-led collections prioritization, subject
to the five conditions, and may not be used for anything else. The Fannie Mae
methodology is accepted as a demonstration, with open reconciliation items.
**Both are portfolio demonstrations, not deployed systems.**

**On the retrospective nature of this session's drafts.** The Lending Club
specification set (LC-A01–LC-A07) was revised across multiple sessions; the
current state is v3.x (PDR v2.1, DS v2.1, FDL v2.3, MD v2.2, PS v1.2, DCR v3.2).
The pipeline (NB01–NB05) was revised to match. A reader who opens any artifact
will find the version in its header, and can trace each revision to the
artifact's revision log. The remediation plan is the next artifact to write; its
scope is the five conditions on the verdict.

--- End of document.
