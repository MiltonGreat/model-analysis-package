# Governance Artifacts

The seven specification and reconciliation artifacts for the Fannie Mae IFRS 9 ECL demonstration. They are the project's primary claim: the pipeline is a demonstration; **the artifacts are the record of what the pipeline was specified to do, what it does, and how the two were reconciled.**

The artifacts are not numbered in reading order. Read them in the order below, not the order they appear in the file listing.

---

## Read in this order

### 1. Reconciliation Record (A09) — read first

**File:** `Reconciliation Record (A09).md`

The audit of the pipeline against its specifications. Sixteen divergence rows, each with a resolution type (CODE / SPEC / RECORD) and a post-reconciliation status. Eleven closed; five open or partially compliant.

This is the document that says what the code does versus what it was specified to do. If you read one artifact, read this one. The README and `TRANSPARENCY.md` both point here, and the case study (`what-the-framework-caught.md`, `what-the-framework-did-not-catch.md`) cites its rows.

**Read it for:** the divergences the audit found, the resolution for each, and the five rows that remain open.

### 2. Problem Definition Record (A01)

**File:** `Problem Definition Record (A01).md`

The decision the analysis supports, the decision-maker, the analysis's contribution to each decision, and the boundary of what the analysis will and will not address.

**Read it for:** what the pipeline is *for*, and what it is not for. If a claim in the README seems to exceed what the analysis supports, A01 §3 is the boundary that the claim should be checked against.

### 3. Data Specification (A03)

**File:** `Data Specification (A03).md`

Provenance, sampling, missingness handling, leakage prevention, and fitness-for-purpose. The unit-of-analysis and target-construction sections are the two that mattered most in the reconciliation.

**Read it for:** where the data comes from, what its gaps are, and how the pipeline handles them. A03 §9 is the full limitation list (L1–L12, D1–D4).

### 4. Methodology Document (A05)

**File:** `Methodology Document (A05).md`

The mechanism: how PD, LGD, EAD, staging, and ECL are computed, in what order, with what inputs. This is the execution-check reference — a second analyst reading it should be able to reproduce the output.

**Read it for:** the formulas, the order of operations, and the bounds. If a number in the README seems to come from nowhere, A05 is where its derivation is.

### 5. Decision Criteria Register (A07)

**File:** `Decision Criteria Register (A07).md`

The pre-registered criteria, thresholds, and fail conditions the pipeline is tested against. Frozen before execution. The AP-02 and AP-03 failures and the AP-05 `NOT_ASSESSED` state are recorded against these thresholds.

**Read it for:** the standards the pipeline was measured against, and the anti-gaming rule (A07 §2) that governs how a threshold can change.

### 6. Feature Decision Log (A04)

**File:** `Feature Decision Log (A04).md`

Per-feature inclusion/exclusion, the leakage test, and the `KNOWN_LEAKAGE` list (§1.3). The list is the authoritative enumeration; A03 §7.1 references it rather than duplicating it.

**Read it for:** which features are in and out, and *why* — particularly the difference between a collinearity exclusion and a leakage exclusion, which are recorded separately.

### 7. Method Specification (A08)

**File:** `Method Specification (A08).md`

The judgment record: why each technique was chosen, what was rejected, and what its limitations are. The methodology document (A05) says *what* the pipeline computes; the method specification says *why this technique and not another*.

**Read it for:** the alternatives considered and the rationale. If a methodology choice seems arbitrary, A08 is where its argument should be.

---

## The artifacts at a glance

| ID | Artifact | Records | Status |
|---|---|---|---|
| **A01** | Problem Definition Record | The decision, the decision-maker, the boundary | Complete |
| **A03** | Data Specification | Provenance, missingness, leakage prevention, fitness for purpose | Complete |
| **A04** | Feature Decision Log | Feature inclusion/exclusion, the `KNOWN_LEAKAGE` list | Complete; D-08 partially compliant |
| **A05** | Methodology Document | The mechanism (PD, LGD, EAD, staging, ECL) | Complete; the mechanism is the authority |
| **A07** | Decision Criteria Register | Pre-registered criteria, thresholds, anti-gaming rule | Complete; frozen |
| **A08** | Method Specification | Technique choices, rationale, alternatives, limitations | Complete; §7.4 has one open rationale |
| **A09** | Reconciliation Record | Spec-vs-implementation divergences and resolutions | Complete; five rows open or partially compliant |

**A02 and A06 are absent by design.** The project has no separate Analytical Specification (A02) or Risk and Validation Plan (A06). The analytical specification is subsumed into A01 and A05; the validation plan's scope is A09's. The gaps are intentional and traceable, not missing documents.

---

## How the artifacts relate

The seven artifacts are three pairs plus the reconciliation record:

A01 (the decision) ──▶ A05 (the mechanism) ──▶ A07 (the criteria)
│ │
▼ ▼
A03 (the data) ──▶ A04 (the features)
│
▼
A08 (the judgment)
│
▼
A09 (the reconciliation)


- **A01 and A05** are the *specification* of what the pipeline is for and how it computes.
- **A03 and A04** are the *data and feature* specification — what the pipeline has to work with.
- **A07** is the *criteria* — what the pipeline is tested against.
- **A08** is the *judgment* — why each technique, and what was rejected.
- **A09** is the *audit* — the comparison of the specification against the implementation.

A09 is the only artifact that refers to the others by row number (D-01, D-02, …). A reader who wants to trace a specific divergence reads A09 first, then follows the reference to the artifact it cites.

---

## What the artifacts are not

- **They are not a validation report.** There is no independent validation of this pipeline. NB03 (the validation notebook) has not been written. The verdict fields in `ecl_results.json` (`risk_score`, `risk_rating`, `recommendation`, `validation_verdict`, `fairness_status`) are **reserved** for NB03, not authored.
- **They are not a compliance claim.** IFRS 9 compliance is a determination an institution makes against its regulatory obligations, not a claim a demonstration can make for itself. The artifacts record what the pipeline does and does not do; they do not certify it.
- **They are not a production specification.** The parameters are specified, not fitted; the data is public and U.S.-only; the portfolio figures are loan-month sums, not distinct-loan sums (L11).

For the full statement of what the project is and is not, read the top-level [`README.md`](../README.md) and [`TRANSPARENCY.md`](../TRANSPARENCY.md).

---

## For a reviewer

If you are reviewing the project, the order above is the review order, not just the reading order:

1. **A09 first** — the reconciliation record tells you what the audit found and what remains open. It is the starting point, not the ending point.
2. **A01 second** — the boundary. Check whether the README's claims stay inside it.
3. **A03 and A05** — the specification. Check whether the mechanism is reproducible from A05, and whether A03's limitation list covers the gaps you would look for.
4. **A07** — the criteria. Check whether the thresholds are the ones the README reports, and whether the failures are recorded rather than reclassified.
5. **A04 and A08** — the judgment. Check whether the exclusions and the technique choices are argued, not just stated.

The artifacts are written to be checked against each other. If a claim in one artifact contradicts a claim in another, the contradiction is a finding — the reconciliation record is where contradictions should have been caught, and any that remain are either recorded as open or are a defect in the record itself.
