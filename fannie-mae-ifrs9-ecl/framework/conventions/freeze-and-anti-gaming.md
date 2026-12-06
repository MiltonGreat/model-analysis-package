# Freeze and anti-gaming

The Decision Criteria Register (A07) pre-registers the criteria, thresholds, and fail conditions the pipeline is tested against. It is **frozen** before execution, and it is **not modified by results**. This document states the freeze rule and the anti-gaming provision, and explains why both exist.

## The freeze rule

**The register is frozen before any tool runs.** The freeze timestamp is recorded in the register's metadata block. The pre-freeze register is the document; the frozen register is a tagged version of it.

What this requires:

1. **The criteria are written before the run.** Not after, not during. Before.
2. **The criteria are frozen at a specific timestamp.** The metadata block records the timestamp, and the audit log for the run records it too. A criteria document with no freeze timestamp is a document written after the fact.
3. **The register is not modified by results.** The results of a run do not change the criteria. If a criterion fires, the criterion fires; the register does not "adjust" to make the criterion pass.

## The anti-gaming provision

**Any change to a criterion after freeze requires a version bump and disclosure.** The change must be reported alongside the original criterion:
1. A criterion may not be changed after freeze without a version bump.
2. The change must be disclosed alongside the original criterion — the original is not erased.
3. The register must show both the pre-freeze criterion and the post-freeze change.

What this requires:

- **A version bump.** Changing a criterion is a new version of the register, not an edit to the existing one. The version numbering is what makes the change visible.
- **A disclosure.** The change is recorded in the version history with the rationale. A reader can see both the original criterion and the change.
- **The original is retained.** The original criterion is not deleted from the register. A reader who wants to know what the criterion *was* can find it.

## Why the freeze rule exists

A post-hoc correlation scan or a post-hoc benchmark reclassification cannot distinguish a true standard from a tuned one. Freezing the criteria before inspection is what makes a failure meaningful.

If a criterion is set after the results are seen, the criterion is a *description* of the results, not a *test* of them. A description can be accurate and still not be a test — because it can't fail. The freeze rule is what makes the criterion a test.

## Why the anti-gaming provision exists

The anti-gaming provision is the acknowledgment that criteria sometimes *should* change — but that the change is itself a governance event, not an edit.

A register that reports a failure as a failure is a **contract**: it commits the project to a standard, and it reports whether the project met it. A register that reclassifies the benchmark is a **document**: it describes what the project did, and it calls it a standard after the fact.

The anti-gaming provision is the line between the two. It does not forbid changing a threshold; it forbids changing it *silently*, and it forbids erasing the original. The change is allowed, but it has to be visible, and the original has to remain.

## A worked example

The register's AP-02 criterion is "LGD benchmark 40–60%". The measured LGD on this pipeline is 13.16% — well outside the 30–70% fail band. The register reports:

> **AP-02 (v1.0): LGD benchmark 40–60%. Result: 13.16%. Status: FAILED.**

This is the correct behavior. The criterion fired. The failure is reported as a failure.

Now consider a weaker response:

> **AP-02 (v1.1): LGD benchmark 10–20%. Result: 13.16%. Status: PASSED.**

This is not a version bump with disclosure. This is reclassification without acknowledgment of the original. A reader sees a passed criterion and has no way to know the criterion was changed to match the result. This is the anti-gaming violation.

Now consider a stronger response:

> **AP-02 (v1.0): LGD benchmark 40–60%. Result: 13.16%. Status: FAILED.**
> **AP-02 (v1.1, after the failure): the LGD benchmark is re-scoped to a *disclosure* criterion. The benchmark was drawn from empirical loss severity on U.S. mortgage books and does not apply to a *constructed* LGD that is a function of PD. The original benchmark is retained in v1.0. The failure is reported as a failure, not reclassified. AP-02a is added: constructed LGD must be disclosed as constructed.**

This is the correct response to a failure that reveals a criterion mismatch. The criterion is not changed to make the result pass; the criterion's *applicability* is disclosed, and a new criterion is added to test what the old criterion was trying to test. The original is retained.

## What the freeze rule and anti-gaming provision do not require

- **They do not require every criterion to pass.** A register whose criteria all pass is either a very good pipeline or a very lenient register. A register whose criteria are all tuned to pass is the anti-gaming violation.
- **They do not require the analyst to know the answer in advance.** The freeze rule requires the criteria to be set before the *run*, not before the *project*. A criterion set after the specification is written but before the code is run is still a valid pre-registration.
- **They do not require the register to be the only source of truth.** The audit log, the DCR's results section, and the reconciliation record are all part of the record. The register is the *criteria*; the results are recorded elsewhere. The two are separate artifacts and must stay separate.

## Where the freeze and anti-gaming provisions are recorded

- **A07 §1** — the criterion catalogue, frozen before execution.
- **A07 §2** — the freeze and anti-gaming provision, verbatim.
- **A07 §3** — the worked example (AP-02 v1.0 → v1.1).
- **A07 §7.2** — the version history, which records the criteria changes.
- **A07 §9** — the completeness check, which includes the freeze timestamp.

The freeze rule and the anti-gaming provision are not separate documents. They are the rules of the register, and they live in it.
