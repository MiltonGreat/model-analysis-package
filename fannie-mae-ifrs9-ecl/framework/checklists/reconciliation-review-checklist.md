# Reconciliation review checklist

The reviewer's tool for a Reconciliation Record (A09). The template is `artifact-templates/ReconciliationRecord.template.md`; the freeze and anti-gaming rule is `conventions/freeze-and-anti-gaming.md`. This checklist is applied *after* the author has finalized the record.

The reconciliation record is the artifact that makes the specification set checkable. If it is incomplete, the specifications cannot be checked; if it is over-claimed, the check is not a check.

---

## Section 1 — the divergence register

For each row:

- [ ] **The row names the artifact and the section.** Test: does the row cite `A05 §3.1` rather than "the methodology"? A row without a section pointer is a row the reviewer cannot find.
- [ ] **The "spec says" column is a paraphrase of the actual spec.** Test: does the paraphrase match the spec's wording? A spec-says column that summarizes rather than quotes is a column the reviewer has to verify against the spec anyway.
- [ ] **The "implementation does" column is a description of the actual code.** Test: does the description match the code at the cited baseline? An implementation-does column that describes what the code *should* do is a column that has not been checked.
- [ ] **The resolution code is one of CODE, SPEC, or RECORD.** Test: is the code one of the three? A resolution code that says "partial" or "in progress" is not a code; it's a status, and status belongs in the status column.
- [ ] **A CODE resolution says which code is changed.** Test: does a CODE row name the notebook and the phase, or the commit, that fixes it? A CODE resolution that doesn't name the fix is a resolution the reviewer cannot verify.
- [ ] **A SPEC resolution has a rationale that would convince a reviewer who sees the original.** Test: does a SPEC row explain *why the spec was wrong*, not just *that it was changed*? A SPEC row that says "the spec was updated" without explaining why is a row that hides the judgment.
- [ ] **A RECORD row has a disclosure.** Test: does a RECORD row state what is being accepted and where it is disclosed? A RECORD row that says "accepted" without saying where the disclosure is is a row that has accepted a divergence without disclosing it.

## Section 2 — the sequence

- [ ] **The sequence is stated.** Test: does §2 say the order of resolutions (spec fixes first, then code fixes, then additions, then re-run, then close or re-open)? A record with no sequence is a record whose resolutions have no order.
- [ ] **The sequence's reasoning is stated.** Test: does §2 explain *why* the sequence matters (e.g. spec fixes before code fixes so the spec and code don't conflict in opposite directions)? A sequence without a reason is a sequence a reviewer will question.

## Section 3 — what the record does not do

- [ ] **The boundary is stated.** Test: does §3 say what the record does *not* do — not decide fitness, not re-open the anti-gaming provision, not resolve limitations by assertion, not change A01/A04/A07?
- [ ] **The boundary is complete for the record's scope.** Test: for each of the record's resolutions, is there a statement of what the resolution does *not* imply? A resolution that implies more than it should is a resolution that over-claims.

## Section 4 — document control

- [ ] **The status names which rows are closed and which are open.** Test: does the status line list the closed rows and the open rows with the reasons? A status that says "in progress" without the list is a status the reviewer cannot check.
- [ ] **The baseline is recorded.** Test: does the metadata record the pre-reconciliation state (the run ID and the hash)? A reconciliation record without a baseline is a record that cannot be compared to its post-reconciliation state.

## Cross-cutting checks

- [ ] **Every row has a status.** Test: for each row in §1, is the status `Open` or `Closed`? A row without a status is a row whose resolution is not yet committed.
- [ ] **No row has a closed status without an associated evidence.** Test: does every Closed row name the artifact (the commit, the run ID, the version bump) that closed it? A closed row without evidence is a row that has been closed by assertion.
- [ ] **The record does not contradict the specifications.** Test: for each resolution, does the spec (A01–A08) agree with the resolution? If a row says "the spec is wrong" but the spec still says what it said, the spec was not actually changed.
- [ ] **The record does not reclassify a failure as a success.** Test: for each failure that the record mentions, is it described as a failure, not as a "benchmark mismatch" that lets the failure off the hook? A failure described as a mismatch without the mismatch being substantiated is a reclassification.
- [ ] **The record cites the other artifacts, and the citations resolve.** Test: for each `A05 §3.1` or `D-01`, does the target exist and say what the citation claims?

---

## The most common failure modes

The most common failure is a row whose "implementation does" column is a description of the *intended* implementation rather than the actual one. A reconciliation row whose implementation-does column is "the code uses the fixed-domain construction" is a row that has not read the code; a row whose column is "the code normalizes by sample max, as of the baseline commit" is a row that has.

The second most common is a **SPEC** resolution that changes the spec to match the code without saying why. "The spec was updated to match the implementation" is a reclassification; "the spec was wrong because [reason]; the code was right; the spec is corrected and the original is retained in the version history" is a SPEC resolution. The difference is whether the reviewer can check the judgment.

The third most common is a **RECORD** row that discloses in principle but not in practice. "Accepted and disclosed" is not a disclosure; "accepted; the disclosure is in the DCR §4, and the reconciliation record §1 row D-15" is. The disclosure has to be findable, or it isn't a disclosure.

The fourth — and the one that matters most — is a record whose open rows are too few. A reconciliation record with zero open rows is a record that has either fixed everything (unlikely) or closed things that shouldn't have been closed. The open rows are the record's honesty; a record with no open rows is a record with no honesty.
