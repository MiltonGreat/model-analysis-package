# NOT_ASSESSED is not the same as PASSED

**The finding.** A criterion whose intended comparison is unavailable is `NOT_ASSESSED`, not `PASS` and not `FAILED`. Reporting `PASS` on a different comparison is a false claim of adequacy; reporting `FAILED` on a different comparison is a false claim of inadequacy. The honest state is the one that says: the criterion cannot be assessed with the data available, and the within-run comparison is recorded for transparency but does not answer the criterion.

**Where this surfaced.** A07 AP-05, in the Fannie Mae reconciliation. AP-05's threshold is "≥1.5× historical (2008–2010 average)." The Fannie data does not contain a 2008–2010 ECL series, so the threshold's comparison cannot be computed. The pipeline could compute only the within-run Severely-Adverse / Baseline ratio (4.04×). Reporting `PASS` on the within-run ratio would claim the scenario severity meets the threshold; reporting `FAILED` would claim it doesn't. Neither is true. The state is `NOT_ASSESSED`, with the computed within-run ratio recorded alongside. A09 D-15 records this.

**The generalization.** A criterion has three states, not two: it can pass, it can fail, or it can be *unassessable with the data available*. The third state is not a hedge; it is a factual claim about the data and the criterion. A criterion whose comparison requires data the project doesn't have is a criterion the project cannot answer. The honest record says so.

**The test.** When a criterion fires or fails, ask: *is the failure on the criterion's comparison, or on a substitute?* A failure on the criterion's comparison is a real failure. A failure on a substitute is not a verdict on the criterion; it is a verdict on the substitute. A `PASS` on a substitute is worse than a `FAILED` on the criterion, because the `PASS` claims adequacy the criterion cannot support.

**Why the alternative is tempting.** The alternative — report `PASS` with a caveat — is tempting because the caveat *is* in the output, and a reader who reads the caveat will understand. The problem is that a `PASS` is a stronger signal than a caveat is a qualification: a reader who sees `PASS` and skims the caveat concludes the criterion passed. The `NOT_ASSESSED` state is the one that cannot be skimmed as `PASS`.

**Why `FAILED` is equally wrong.** The opposite error — report `FAILED` on the substitute — is a *conservative* overstatement of failure. It is tempting because it is "safe." But a false `FAILED` makes the register less informative: a reader who sees `FAILED` and looks for the cause finds it isn't there, because the criterion's comparison was never computed. The `NOT_ASSESSED` state is the one that tells the reader exactly what was and was not assessed.

**What to do in your own project.** For every criterion, state the comparison the threshold names. If the comparison's inputs are not available, the criterion is `NOT_ASSESSED` — not `PASS` on a nearby comparison, not `FAILED` on a nearby comparison. Record what was computed, and record that it is not the criterion's comparison. The `verdict_reason` field is the place for this.

**The lesson in one sentence.** A criterion whose comparison requires data the project does not have is a criterion the project cannot answer, and the honest state is `NOT_ASSESSED`, not a `PASS` or `FAILED` on a substitute.
