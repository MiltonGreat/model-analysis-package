# Artifact numbering

The governance artifacts are numbered A01 through A09. The numbering is not sequential, and the gaps are not errors. This document explains the scheme, what each number refers to, and why some numbers are missing.

## The numbers and what they refer to

| ID | Artifact | File |
|---|---|---|
| A01 | Problem Definition Record | `governance/problem-definition-record.md` |
| A02 | Analytical Specification (methodology inputs) | `governance/analytical-specification.md` *(when present)* |
| A03 | Data Specification | `governance/data-specification.md` |
| A04 | Feature Decision Log | `governance/feature-decision-log.md` |
| A05 | Methodology Document | `governance/methodology-document.md` |
| A06 | Risk and Validation Plan | `governance/risk-validation-plan.md` *(when present)* |
| A07 | Decision Criteria Register | `governance/decision-criteria-register.md` |
| A08 | Method Specification | `governance/method-specification.md` |
| A09 | Reconciliation Record | `governance/reconciliation-record.md` |

## Why the numbering is not sequential

The numbering reflects the order in which the artifacts were *conceived*, not the order in which a reader should read them. Some numbers (A02, A06) are present in some projects and absent in others; the numbering is stable across projects, so a reference to "A05" means the same thing regardless of which project it's in. A project that doesn't have an A06 has a gap at A06 — the gap is intentional and traceable, not an error.

**The gaps are the trace of what the project did not need.** A project that started with the Problem Definition Record (A01) and the Data Specification (A03) but never wrote a separate Analytical Specification (A02) has a gap at A02 that tells a reader something about how the project was organized. A reader who sees A01 → A03 → A04 without A02 knows that the analytical specification was subsumed into another artifact, and can ask where. A gap that is named is a gap a reader can check; a gap that is silently renumbered is a gap that looks like a mistake.

## The reading order

The artifacts are not meant to be read in numerical order. The recommended reading order is:

1. **A09 (Reconciliation Record)** — read this first. It tells you what the project does versus what it was specified to do, what was fixed, and what remains open. A reader who reads only one artifact should read this one.
2. **A01 (Problem Definition Record)** — what decision the analysis supports, who decides it, and what the boundary is.
3. **A03 (Data Specification)** — where the data comes from, what its gaps are, how they are handled.
4. **A05 (Methodology Document)** — the mechanism: what the pipeline computes, in what order, with what inputs.
5. **A07 (Decision Criteria Register)** — the criteria the pipeline is tested against, frozen before execution.
6. **A04 (Feature Decision Log)** — which features are in and out, and why.
7. **A08 (Method Specification)** — why each technique was chosen, and what was rejected.
8. **A02, A06** — if present, the analytical specification and the risk/validation plan.

The reading order is the *review* order, not the *authoring* order. The artifacts are written in the order the project makes the decisions, and read in the order a reviewer would check them.

## What "A09" means when the project has no A09

Every project has an A09. The Reconciliation Record is not optional — it is the artifact that makes the specification set checkable. A project that has not written A09 has not finished the specification, even if it has written A01–A08.

The reconciliation record's job is to compare the specification against the implementation. If the implementation is the code and the specification is A01–A08, then A09 is where the comparison happens. A project that skips A09 is a project whose specification set has not been audited — the artifacts exist, but no one has checked whether the code matches them.

## Why stable numbering matters

The numbers are cross-referenced from:
- **The code comments** (`# D-01 (A09): ...`).
- **The audit logs** (referring to "A03 §2.3" or "A05 §3.1").
- **The other artifacts** (`A07 §3.1` refers to A09's worked example).
- **The repository README** (which cites the artifacts by ID).

If the numbering changed per project, every cross-reference would break. Stable numbering means a reference to "A09 D-07" is unambiguous regardless of which project it appears in. The cost is that some numbers are unused in some projects; the benefit is that every reference resolves.

## When a number can be reused

A number is never reused for a different artifact. A02 is "Analytical Specification" in every project that has an A02, and it is absent in every project that doesn't. If a future project needs a different artifact at that slot, it gets a new number (A10, A11, ...), not a reuse of A02.

The rule is: **numbers identify artifacts, not positions in a sequence.** A02 means "Analytical Specification" the way a part number means a part, not the way a chapter number means a position in a book.
