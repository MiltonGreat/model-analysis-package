# Transparency

## What this repository is

A portfolio demonstration of **two** model risk engagements, each with a
different question, a different audit shape, and a different answer. The two
projects live in subdirectories of this repository:

| Project | Directory | What's validated | Audit shape | Verdict |
|---|---|---|---|---|
| **Lending Club Consumer Credit Risk Model** | `lending-club-credit-risk-validation/` | A **model** — fit for deployment? | Specification suite (LC-A01–LC-A07) → five notebooks → verdict authored by NB03, plus an analyst-authored validation opinion | **APPROVE WITH CONDITIONS** (risk score 4/10, MODERATE) |
| **Fannie Mae IFRS 9 ECL Demonstration** | `fannie-mae-ifrs9-ecl/` | A **methodology** — fit to be cited? | Specification set (A01–A09) → pipeline → reconciliation record (A09) | **Accepted as a demonstration, with open reconciliation items** |

Both projects were produced with AI assistance and then reviewed against a
specification. The two reviews took different forms — a reconciliation record
for Fannie Mae, a verdict-bearing notebook plus a validation opinion for
Lending Club — and this document describes both.

## What was AI-assisted, and what that means

The code in both projects (the six notebooks in
`fannie-mae-ifrs9-ecl/notebooks/`; the five notebooks in
`lending-club-credit-risk-validation/notebooks/`) and the artifacts in each
project's `governance/` or `outputs/reports/` directory were produced with AI
assistance and then reviewed against their specifications. The review is the
project's audit document:

- **Fannie Mae:** the reconciliation record
  (`fannie-mae-ifrs9-ecl/governance/reconciliation-record.md`, A09). It
  compares the specifications against the code, records divergences, and
  states a resolution for each. Sixteen divergence rows; eleven closed; five
  open or partially compliant.
- **Lending Club:** two artifacts, one machine-authored, one analyst-authored.
  The verdict is authored by Notebook 03 (independent validation) against the
  pre-registered criteria in LC-A01-PDR §6, using the point mapping in
  LC-A07-DCR; the machine record is
  `lending-club-credit-risk-validation/outputs/reports/performance_summary_v2.json`
  (`authored_by: "NB03"`). The analyst-authored form is
  `lending-club-credit-risk-validation/validation opinion/opinion.md`, which
  states the verdict in prose. The findings register
  (`outputs/reports/validation_findings_register.csv`) is the record of what
  the validation found; the compliance scorecard
  (`outputs/reports/compliance_scorecard_v2.json`) is the record of what it
  means for the four frameworks.

This means three things for a reader:

1. **The artifacts are the audit.** For Fannie Mae, A09 is the document that
   says what the code does versus what it was specified to do. For Lending
   Club, the audit is the verdict chain: the machine-authored
   `performance_summary_v2.json` (`authored_by: "NB03"`), the analyst-authored
   `validation opinion/opinion.md`, the inheritance in
   `compliance_scorecard_v2.json` (`verdict_inherited_from: "NB03"`), and the
   three findings registers (NB01, NB02, NB03) that feed them. If you read one
   file per project, read A09 for Fannie Mae and
   `lending-club-credit-risk-validation/validation opinion/opinion.md` for
   Lending Club.

2. **The code has known divergences, and they are recorded.** For Fannie Mae,
   some divergences are fixed in code, some in the specifications, and some
   remain open; the code in the Fannie Mae directory is the pre-reconciliation
   state, and the reconciled state is the successor notebooks described in
   A09. For Lending Club, the divergences are the findings: five validation
   findings (F-03.03 through F-03.07), each with an owner, a status, and a
   closure criterion. The remediation plan that maps the findings to tasks
   (`lending-club-credit-risk-validation/governance/MAP-RP-LC-001.md`) is the
   path from the current state to the remediated state; it is a separate
   artifact from the verdict and should be read alongside the opinion.

3. **The audit found divergences in the code, not in the specifications.**
   For Fannie Mae, the specifications were written to a standard and the code
   was checked against them; the specifications themselves have not been
   validated against the IFRS 9 standard. For Lending Club, the specifications
   were written to OSFI E-23's expectations and the code was checked against
   them; the specifications have not been validated against a regulator's
   review. The repository is a reconciliation of code against spec in both
   cases, not of spec against standard.

## The Lending Club project — what was AI-assisted

The Lending Club code was produced with AI assistance and then revised against
the specification suite across several iterations. The revisions are recorded
in the notebook version history and in the artifact revision logs. The key
iterations were:

- **v2.1 → v3.0:** the leakage set was corrected from the inherited nine
  features to the dataset's actual six (LC-A03-DS §5), the IV method was
  replaced with true WOE-based IV (LC-A04-FDL §2.2 Rule 4), and the schema
  set-equality check was added at load (LC-A03-DS §2). The set-equality
  criterion (LC-A06-PS §3 NB01.3) is what made the corrected leakage set
  checkable, not just correct.
- **v3.0 → v3.1:** the Hosmer–Lemeshow implementation was corrected (the
  v2.1 code had a bin guard that silently dropped normal bins), the
  grade-sensitivity artifact was added (LC-A04-FDL §2.3), and the precision
  finding was downgraded to a diagnostic (LC-A07-DCR §3.2).
- **v3.1 → v3.2:** the SHAP normalisation was fixed for the `(n, f, 2)` array
  shape that `TreeExplainer.shap_values` returns for a binary classifier, and
  the "no model meets all criteria" finding (F-03.07) was added.

The verdict is authored by NB03, not by an analyst. The verdict-ownership
chain is enforced at runtime: NB02's `does_not_contain` list, NB03's
`authored_by: "NB03"`, NB04's `verdict_inherited_from: "NB03"`. The analyst's
contribution is the **validation opinion**
(`lending-club-credit-risk-validation/validation opinion/opinion.md`), which
states the verdict in prose and records the analyst's reasoning; it is a
summary of NB03's verdict, not a replacement for it. A reviewer can read the
JSON and the opinion side by side and see that the opinion matches the
machine record.

## The Fannie Mae project — what was AI-assisted

The Fannie Mae code was produced with AI assistance and then reconciled against
the specification set. The review is A09, which records sixteen divergence rows
across the pipeline: some resolved in code, some resolved in specification,
some open. The reconciliation record is the audit, and the "what the framework
did not catch" case study is the honest limit on the audit's reach.

## What this repository does not claim

- **It does not claim to be IFRS 9 compliant** for either project. Compliance
  is a determination an institution makes against its regulatory obligations,
  not a claim a demonstration can make for itself. The Fannie Mae pipeline
  makes no IFRS 9 compliance claim. The Lending Club model makes no IFRS 9
  claim by design — the 16+ day threshold is a documented scope restriction
  (LC-A01-PDR §5), not a defect.
- **It does not claim to be a production model.** The Fannie Mae parameters
  are specified, not fitted; the data is public and U.S.-only; the portfolio
  figures are loan-month sums, not distinct-loan sums (L11). The Lending Club
  model is validated but not deployed; its verdict is APPROVE WITH CONDITIONS,
  and the conditions are the remediation plan's scope, not a claim that the
  model is ready.
- **It does not claim validation for the Fannie Mae project.** NB03 has not
  been written for Fannie Mae. The verdict fields in Fannie Mae's
  `outputs/reports/ecl_results.json` are reserved for NB03; they are reserved,
  not authored. For Lending Club, the validation **has** been done: NB03
  authored the verdict, and the verdict is APPROVE WITH CONDITIONS (risk score
  4/10).
- **It does not claim the Lending Club remediation plan is complete.** The
  verdict is APPROVE WITH CONDITIONS, and the conditions are the remediation
  plan's scope. The plan itself
  (`lending-club-credit-risk-validation/governance/MAP-RP-LC-001.md`) is the
  path to re-validation; it is a draft, and its status is whatever the plan
  says it is, not whatever the verdict implies.
- **It does not claim that the AI-assisted process produced a better artifact
  than a human-only process would have.** It produced *this* artifact for each
  project, and the audit document is the evidence of what it catches and what
  it does not. The Fannie Mae case study's
  `fannie-mae-ifrs9-ecl/case-studies/what-the-framework-did-not-catch.md` is
  the honest limit on the Fannie Mae claim. The Lending Club limit is the
  scope of the audit: the set-equality checks catch leakage-set and schema
  mismatches, but they do not catch a specification that is wrong, and the
  Lending Club specifications were not validated against a regulator's review.

## Reading order

For a reader who came for **either** project:

1. **This document.**
2. The project's audit document:
   - **Fannie Mae:** `fannie-mae-ifrs9-ecl/governance/reconciliation-record.md`
     (A09).
   - **Lending Club:**
     `lending-club-credit-risk-validation/validation opinion/opinion.md` (the
     analyst-authored verdict), then
     `lending-club-credit-risk-validation/outputs/reports/performance_summary_v2.json`
     (the machine-authored verdict the opinion summarizes).
3. The project's README: what the pipeline is, and what it is not.
4. The project's methodology document:
   - **Fannie Mae:** `fannie-mae-ifrs9-ecl/governance/methodology-document.md`
     (A05).
   - **Lending Club:**
     `lending-club-credit-risk-validation/01_specifications/LC-A05-MD.md` (the
     methodology, with the fairness and calibration methods). If the
     specifications live in a separate package repo rather than in this
     directory, the link resolves there; the README says which.
5. The code. Read after the specs, not before.

For a reader who wants **the portfolio-level view:**

1. `EXECUTIVE SUMMARY.md` (the two paradigms, side by side).
2. This document.
3. The two audit documents, in whichever order the reader's role suggests
   (Committee → Lending Club verdict first; auditor → Fannie Mae
   reconciliation first).

## On the limits of the disclosure

This document states what was AI-assisted in both projects and what it means.
It does not audit the AI-assisted output. The audits are A09 (Fannie Mae) and
the NB03 verdict chain plus the validation opinion (Lending Club), and each
audit has its own limits:

- **Fannie Mae:** the audit's limits are in
  `fannie-mae-ifrs9-ecl/case-studies/what-the-framework-did-not-catch.md`. The
  case study is the honest statement of what the reconciliation record misses.
- **Lending Club:** the audit's limits are in the scope of the pre-registered
  criteria (LC-A01-PDR §6) and the documented exclusions (LC-A01-PDR §7). The
  audit checks the criteria; it does not check whether the criteria are the
  right ones. The fairness caveat (the DI of 0.9519 is statistically weak given
  36 default-class observations) is an example of a limit that the audit
  records but cannot fix.

A reader who wants to assess the repository should read both: this document
for what the assistance was, and the project's audit document for what the
audit caught and what it missed.
