# L12 closed and L11 open are different kinds of closure

**The finding.** Two limitations from the same reconciliation can have opposite outcomes and both be correct. L12 (target construction unverified) *closed* on the evidence the check produced — `TARGET` groups perfectly with `DPD_INT`, so `TARGET` is a loan-month delinquency flag. L11 (unit of analysis unverified) *confirmed open* — the sample is loan-month rows, not distinct loans, and loan-level deduplication is out of the demonstration's scope. The two are different kinds of closure, and the reconciliation record's job is to distinguish them.

**Where this surfaced.** A01 §4 and §5, A03 §1.1 and §1.2, A09 D-05 and D-04, in the Fannie Mae reconciliation. The reconciled NB01 records:

> `L11 check: rows=100000, unique IDs=65057, repeats=34943` → `L11 CONFIRMED: sample is loan-month rows, not distinct loans`

> `L12 check: TARGET by DPD_INT: DPD_INT=0 → 0.008021, DPD_INT=1 → 1.000000` → L12 closed; `TARGET` is a loan-month delinquency flag.

**The generalization.** "Closed" is not one thing. A limitation closes in several distinct ways, each of which is a different governance response:

1. **Fixed.** The divergence was a defect; the code was corrected. (D-01, D-02: the PD construction.)
2. **Recorded.** The divergence is accepted; the record documents it and the threshold stands. (D-07, D-13: the guard failures.)
3. **Disclosed.** The criterion cannot be assessed; the record says so. (D-15: AP-05 `NOT_ASSESSED`.)
4. **Closed on evidence.** The check produced the evidence that resolves the question. (D-05, L12: the target construction.)
5. **Confirmed open.** The check confirmed the problem is real and it cannot be fixed within scope. (D-04, L11: the unit of analysis.)

The five are not a ranking; they are a taxonomy. A reconciliation record that treats them as one category has lost the information that makes it useful.

**The test.** For each closed limitation, ask: *which of the five is this?* If the answer is "fixed," name the fix. If "recorded," name where the disclosure is. If "disclosed," name the criterion's comparison and why it is unavailable. If "closed on evidence," name the evidence. If "confirmed open," name the scope limit that prevents fixing it. A closed limitation whose closure mode is not named is a limitation whose closure cannot be checked.

**Why this matters for the case study.** The Fannie Mae reconciliation's most valuable result is not that it caught things — it is that it caught two limitations with opposite outcomes and distinguished them. A reader who takes away "the framework closes limitations" has taken away the wrong lesson. The lesson is that the framework *distinguishes* the ways a limitation can be closed, and records the distinction.

**Why L12's closure is stronger than a fix.** L12 closed on evidence: `TARGET` groups perfectly with `DPD_INT`, which is the signature of a loan-month delinquency flag. The closure did not require changing the code; it required *changing what the number means*. The 0.94% default rate is still 0.94%; the interpretation is corrected. A fix would have changed the number; the evidence closed the limitation by changing the reading. This is a stronger result than a fix, because a fix requires a defect and a correction, while a closed-on-evidence limitation requires only the evidence.

**Why L11's confirmation is not a failure.** L11 confirmed open is the correct outcome, not a failure of the reconciliation. The reconciliation's job is to check, not to fix. The check found the problem is real; the fix requires loan-level deduplication, which is a data-engineering task outside the demonstration's scope. A reconciliation that closed L11 by asserting "the sample is loan-level" would be wrong. A reconciliation that closed L11 by deduplicating would be doing work it isn't scoped to do. The confirmation is the correct outcome.

**What to do in your own project.** For every limitation, decide its closure mode before writing it up. "This will be fixed" is a closure mode, but so is "this is recorded and disclosed" and "this is confirmed and out of scope." The five modes are: fixed, recorded, disclosed, closed on evidence, confirmed open. A limitation whose closure mode is not one of the five is a limitation whose closure is undefined.

**The lesson in one sentence.** "Closed" is not one thing; a reconciliation record that distinguishes the ways a limitation can close is more informative than one that treats them all as the same.
