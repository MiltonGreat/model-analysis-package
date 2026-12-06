# Reading Order

The package is designed to be read in a specific order, because each document
cites the ones before it and the verdict is only meaningful against the
criteria that were pre-registered before it was produced.

## The full path (about 90 minutes)

### Step 1 — Orientation (10 minutes)

- `00_orientation/package-map.md` — what the package contains.
- `00_orientation/glossary.md` — the codes (D1–D3, L1–L4, M1–M7, LC-G1–LC-G6, F-01.xx–F-03.xx).

### Step 2 — The problem and the criteria (20 minutes)

- `01_specifications/LC-A01-PDR.md` — what problem the model solves, what
  decisions the validation supports, what criteria were pre-registered in §6,
  and what the boundary of the pre-registration is in §10.

**Why first:** the PDR is the contract. Everything downstream is either an
execution against the PDR's criteria or a finding about that execution. A
reader who skips the PDR will read the verdict without knowing what "pass"
meant.

### Step 3 — The verdict (10 minutes)

- `04_summary/VERDICT.md` — one page: verdict, risk score, component points,
  the findings that carry the score, the conditions.

**Why here:** the verdict is the answer. Reading it before the full
specifications gives you the conclusion to check the rest of the package
against. A reader who reads the verdict after the specifications has to hold
the details in their head; a reader who reads it before can check each
specification against the answer it produced.

### Step 4 — The findings and compliance (15 minutes)

- `04_summary/FINDINGS.md` — the validation findings, the data findings, the
  development findings, with severity and status.
- `04_summary/COMPLIANCE.md` — the four frameworks, one row each.

**Why here:** the findings are the evidence for the verdict. The compliance
summary is the mapping of the findings to the frameworks the bank is held to.
Both are summaries; the full registers and the full scorecard are in
`03_evidence/`.

### Step 5 — The full specifications (30 minutes)

- `01_specifications/LC-A03-DS.md` — data provenance, schema, leakage list, limitations.
- `01_specifications/LC-A04-FDL.md` — feature decisions.
- `01_specifications/LC-A05-MD.md` — method, frozen parameters, fairness/calibration.
- `01_specifications/LC-A06-PS.md` — pipeline stages, artifact schemas, acceptance criteria, seed owner.
- `01_specifications/LC-A07-DCR.md` — thresholds, bands, point weights, guards.

**Why here:** these are the rules the pipeline executed. The verdict and the
findings only make sense against the rules. Read them after the verdict, so
you can see which rules fired and which did not.

### Step 6 — The evidence (as needed)

- `03_evidence/nb01/` — data quality, leakage findings, feature inventory.
- `03_evidence/nb02/` — model metrics, calibration, grade sensitivity, performance summary (no verdict).
- `03_evidence/nb03/` — performance summary (with verdict), validation findings, fairness, KS, SHAP monotonicity.
- `03_evidence/nb04/` — compliance scorecard, regulatory mapping, compliance report.
- `03_evidence/nb05/` — German Credit cross-validation.

**Why here:** the evidence is the raw material for the summaries. A reader who
wants to check a specific number can go to the artifact that wrote it.

### Step 7 — Reproducibility (10 minutes)

- `05_audit/REPRODUCTION.md` — how to re-run the pipeline and compare hashes.
- `05_audit/ARTIFACT_MANIFEST.tsv` — every artifact, its producer, its SHA-256-16.
- `05_audit/RUN_LEDGER.tsv` — the runs, with run_id and notebook_version.

**Why last:** reproducibility is a property of the whole package, not of any
one document. Read it after you have seen what is being reproduced.

## The short path (about 15 minutes)

If you have 15 minutes, read:

1. `00_orientation/package-map.md`
2. `01_specifications/LC-A01-PDR.md` §1, §2, §6 (the problem, the decisions, the criteria)
3. `04_summary/VERDICT.md`
4. `04_summary/FINDINGS.md` (the table only)

That gives you the answer and its evidence without the full specification suite.
