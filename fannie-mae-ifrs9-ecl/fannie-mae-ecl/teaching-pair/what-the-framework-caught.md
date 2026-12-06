# What the framework caught

A case study in applying the artifact set (A01–A09) to the Fannie Mae IFRS 9 ECL pipeline. This document lists the divergences the reconciliation found, the resolution type for each, and the specific artifact that surfaced it. The complement — what the framework did *not* catch — is in `what-the-framework-did-not-catch.md`. The two documents are the case study; reading only one is reading half of it.

**Baseline:** the six-notebook pipeline (NB01 Data Loading & Cleaning, NB02 EDA, NB03 PD/LGD/EAD Calibration, NB04 Stress Testing, NB05 Compliance Reporting, NB06 Power BI Export), as committed. The reconciliation is against the specification set A01–A08. The baseline run ID for NB01 is `20261202_153118`; for the reconciled NB02, `20261203_125831`.

**The framework's claim:** the artifact set, applied to a pipeline, catches divergences between what the pipeline was specified to do and what it does. This document is the evidence for that claim. The `did-not-catch` document is the limit on it.

---

## The catches

### D-01 and D-02 — The PD construction was not reproducible (A05 §3.1)

**What the spec said.** A05 §3.1 specifies a fixed-domain PD construction: each feature term is clipped to [0,1] before weighting, the weights sum to 1.0, and no sample-dependent division is used.

**What the code did.** NB01 normalized the risk score by dividing by the sample maximum (`risk_score / max(risk_score)`), and the feature terms were not clipped. The consequence: the same loan received a different PD in different samples, and the FICO term was inverted (a higher FICO made a loan *riskier*, which is backwards).

**What caught it.** The reproducibility standard (`conventions/reproducibility-standard.md`) applied to A05 §3.1. The standard's test — "given this specification and the inputs it names, would a second analyst produce the same output?" — fails at the `max()` division, because `max()` depends on the sample, which is not a named input. The inverted FICO term fails at "the operations are stated in order," because the inversion isn't stated at all.

**What was resolved.** CODE. NB01 is amended to the fixed-domain construction. The divergence is recorded in A09 D-01/D-02. The reconciled NB01 is the successor.

**Why this matters.** The PD construction is the input to the ECL figure. A PD that depends on the sample means the ECL depends on the sample, which means the ECL is not a property of the portfolio — it is a property of the portfolio *and the sample that happened to be drawn*. A reviewer who asks "is this ECL figure reproducible?" gets "yes, as long as you use the same sample, which is not a property of the data" — which is not a reproducibility answer.

### D-03 — The missingness threshold conflict (A03 §4.1 vs. NB01)

**What the spec said.** A03 §4.1 stated a missingness threshold of 20% for investigation and 50% for drop.

**What the code did.** NB01 dropped at 50% only; it did not have a 20% investigation flag. The two-tier rule existed in the spec, not in the code.

**What caught it.** The data specification's `Rule | What it means` structure, when compared against the notebook's handling section. A03's two-tier rule was a table with two rows; NB01 had one `if >50%: drop`. The difference is visible when the spec is read against the code.

**What was resolved.** SPEC and CODE. The spec was clarified as two-tier (D-03), and the code was amended to add the 20% investigation flag. In the reconciled NB01, the flag is computed and printed, and the drop tier is executed.

**Why this matters.** The missingness threshold is not a detail; it is a control on how much imputation is acceptable. A 50%-only rule says "drop only when imputation is impossible"; a two-tier rule says "flag at 20%, drop at 50%." The spec's two-tier rule was the right control; the code had only half of it. The reconciliation is what made the half visible.

### D-04 and L11 — The unit of analysis was not verified (A03 §1.2, A01 L11)

**What the spec said.** A03 §1.2 states that the unit-of-analysis check will be performed at load, and that if the sample is loan-month rows (not distinct loans), all portfolio figures must be recomputed on a loan-level basis. A01 L11 records the limitation if the check is unresolved.

**What the code did.** NB01 took a 100,000-row random sample of the Fannie tape, which is a loan-month panel, and treated each row as a loan. It did not check whether `ID` repeated.

**What caught it.** The specification's L11 note, when compared against the notebook. The check was specified and not implemented. The reconciled NB01 added the check:

> `L11 check: rows=100000, unique IDs=65057, repeats=34943`
> `L11 CONFIRMED: sample is loan-month rows, not distinct loans`

**What was resolved.** CODE for the check; RECORD for the limitation. The check is implemented (D-04), and the limitation is confirmed open (L11). All portfolio figures are qualified accordingly.

**Why this matters.** The reconciliation did not *fix* L11; it *confirmed* it. A 100,000-row sample with 65,057 unique IDs means the "portfolio" is 35,000 loan-month observations, not 65,000 loans. The portfolio ECL figure is a sum over loan-month rows. The spec said this was a risk; the check confirmed the risk was real. This is the framework catching an issue and then confirming it cannot be closed within the demonstration's scope — which is a stronger result than catching an issue and fixing it.

### D-05 and L12 — The target construction was unverified (A01 L12, A03 §1.1)

**What the spec said.** A01 L12 records that `TARGET`'s construction is unverified — it may be a loan-month delinquency flag, a loan-level default flag, or a hybrid. A03 §1.1 says the evidence will be recorded.

**What the code did.** NB01 renamed `TARGET` to `default` without checking what `TARGET` was. The pipeline treated `default` as a default flag.

**What caught it.** The specification's L12 note, and the evidence the reconciled NB01 records:

> `L12 check: TARGET rate=0.9390%`
> `L12 check: TARGET by DPD_INT: DPD_INT=0 → 0.008021, DPD_INT=1 → 1.000000`

The evidence is unambiguous: `TARGET` groups perfectly with `DPD_INT` — 100% at `DPD_INT=1`, 0.80% at `DPD_INT=0`. That is the signature of a loan-month delinquency flag, not a loan-level default flag.

**What was resolved.** CODE for the check; **L12 closed** on the evidence. The six-notebook pipeline's Stage 3 is a month-in-delinquency indicator, not a credit-impaired population. The reconciled NB02's `stage_disclosure` records this: the 0.94% Stage 3 share is the share of loan-month observations in a delinquent reporting month, not the share of loans that have reached a credit event.

**Why this matters.** This is the framework's strongest catch. The pipeline reported a "default rate" and a "Stage 3 share" that meant something other than what they appeared to mean. The reconciliation caught the difference, recorded the evidence, and closed the limitation — not by resolving it in the pipeline's favor, but by *changing what the number means*. The 0.94% is still 0.94%; the *interpretation* is corrected.

### D-06 — The synthetic fallback was silent (A03 §2.3)

**What the spec said.** A03 §2.3 permits a synthetic fallback only if it is loud, recorded as `NON_AUTHORITATIVE`, and named so downstream artifacts cannot cite it as real.

**What the code did.** NB01 fell back to synthetic data on any exception, and saved the output under the same `data/fannie_mae_final_clean.csv` name. A reader could not tell a synthetic run from a real one by looking at the file.

**What caught it.** The spec's fallback rule, when compared to the code's `return create_synthetic_fannie_mae_data(...)` on the exception path, and the save line that does not distinguish the two.

**What was resolved.** SPEC and CODE. A03's fallback rule was clarified (loud, recorded, non-authoritative, named with a `*_synthetic.csv` suffix), and the reconciled NB01 implements it: `NON_AUTHORITATIVE = True`, a filename suffix, and a flag in the audit log and the quality report.

**Why this matters.** A synthetic run that looks like a real run is worse than no run, because it produces numbers that are citable and meaningless. The spec's fallback rule was the control; the code was the gap. The reconciliation closed the gap.

### D-07 — AP-02 fired, and the failure was retained (A07 §1, A07 §3.1)

**What the spec said.** A07's AP-02 criterion is "LGD benchmark 40–60%," with an investigate band of 35–65% and a fail condition of "outside 30–70%."

**What the code did.** NB02 measured `lgd_final` mean at 13.16% — well outside the 30–70% fail band. AP-02 FAILED.

**What caught it.** The register's own guards, fired against the frozen thresholds. The reconciliation record's D-07 row is the trace: `AP-02 FAILED; threshold unchanged.`

**What was resolved.** RECORD. The failure is disclosed. The threshold is not changed. The A07 §3.1 worked example — historically abstract — is now this run's actual result.

**Why this matters.** This is the anti-gaming rule working. A pipeline that reports its own failure is a pipeline whose pass criteria mean something. A pipeline that reclassifies the benchmark to make the failure pass is a pipeline whose criteria are decoration. The framework's contribution here is not that AP-02 fired; it is that AP-02 firing was *recorded* rather than smoothed away. The register's value is the failure it reports, not the passes.

### D-13 — AP-03 fired, and the young-portfolio cause was disclosed (A07 §1, A07 §3)

**What the spec said.** AP-03's EAD/UPB ratio threshold is 60–75%, with a fail condition of "outside 50–85%."

**What the code did.** NB02 measured the EAD/UPB ratio at 87.10% — outside the 50–85% fail band. AP-03 FAILED.

**What caught it.** The register's guards, and the A07 §3 note that AP-03 is expected to fire on a young portfolio.

**What was resolved.** RECORD, with the young-portfolio cause disclosed. The failure is recorded; the disclosure is that the portfolio's loans are aged 7–31 months, so prepayment and curtailment have had little time to act. The EAD ratio reflects the young portfolio, not a pipeline defect.

**Why this matters.** This is a different resolution from D-07. D-07's failure is a *benchmark mismatch* (the constructed LGD is not the empirical loss severity); D-13's failure is a *known consequence of the data* (a young portfolio). Both are recorded, both are disclosed, and neither is fixed. The framework's contribution is the distinction: a failure with a known cause is different from a failure with a contested cause, and the reconciliation record makes the difference visible.

### D-15 — AP-05 was marked NOT_ASSESSED, not PASS (A07 AP-05)

**What the spec said.** AP-05's threshold is "≥1.5× historical (2008–2010 average)."

**What the code could do.** NB02 could compute only the within-run Severely-Adverse / Baseline ratio (4.04×). It could not compute the ratio against the 2008–2010 historical average, because that series is not in the dataset.

**What caught it.** The spec's threshold, compared against the code's available inputs. The threshold names a comparison the data cannot supply.

**What was resolved.** RECORD. AP-05's state is `NOT_ASSESSED`, with the computed within-run ratio recorded alongside for transparency. Reporting PASS or FAILED on the within-run ratio would claim adequacy the data cannot support.

**Why this matters.** This is the framework catching a *criterion* that cannot be assessed, rather than a pipeline that fails it. The distinction is subtle and important: a pipeline that fails AP-05 is a pipeline whose scenario severity is inadequate; a pipeline for which AP-05 cannot be assessed is a pipeline whose scenario severity is *unknown*. `NOT_ASSESSED` is the honest state; `PASS` on a different ratio would be a false claim of adequacy.

---

## What the framework caught, summarized

| A09 row | What it caught | Resolution type | What was resolved |
|---|---|---|---|
| D-01, D-02 | Non-reproducible PD construction (sample-dependent normalizer, inverted FICO) | CODE | NB01 amended |
| D-03 | Missingness threshold conflict (20% vs 50%) | SPEC, CODE | Two-tier rule; both tiers implemented |
| D-04, L11 | Unit of analysis not verified (loan-month panel) | CODE, RECORD | Check implemented; limitation confirmed open |
| D-05, L12 | Target construction unverified (TARGET is a delinquency flag) | CODE, RECORD | Check implemented; limitation **closed** on the evidence |
| D-06 | Silent synthetic fallback | SPEC, CODE | Loud, recorded, non-authoritative fallback |
| D-07 | AP-02 failure (LGD 13.16% vs 30–70% band) | RECORD | Failure disclosed; threshold retained |
| D-13 | AP-03 failure (EAD/UPB 87.10% vs 50–85% band) | RECORD | Failure disclosed; young-portfolio cause stated |
| D-15 | AP-05 cannot be assessed (no 2008–2010 series) | RECORD | State is NOT_ASSESSED, not PASS |

The framework's claim is that a specification set, applied to a pipeline, catches divergences and records their resolutions. The table above is the case study's evidence for the claim: eight rows, eight catches, six fixed, two disclosed, and one — L12 — *closed* by the evidence the check produced.

---

## What the framework did not catch

See `what-the-framework-did-not-catch.md`. The short version: the framework caught what the specifications asked about; it did not catch what the specifications did not ask about. The `did-not-catch` document lists the gaps.
