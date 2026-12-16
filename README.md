# Model Analysis Package — IFRS 9 ECL & Credit Model Validation

**A portfolio of two credit-risk projects and the governance framework that connects them.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![IFRS 9](https://img.shields.io/badge/IFRS%209-Methodology%20Demo-orange)
![OSFI E-23](https://img.shields.io/badge/OSFI%20E--23-Aligned-lightgrey)
![SR 11-7](https://img.shields.io/badge/SR%2011--7-Partially%20Aligned-yellow)
![Status](https://img.shields.io/badge/Status-Portfolio%20Artifact-lightgrey)

---

## The business problem

A bank's credit risk function has two questions to answer before a model can be
relied on:

1. **Is the model fit for purpose?** (validation → [Lending Club project](lending-club-model/))
2. **What does it mean for capital and provisioning under stress?**
   (framework → [Fannie Mae project](fannie-mae-ifrs9-ecl/))

These are different questions, answered by different teams, under different
regulatory frameworks. Most portfolio projects answer one or the other. This
package answers both — and shows how the two answers connect through a shared
governance layer.

**The story in two paragraphs.**

A model development team built a consumer credit risk model for collections
prioritization and reported an AUC of 0.865. Independent validation found that
six post-origination leakage features had inflated the reported performance by
**25.3%** (realistic AUC: **0.6458**). With the leakage removed, the model
passes its fairness screen (region-level DI 0.9519) but fails its performance
floor (AUC 0.6458 below the 0.65 floor; KS 0.2439 below the 0.30 floor) and its
calibration check (0 of 4 models pass the HL test). The verdict is **APPROVE
WITH CONDITIONS** (risk score 4/10, MODERATE): the model may be used in
human-led collections prioritization subject to five named conditions, and may
not be used for anything else.

Separately, a mortgage ECL pipeline was built on Fannie Mae data to demonstrate
IFRS 9 stress testing — and, in the process, surfaced a capital-adequacy
framing error that would have been cited against the institution in a model
risk finding. Both projects are methodology demonstrations, and both are honest
about what they do and do not prove.

---

## What's in this package

The package contains **three layers of artifacts** — the package-level
deliverables, the governance framework, and the per-project governance
artifacts — organized around **two projects**, each following the
**twelve-deliverable MAP structure**.

### Layer 1 — Package-level deliverables

These are the cross-project records that summarize what each project found and
how the package is organized.

| # | Deliverable | Scope | Where it lives |
|---|---|---|---|
| 1 | **Model Risk Validation Report** | Lending Club only (independent validation opinion) | `lending-club-model/governance/validation-opinion.md` |
| 2 | **IFRS 9 Stress Testing Framework** | Fannie Mae only (ECL + capital coverage) | `fannie-mae-ifrs9-ecl/governance/Methodology Document(A05).md` + `notebooks/03_ifrs9_pd_lgd_ead_calibration__Fannie Mae.ipynb` |
| 3 | **AI Interaction Record** | Cross-project (one template, two populated instances) | [see "Where is the AI Interaction Record?" below] |
| 4 | **Reproducibility Record** | Cross-notebook (one per project + manifest) | `fannie-mae-ifrs9-ecl/outputs/run/run manifest.md`; `lending-club-model/outputs/` (reproducibility artifacts, see below) |
| 5 | **Model Risk Remediation Plan** | Cross-project, findings in scope, 6-month roadmap | `fannie-mae-ifrs9-ecl/governance/remediation-plan.md`; `lending-club-model/governance/` (Lending Club plan, see below) |
| 6 | **Executive Summary** | The package-level navigational document | [`EXECUTIVE SUMMARY.md`](EXECUTIVE%20SUMMARY.md) at the repo root |
| 7 | **Transparency** | Cross-project (what was AI-assisted, and what that means) | [`TRANSPARENCY.md`](TRANSPARENCY.md) at the repo root |

**A note on Layer 1.** The original README listed seven files in a
`deliverables/` folder. The repo outline does not show a `deliverables/` folder —
the package-level documents are at the repo root (`EXECUTIVE SUMMARY.md`,
`TRANSPARENCY.md`, `README.md`, `LICENSE`) and the project-level deliverables
are in each project's `governance/` folder. The table above points at where the
documents actually are. If you have a `deliverables/` folder that the outline
did not show, restore those paths.

### Layer 2 — Governance framework

These are the enterprise-level standards the two projects are assessed against.
The outline shows a `framework/` directory in the Fannie Mae project with
artifact templates, conventions, and checklists; it does not show an
`AI Policy/` directory at the repo root. If the AI Policy documents exist, they
belong here; if they do not exist yet, this layer is a **to-be-created**
directory and the README should say so.

| # | Document | Purpose | Where it lives |
|---|---|---|---|
| 8 | **AI Governance Policy** | The enterprise AI/ML governance policy: risk categories, roles, risk classification, deployment gates | `AI Policy/AI_GOVERNANCE_POLICY.md` *(see note)* |
| 9 | **Regulatory Gap Analysis (OSFI E-23)** | Maps OSFI E-23 requirements to the bank's controls | `AI Policy/REGULATORY_GAP_ANALYSIS.md` *(see note)* |
| 10 | **AI Vendor Governance Review Template** | Repeatable process for assessing third-party AI vendors | `AI Policy/VENDOR_GOVERNANCE_REVIEW_TEMPLATE.md` *(see note)* |

**A note on Layer 2.** The outline does not show an `AI Policy/` folder. Either
(a) it exists but was omitted from the outline, or (b) it does not exist yet and
the README is describing an intended layer. If (a), the paths above are correct
and this note can be removed. If (b), the README should say "the AI Policy
layer is planned" rather than listing three files that do not exist. **Do not
publish a README that links to files that are not in the repo** — a broken link
in the package README is the first thing a reviewer finds.

### Layer 3 — Project governance artifacts

Each project has its own `governance/` folder containing the artifacts that
support the project's validation or framework. Both follow the
twelve-deliverable MAP structure. The Fannie Mae folder carries the seven
reconciled artifacts (A01, A03, A04, A05, A07, A08, A09) plus the supporting
documents; the Lending Club folder carries the Lending Club specification suite
(LC-A01 through LC-A07) plus the validation opinion and the interpretation
record.

**Fannie Mae** — `fannie-mae-ifrs9-ecl/governance/`:
`Problem Definition Record(A01).md`, `Data Specification(A03).md`,
`Feature Decision Log(A04).md`, `Methodology Document(A05).md`,
`Decision Criteria Register(A07).md`, `Method Specification(A08).md`,
`Reconciliation Record(A09).md`, plus `README.md`.

**Lending Club** — `lending-club-model/governance/`:
`Problem Definition Record (A01).md`, `Data Specification (A03).md`,
`Feature Decision Log (A04).md`, `Methodology Document (A05).md`,
`Pipeline Specification (A06).md`, `Decision Criteria Register (A07).md`,
`Interpretation Record (A13).md`, plus the validation opinion.

**A note on the artifact numbering.** The Fannie Mae project uses `A01–A09` with
gaps at `A02` and `A06` (the analytical specification is subsumed into A01 and
A05; the validation plan is A09's scope). The Lending Club project uses `A01`,
`A03`, `A04`, `A05`, `A06`, `A07`, plus `A13` (the Interpretation Record). The
two numbering schemes are related but not identical; the per-project READMEs
explain the gaps. A reader who compares the two `governance/` folders should not
expect the same set of files.

### The README is the entry point

A reader opening this package for the first time sees **two project
directories**, **the package-level documents at the root**, and **the
`excel-credit-operational-risk-workbooks/` section**. The README is the
artifact that names them, groups them, and states the synthesis that connects
them. It is not a deliverable in the same sense as the governance files — it is
the **navigational artifact** that makes the rest of the package readable.

---

## The twelve MAP deliverables — the per-project structure

Both projects use the same twelve-deliverable structure. **This is the
per-project view** — each project's `governance/` folder contains the twelve
artifacts (with the Fannie Mae Validation Opinion intentionally N/A). A reader
who wants the package-level view reads the three layers above; a reader who
wants the per-project view reads this table.

| # | Deliverable | What it does | Lending Club | Fannie Mae |
|---|---|---|---|---|
| 1 | **Problem Definition Record** | Defines the problem, target, scope, success criteria | ✅ | ✅ |
| 2 | **Analytical Specification** | Specifies what the analysis must produce | ✅ | *(subsumed into A01 + A05)* |
| 3 | **Data Specification** | Documents the data, quality, leakage, limitations | ✅ | ✅ |
| 4 | **Feature Decision Log** | Records every feature's include/exclude decision | ✅ | ✅ |
| 5 | **Methodology Document** | Describes how the model/methodology works | ✅ | ✅ |
| 6 | **Risk & Validation Plan** | Specifies what will be tested, and who decides | ✅ | *(A09's scope)* |
| 7 | **Decision Criteria Register** | Records every threshold, band, and weight | ✅ | ✅ |
| 8 | **Findings Register** | Consolidates every finding across the pipeline | ✅ | ✅ |
| 9 | **Remediation Plan** | Specifies how to move from verdict to re-validation | ✅ | ✅ |
| 10 | **Validation Opinion** | Authors the verdict (the human judgment) | ✅ | **N/A — framework, not validated model** |
| 11 | **Approval Record** | Records the formal decision and signatures | ✅ | ✅ |
| 12 | **Analysis Code & Results** | Indexes the code and summarizes the results | ✅ | ✅ |

**On the Fannie Mae Validation Opinion.** The FM Validation Opinion is
**intentionally N/A**. The Fannie Mae project is a framework, not a validated
model. A framework that has not been independently validated should not have a
Validation Opinion claiming it has. The FM README's "what this framework does
NOT demonstrate" section is the definitive statement.

**On the Lending Club Validation Opinion.** The LC Validation Opinion exists as
`lending-club-model/validation opinion/opinion.md`. It is the document the LC
governance folder needed; it is the analyst-authored verdict in prose, and it
summarizes the machine-authored verdict in
`lending-club-model/outputs/reports/performance_summary_v2.json`
(`authored_by: "NB03"`).

---

## How to read this package

**If you have 5 minutes:** read the [`EXECUTIVE SUMMARY.md`](EXECUTIVE%20SUMMARY.md)
at the repo root, then the two project READMEs' "How to read this project"
sections.

**If you have 30 minutes:** read the two project READMEs in full, then the
Lending Club validation opinion and the Fannie Mae methodology document. Those
are the analytical payloads.

**If you are reviewing for governance rigor:** read the `TRANSPARENCY.md` at the
repo root, then the Lending Club verdict chain
(`performance_summary_v2.json` → `compliance_scorecard_v2.json` → the validation
opinion) and the Fannie Mae reconciliation record (A09). Those are where the
audit trail lives.

**If you are a hiring manager:** the "What this package demonstrates" section
below is written for you.

**If you want the synthesis:** read this README from start to finish. The "What
this package demonstrates" section is the synthesis; the layers above are the
parts.

**On the two executive summaries.** This README has an "Executive summary"
section below, and there is also an
[`EXECUTIVE SUMMARY.md`](EXECUTIVE%20SUMMARY.md) at the repo root. They are
different documents with different jobs:

- **This README's executive summary** is the package-level summary — two
  paragraphs per project.
- **The `EXECUTIVE SUMMARY.md`** is the navigational document — the twelve MAP
  deliverables per project, the two-paradigm narrative, and the side-by-side
  verdicts.

A reader who reads only one gets a coherent picture. A reader who reads both gets
the picture at two registers.

---

## Executive summary

### Lending Club — the validation artifact

An independent validation of a consumer credit risk model, following OSFI E-23
and SR 11-7 principles. **The validation register has five findings** (4 HIGH, 1
MEDIUM; 1 resolved, 4 open), and the broader findings history across the three
registers has 19 (NB01: 8, NB02: 6, NB03: 5).

- **Data leakage:** six post-origination features inflated the developer-reported
  AUC from **0.6458** (realistic) to **0.865** (claimed) — a **25.3%
  inflation**. CRITICAL, resolved.
- **Weak discrimination:** KS 0.2439, below the 0.30 floor for all four models.
  HIGH, open (`F-03.03`).
- **Aggregate calibration failure:** HL p ≤ 0.05 for all four models; 0 of 4
  pass. HIGH, open (`F-03.04`).
- **SHAP reversal for `debt_to_income`:** the top-10 SHAP driver moves opposite
  to credit-risk theory. HIGH, open (`F-03.05`).
- **No model meets all pre-registered criteria:** AUC < 0.65 and KS < 0.30 for
  all four models; the selection rule selects none. HIGH, open (`F-03.07`).

**Fairness:** region-level DI **0.9519**, PASS. The fairness screen passes; the
performance floor is the binding constraint. A residual-risk note records that
the PASS is statistically weak given 36 default-class observations across 2,000
rows.

**Verdict: 4/10 → MODERATE → APPROVE WITH CONDITIONS.** The verdict is
conditional, not permissive: five conditions, a 90-day critical path, and a
re-validation trigger.

### Fannie Mae — the framework artifact

An IFRS 9 ECL stress-testing framework on a 100,000-loan Fannie Mae sample.
**The full register has 13 findings** (0 CRITICAL, 5 HIGH, 5 MEDIUM, 3 LOW; 13
documented, 0 open). The framework demonstrates:

- Three-stage IFRS 9 classification (Stage 1: 89.1%, Stage 2: 9.9%, Stage 3:
  1.0%)
- PD/LGD/EAD calibration with documented assumptions (PD 0.95% unconditional,
  LGD 44.28%, EAD $204,745)
- Probability-weighted ECL across four scenarios (45/30/15/10 weights):
  **$2,231 per loan**
- **Coverage diagnostic** (not capital adequacy): ECL as % of total assets =
  22.31% weighted, 75.12% tail

**Two findings the framework reports that are not in its headline numbers:**

- **The Severely Adverse scenario is 1.27× the 2008–2010 historical average,
  below the 1.5× target in the DCR.** The notebook logs an AP-05 warning and an
  IT-05 investigation trigger. The correct reading is: the assumed scenario
  multipliers produce a scenario the register considers *insufficiently
  severe*, not that the portfolio is safe.
- **The PD cap does not bind in this run** — Tail Risk PD (4.29%) is below the
  20% cap, so the cap-sensitivity analysis reports +0.0% understatement.

**The framework is a methodology demonstration, not a validated model.** It has
documented limitations: SICR-by-construction (Stage 2 = top-decile proxy),
PD-cap tail understatement in the appropriate runs, EAD ratio outside
configured band (86.95% vs. 50–85%), and no fairness testing possible (no
protected attributes in the dataset).

**On the two counts.** The Lending Club validation total (5) and the Fannie Mae
total (13) are **not the same kind of count.** The LC findings include HIGH
findings that carry the risk score; the FM findings are all documented
limitations (0 CRITICAL). A reader who compares the two totals sees the volume;
a reader who compares the severities sees the *kind*. **The two registers are
different sizes because the two projects have different scopes, not because one
project is better or worse than the other.**

---

## What this package demonstrates

The package demonstrates **model risk governance at two levels**. Reading the two
projects alone shows the project level. Reading the governance framework
alongside them shows the enterprise level. Reading both shows how the two levels
connect.

### Project level — the two pipelines

- **Effective challenge.** The Lending Club validation challenges the developer's
  performance claim, quantifies the challenge (0.219 AUC points), and reaches a
  verdict that is not the developer's verdict.
- **Separation of duties.** The Lending Club verdict lives in the validation
  notebook; the governance notebook inherits it and does not re-derive it. The
  `performance_summary_v2.json` artifact records `authored_by: "NB03"` so the
  chain is auditable.
- **Claim-authorization discipline.** The Fannie Mae pipeline deliberately does
  not write a compliance verdict. Every compliance status field is an
  `[ANALYST: insert status]` placeholder. The analyst writes the verdict; the
  notebook produces the evidence.
- **Honest framing.** Both projects name their limitations prominently. The
  Lending Club README says the model passed its fairness screen but failed its
  performance floor. The Fannie Mae README says "what this project does NOT
  demonstrate" before it says what it does.
- **Reproducibility.** Every artifact carries `run_id`, `notebook_version`, and
  a SHA-256-16 hash. Every notebook has an audit log. Same data + same seed =
  same artifacts.

### Enterprise level — the governance framework

- **A written policy that the projects are assessed against.** The AI
  Governance Policy defines six AI-specific risk categories (data leakage,
  fairness, explainability, drift, claim-authorization, third-party dependency),
  the roles that own each, and the four-tier risk classification that
  determines the approval path.
- **A gap analysis that makes the policy's alignment claim demonstrable.** The
  Regulatory Gap Analysis maps OSFI E-23 to the bank's controls: 27 of 32
  requirements met (84%), 5 partially met, 0 not met. **The 84% is not an
  assertion — it is a table a reviewer can audit.**
- **A repeatable process for the third-party AI risk the two projects don't
  cover.** The AI Vendor Governance Review Template provides the evidence
  hierarchy, five-dimension scorecard, and monitoring plan that any vendor
  assessment would use.

*(If the AI Policy layer does not yet exist in the repo, this section describes
the intended layer and the README should say so. Do not publish the section
with links to files that are not in the repo.)*

### The synthesis across both levels

**The principle: the tool does not write the verdict.** This principle appears
at both levels, in different forms, with different enforcement mechanisms.

- **At the project level**, it appears as **verdict-ownership enforcement**
  (Lending Club: `authored_by: "NB03"`) and **claim-authorization enforcement**
  (Fannie Mae: `[ANALYST: insert status]`). A validation pipeline needs a
  verdict-ownership chain because *somebody* has to write the verdict; a
  framework pipeline needs a claim-authorization discipline because *nobody*
  should.
- **At the enterprise level**, it appears as **the policy's declaration of the
  principle** (AI Governance Policy §6.5, claim-authorization control) and **the
  gap analysis's demonstration that the principle is implemented** (Regulatory
  Gap Analysis, §6.2 of the mapping).

**What the package demonstrates that neither level alone does:** the enterprise
standards are **implementable**. The policy says "the tool does not write the
verdict"; the Lending Club pipeline implements it as `authored_by: "NB03"`; the
Fannie Mae pipeline implements it as `[ANALYST: insert status]`. **The policy is
not a wish; it is a standard with two working instances in this package.** That
is the synthesis — and it is why the two-level structure is the package's
central claim, not just its filing system.

**A reader who wants to check this claim** can trace it in the artifacts.
Project level: `performance_summary_v2.json` in the Lending Club outputs (the
`authored_by: "NB03"` field), and `ifrs9_compliance_report_v1_2.txt` in the
Fannie Mae outputs (the `[ANALYST: insert status]` placeholders). Enterprise
level: `AI Policy/AI_GOVERNANCE_POLICY.md` §6.5 (the control specification), and
`AI Policy/REGULATORY_GAP_ANALYSIS.md` §6.2 (the evidence that the control is
implemented). **The principle is not a claim about what the projects say; it is
a claim about what the policies require and the projects do.**

---

## The two paradigms — model validation vs. methodology validation

The package demonstrates **two paradigms of model risk validation**. The two
projects use the same twelve-deliverable MAP structure, but the two paradigms
produce different verdicts, different controls, and different remediations.

| Dimension | Lending Club (model validation) | Fannie Mae (methodology validation) |
|---|---|---|
| **What's validated** | A model | A methodology |
| **Verdict** | APPROVE WITH CONDITIONS (4/10, MODERATE) | Accepted as a demonstration |
| **Primary driver** | Performance floor (AUC 0.6458 < 0.65; KS 0.2439 < 0.30) and calibration (0/4 HL) | N/A — limitations documented |
| **Critical findings** | 0 CRITICAL in the validation register (leakage resolved; fairness PASS) | 0 |
| **The control** | Verdict-ownership chain | Parameter-freeze + claim-authorization |
| **The verdict location** | In the pipeline (NB03) plus the analyst-authored validation opinion | In the MAP document (Validation Opinion N/A — framework) |
| **The remediation** | Five conditions, 90-day critical path | Documentation only — no fixes needed |
| **The story** | A model that passed its fairness screen but failed its performance floor, with a clear path to re-validation | A methodology that is defensible because its limitations are explicit, not because it has none |

**The single-sentence distinction:**

> *A model needs to be corrected; a methodology needs to be scoped. The Lending
> Club project shows the correction path (APPROVE WITH CONDITIONS → five
> conditions → re-validation). The Fannie Mae project shows the scoping path
> (13 limitations documented → accepted as a demonstration). Both are necessary;
> both are demonstrated here.*

**The `EXECUTIVE SUMMARY.md` deliverable presents the same two paradigms in
more detail** — the per-project narratives, the "what this demonstrates" lists,
and the reader guidance. This section of the README is the paradigm comparison;
the summary is the paradigm narration.

---

## What this package does NOT demonstrate

- **Production model deployment.** Both projects are methodology demonstrations.
  Neither is a production model.
- **Regulatory compliance.** Compliance is a determination an institution makes
  against its obligations. A portfolio project cannot make that determination
  for itself, and these projects do not.
- **Independent validation of the Fannie Mae framework.** The Fannie Mae project
  is a framework, not a validated model. There is no second-line validation of
  it. **No Fannie Mae Validation Opinion exists in this package, because the
  Fannie Mae project is not a validated model — it is a framework with
  documented limitations.** This is a deliberate design decision, not an
  omission.
- **A signed Lending Club Validation Opinion.** The Validation Report and the
  validation opinion are the evidence base; the opinion is drafted. The signed
  version is the next milestone.
- **Canadian applicability.** Both projects use U.S. data. Neither is validated
  for Canadian portfolios (OSFI E-23 scope restriction).

The distinction between "the Lending Club project is validated" and "the Fannie
Mae project is a framework" is the most important thing to understand about
this package. It is why only one validation opinion exists, and why the Fannie
Mae Validation Opinion is intentionally absent.

---

## Related repositories

- [lending-club-model](lending-club-model/) — the independent validation artifact
- [fannie-mae-ifrs9-ecl](fannie-mae-ifrs9-ecl/) — the stress-testing framework artifact

## License

MIT
