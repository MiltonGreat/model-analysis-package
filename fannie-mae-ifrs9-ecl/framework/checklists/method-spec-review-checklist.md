# Method specification review checklist

The reviewer's tool for a Method Specification (A08). The template is `artifact-templates/MethodSpec.template.md`; the reproducibility standard is `conventions/reproducibility-standard.md`. This checklist is applied *after* the author has finalized the specification.

The method specification is the *judgment* record. The methodology document (A05) is the *mechanism* record. This checklist checks the judgment, not the formula.

---

## Section 1 — scope and configuration

- [ ] **The configuration record is cited, not restated.** Test: does §1 point at the DCR for the parameter values rather than restating them? A restated parameter table will drift.
- [ ] **The split between A05 and A08 is stated.** Test: does §1 say that A05 is the mechanism and A08 is the judgment? A method spec that doesn't state the split will duplicate A05.

## Section 2–6 — technique entries

For each technique entry:

- [ ] **The technique is named, with a pointer to A05 for the mechanism.** Test: does the entry name the technique (e.g. "specified additive risk score") and point at the mechanism (A05 §3.1)? A technique named without a mechanism pointer is a technique the reviewer cannot check.
- [ ] **The rationale is stated in terms of the decision the analysis informs.** Test: does the rationale explain *why this technique* in terms of *the decision the technique contributes to*? "Because it is simpler" is a rationale, but a weak one; "because the decision requires transparency and a specified formula can be read line by line" is a rationale in terms of the decision.
- [ ] **At least one alternative is named, and the rejection is explained.** Test: does the entry name what was rejected and why? An entry with no alternatives is an entry that has not considered the choice; an entry with alternatives but no rejection reasons is an entry that lists them without evaluating them.
- [ ] **The limitations are stated with the CFR IDs.** Test: does the entry name the limitations and their IDs? "L6" is a limitation; "the cap masks tail convexity" without an ID is a limitation the reviewer cannot cross-reference.
- [ ] **The entry has a status line.** Test: does the entry say `Decided`, `Deferred`, or `Open`? An entry without a status line is an entry whose state the reviewer cannot assess.

## Section 3 — where the output means something other than it appears to mean

- [ ] **The mis-meaning is stated explicitly.** Test: does the entry say where the output is a number that means something other than what it appears to mean? The lifetime-PD cap is the model: the output is 20%, which is the cap, not the calculated lifetime PD. An entry that does not state the mis-meaning is an entry that leaves the reader to discover it.
- [ ] **The effect of the mis-meaning is quantified or bounded.** Test: does the entry say what the cap does to the output (e.g. "the ECL understates tail loss by X for the capped population")? A mis-meaning without an effect statement is a mis-meaning the reviewer cannot assess.

## Section 5 — the open item for a rule whose rationale is not yet known

- [ ] **The open item is `Open`, not `Deferred`.** Test: if the rationale is genuinely unknown, is the entry marked `Open` (with a milestone) rather than `Deferred` (with an artifact)? A rationale that is unknown is not deferred; it is open, and the difference is that `Open` requires a milestone.
- [ ] **The open item states what would close it.** Test: does the open item state the evidence that would resolve it (e.g. the commit log, or "confirm no such history exists")? An open item with no closure condition is an open item that will stay open.

## Section 7 — the summary

- [ ] **The summary table is consistent with the entries.** Test: does each row of §7 correspond to an entry in §§2–6, with the same technique, alternative, and limitations? A summary that contradicts the entries is a summary that was written first or edited last without reconciliation.

## Section 8 — deferral register

- [ ] **Every Deferred and Open status line has a row.** Test: count the status lines and the register rows. If the counts differ, an item is missing.
- [ ] **Every row has an owner and a trigger.** Test: for each row, is the owner a role and the trigger a milestone or evidence condition? A row with no owner is a row no one will close.

## Cross-cutting checks

- [ ] **No formulas.** Test: does the method spec contain a formula (other than a pointer to A05)? The formula belongs in A05; the method spec cites it.
- [ ] **No observed values.** Test: does the method spec contain any measured value? A measured value is contamination; the method spec is the judgment record, not the run report.
- [ ] **No restated mechanism.** Test: does any entry explain *how* the technique works, rather than *why it was chosen*? A method spec that explains the mechanism is a method spec that will drift from A05.
- [ ] **The alternatives are plausible, not straw men.** Test: for each rejected alternative, would a competent analyst actually consider it? An alternative that no one would consider ("use a random number") is a straw man, and a straw man makes the rejection look easier than it was.

---

## The most common failure mode

The most common failure is an entry that has a rationale but no **alternatives**. A rationale explains why the chosen technique is good; a set of alternatives explains why the chosen technique is better than the ones that were rejected. A method spec with rationales but no alternatives is a method spec that has not demonstrated the choice was a choice.

The second most common is an entry that names an alternative but rejects it for the wrong reason. "We rejected logistic regression because it is complex" is a rejection on complexity grounds; "we rejected logistic regression because the target's construction is unverified, so a fitted model would calibrate to a label of unknown meaning" is a rejection on the merits. The second is what a reviewer needs; the first is what a reviewer will question.
