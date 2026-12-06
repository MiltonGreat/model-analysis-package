# What the framework did not catch

The complement to `what-the-framework-caught.md`. This document lists the divergences and gaps the reconciliation *did not* catch, the reasons, and what a stronger framework would need to do. The two documents are the case study; this one is the limit on the claim.

**The framework's honesty test:** a framework that reports only its catches is a framework that is claiming completeness it cannot demonstrate. The framework is credible to the extent that it names its misses. This document is that naming.

---

## The misses

### M-1 — The predictor matrix still contains most of the `KNOWN_LEAKAGE` fields

**What A04 §1.3 specifies.** The `KNOWN_LEAKAGE` list names post-origination performance fields (delinquency history, UPB change history, servicing flags, rate-spread history, the entire `*_3M`/`*_6M`/`*_12M` rolling-window family) as excluded from any predictor matrix.

**What the pipeline does.** The clean frame inherits all of those fields. The six-notebook pipeline does not explicitly exclude them from the modeling steps; the one visible exclusion in the EDA is `delinquency_state` (which is target-derived), not the broader leakage list.

**Why the framework did not catch it.** A04 §1.3 specifies the *list*; it does not specify the *check* that verifies the list is applied. A pipeline can comply with the list as a document and not comply with it in the modeling. The reconciliation compared the specification to the pipeline and found the specification incomplete — it does not require the pipeline to apply the list.

**What a stronger framework would need.** A specification requirement that the model-building step *asserts* the absence of every `KNOWN_LEAKAGE` field from the predictor matrix, with the assertion recorded. A list is not a control; an assertion is.

**A09 status.** D-08 is "partially compliant" and open.

### M-2 — The PD and LGD constructions are duplicated in NB02

**What the framework did not say.** Nothing in A05 §3.1 or A04 specifies where the PD and LGD constructions live. They are in NB01, and they are *also* in NB02, as a fallback when NB01's columns are absent.

**What the pipeline does.** NB02 has a PD-LGD fallback that recreates the constructions from the available risk factors when `pd_estimate` or `lgd_final` is absent. The fallback uses the same `max()` normalizer that D-01/D-02 fixed in NB01. On a normal run, NB01's columns are present and the fallback is not exercised. But the fallback exists, it is reachable, and it is not the same construction as NB01's.

**Why the framework did not catch it.** A05 §3.1 specifies the construction; it does not specify *where* the construction lives, or that it must live in exactly one place. A specification that says "PD is constructed as X" is compatible with two notebooks constructing it as X and as X'. The specification is about the algorithm, not about the deployment.

**What a stronger framework would need.** A05 §3.1 should specify the location: "the PD construction is in NB01; no downstream notebook constructs PD." A specification with a location requirement is a specification that catches duplication.

**A09 status.** Not currently a row. The duplication is a candidate for a new row (M-2), and the reconciliation should record it.

### M-3 — The vintage analysis treats a reporting month as an origination cohort

**What the framework did not say.** Nothing in the specification set requires the vintage analysis to distinguish a reporting month from an origination cohort.

**What the pipeline does.** NB02 parses `YEARMONTH` to a datetime and groups by year, calling the result a "vintage." `YEARMONTH` is the reporting month, not the origination month. The "vintage" is therefore a calendar-month pattern, not an origination cohort.

**Why the framework did not catch it.** The specification set has no row for the vintage analysis. The methodology document specifies PD, LGD, EAD, staging, and ECL; the EDA's vintage analysis is a descriptive step, not a specified mechanism. A specification that doesn't cover the analysis can't catch a mistake in the analysis.

**What a stronger framework would need.** An A05 section on the descriptive analyses, specifying what each one is intended to show and what its input constraints are. "Vintage analysis by origination cohort" is a different specification from "vintage analysis by reporting month," and the difference should be stated.

**A09 status.** Not currently a row. Candidate for a new row (M-3).

### M-4 — The reconciliation closed L12 but left L11 confirmed open, and the difference is recorded but not resolved

**What the framework did.** The reconciliation closed L12 on the evidence (TARGET is a loan-month delinquency flag) and confirmed L11 open (the panel is loan-month, not loan-level). Both are in A09.

**What the framework did not do.** It did not close L11. Loan-level deduplication is a data-engineering task that the demonstration does not perform. The portfolio ECL figure is a sum over loan-month rows, and the reconciliation records this — but it does not fix it.

**Why this is a "did not catch."** It is not a *miss* in the sense of a divergence that was not noticed. It is a *known* gap that the framework correctly identifies and correctly declines to resolve. The distinction matters for the honesty of the case study: the framework did not catch L11 in the sense of *fixing* it, but it caught it in the sense of *recording* it. The case study should be explicit about which kind of catch it is.

**What a stronger framework would need.** Nothing — this is a scope limit, not a framework limit. The demonstration does not perform loan-level deduplication, and the framework correctly records the gap. A stronger framework would catch this gap in a future project with the data-engineering scope to close it.

**A09 status.** L11 confirmed open, by design.

### M-5 — The reconciliation did not re-audit the six-notebook pipeline's later notebooks (NB03–NB06)

**What the framework did.** The reconciliation audited NB01 and NB02 against the specification set. The reconciled NB01 and NB02 are the successors.

**What the framework did not do.** It did not audit NB03–NB06 against the specification set. Those notebooks are from the six-notebook pipeline and describe a project the current code does not produce; the reconciliation focused on NB01/NB02 because those are the notebooks whose code the specification set covers.

**Why this is a "did not catch."** The specification set is about the pipeline's *core* (data, PD/LGD/EAD, staging, ECL, guards). NB03–NB06 are downstream reporting and export steps. The specification set has an A05 section on the ECL computation, and NB03's calibration summary is consistent with it, but NB04's stress-testing, NB05's compliance report, and NB06's Power BI export are not covered by A01–A08. A reconciliation against the specification set is a reconciliation of the parts the specification set covers.

**What a stronger framework would need.** Either (a) the specification set extended to cover NB04–NB06, or (b) an explicit boundary statement that the specification set covers NB01–NB02 and not the reporting steps. The framework currently has neither; the case study should state the boundary.

**A09 status.** Not currently a row, because the specification set's scope is not stated as a row. The boundary belongs in A09 §3 ("What this record does not do").

### M-6 — The framework's own specifications were not validated against the standard

**What the framework did.** It reconciled the code against the specifications.

**What the framework did not do.** It did not reconcile the specifications against the standard. A05 says "IFRS 9 §5.5.9 requires X"; the framework did not verify that §5.5.9 says X. A07 says "the threshold is 1.5× historical"; the framework did not verify that 1.5× is the right threshold for the standard. The specifications are *assumed* to be consistent with the standards they cite; the framework does not check that assumption.

**Why this is a "did not catch."** The framework's job is to catch divergences between the specification and the code. It is not to catch divergences between the specification and the standard. A specification that is internally coherent and consistent with the code can still be wrong against the standard it claims to implement. The framework does not catch this, and it should not claim to.

**What a stronger framework would need.** A separate artifact — an A10, or a section of A09 — that reconciles the specifications against the standards. That artifact is a *regulatory mapping*, not a *reconciliation*, and it is a different skill (reading the standard) from the framework's core skill (reading the specification against the code).

**A09 status.** Not currently a row. This is a scope boundary of the framework, not a miss within its scope.

### M-7 — The case study's claim is not tested against a failure case

**What the framework did.** It produced a case study (this document and its complement) that demonstrates catches.

**What the framework did not do.** It did not test its claim on a case where the framework *should* have caught something and *didn't*, and it did not test on a case where the framework *did* catch something that turned out to be a false positive. A framework is tested by its false negatives and false positives, not only by its true positives.

**Why this is a "did not catch."** The case study is a demonstration, not a validation. A demonstration shows the framework working; a validation shows the framework *working in the presence of the cases that would test it*. The framework has not been validated; it has been demonstrated. The two are different, and the case study should say so.

**What a stronger framework would need.** A validation of the framework against multiple pipelines, with known-good and known-bad cases. That is a different project.

**A09 status.** N/A — this is a scope boundary of the framework, not a row.

---

## The misses, summarized

| Miss | What it is | Why the framework did not catch it | A09 status |
|---|---|---|---|
| M-1 | `KNOWN_LEAKAGE` list not applied in the predictor matrix | The spec specifies the list, not the assertion | D-08 partially compliant |
| M-2 | PD/LGD constructed in both NB01 and NB02 | The spec specifies the algorithm, not its location | Candidate for new row |
| M-3 | Vintage analysis treats reporting month as origination cohort | The spec doesn't cover the vintage analysis | Candidate for new row |
| M-4 | L11 not fixed (loan-level deduplication not performed) | Scope limit; framework records the gap, doesn't close it | L11 confirmed open, by design |
| M-5 | NB03–NB06 not audited | Specification set's scope covers NB01–NB02 | Boundary should be stated in A09 §3 |
| M-6 | Specifications not validated against standards | Framework reconciles code against spec, not spec against standard | Scope boundary of the framework |
| M-7 | Claim not tested against a validation case | The case study is a demonstration, not a validation | Scope boundary of the framework |

---

## What a reader should take from the two documents

The framework catches what the specifications ask about. It does not catch what the specifications do not ask about. The eight catches in `what-the-framework-caught.md` are the evidence for the claim; the seven misses in this document are the limit.

**The two documents are the case study.** A case study that lists only the catches is a marketing document. A case study that lists the catches and the misses is a case study. The framework's credibility is not that it caught eight things; it is that it named seven things it did not catch. A reader who trusts the framework is trusting the naming, not the catching.

**The misses fall into two kinds:**

1. **Gaps within the framework's scope** (M-1, M-2, M-3, M-5). These are misses the framework *could* have caught if its specifications had been more complete. They are candidates for new A09 rows, and a stronger framework (with more specific specifications) would catch them.

2. **Boundaries of the framework's scope** (M-4, M-6, M-7). These are misses the framework *should not* catch, because they are outside what the framework is designed to do. They are scope boundaries, not gaps. A framework that claimed to catch M-6 would be over-claiming; a framework that claimed to catch M-7 would be a validation, not a framework.

**The distinction matters for a reader who is evaluating the framework.** A framework with many gaps is a weak framework; a framework with clear boundaries is a usable one. The cases above are a mix, and the case study is credible to the extent that it says which is which.
