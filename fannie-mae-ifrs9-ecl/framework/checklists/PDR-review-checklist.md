# PDR review checklist

The reviewer's tool for a Problem Definition Record (A01). The template is `artifact-templates/PDR.template.md`; the status-line convention is `conventions/status-line-convention.md`. This checklist is applied *after* the author has finalized the record and *before* the reviewer signs off.

Each item has a test. If the test fails, the record is not ready for review; the author fixes it before the review proceeds.

---

## Section 1 — the business problem

- [ ] **The problem is stated as a problem, not a topic.** Test: can the reviewer name the decision the problem implies? If the problem is "ECL methodology," the decision is not yet named; if the problem is "the bank must recognize an allowance and demonstrate it is defensible to the regulator," the decision is named.
- [ ] **The problem is stated without results.** Test: does §1 contain any observed value? If yes, the record is contaminated; the value belongs to a results artifact.
- [ ] **The boundary is in §1, not deferred to §3.** Test: does §1 name what the analysis will *not* do, or does the reader have to wait until §3? A boundary that appears only in §3 is a boundary that §1 doesn't have.

## Section 2 — the decisions supported

- [ ] **Every decision has four fields: decision, decision-maker, frequency, contribution.** Test: for each row, can the reviewer answer "what does the analysis contribute to this decision?" If the contribution cell is empty or says "informs the decision," the row is incomplete.
- [ ] **No row is a topic.** Test: is each decision phrased as a choice the decision-maker actually makes, at a cadence they actually make it? "Whether to adjust underwriting standards, annual" is a decision; "underwriting analysis" is a topic.
- [ ] **The decision-maker is a role, not a department.** Test: is each decision-maker named by role (CFO, CRO, Chief Credit Officer, Model Risk Committee)? A department ("Risk") is not a decision-maker.
- [ ] **A removed decision is recorded with the reason.** Test: if the record previously had a decision that is no longer there, is the removal recorded? A decision that silently vanished is a decision whose removal a reviewer cannot check.
- [ ] **The analysis does not claim to decide what it contributes to.** Test: for each row, does §2 distinguish "the analysis supplies X" from "the analysis decides X"? A row that claims the analysis decides the decision is a row that overstates the analysis.

## Section 3 — the decisions not supported

- [ ] **Every item is a hard boundary, not a soft caveat.** Test: can a reviewer check whether the pipeline crosses the boundary? "Not a production implementation" is a caveat; "does not support a provisioning decision" is a boundary.
- [ ] **The boundaries include the obvious ones.** Test: does §3 mention individual pricing or underwriting, capital adequacy, and any decision affecting a specific borrower? If one of these is missing, the record has an unstated assumption.
- [ ] **The boundaries end with the ownership statement.** Test: does §3 state whose judgment the unsupported decisions belong to? A boundary without an owner is a boundary that no one is accountable for.

## Section 4 — the population and unit of analysis

- [ ] **The unit of analysis is stated, and the check that will confirm it is stated.** Test: if the source is a panel, does the record say so and state what would confirm whether the sample is loan-month or loan-level? If the source is not a panel, does the record say what the unit is?
- [ ] **The sample-quality check is a pre-registered expectation, not an observed value.** Test: does §4 say "the sample target rate is expected near X, to be confirmed at execution" or does it say "the sample target rate is X"? The first is a specification; the second is a result.
- [ ] **If the unit-of-analysis check cannot be resolved, the limitation is recorded.** Test: does §4 name the limitation (or its ID) that records the unresolved case? A unit-of-analysis ambiguity that is not in a limitation is an ambiguity that will be forgotten.

## Section 5 — the target

- [ ] **The target definition is stated, and its relationship to the standard's definition is stated.** Test: if the target is a proxy, does §5 say what it is a proxy for and how the proxy differs from the standard's definition? A target that is a proxy without the gap being named is a target whose results cannot be interpreted.
- [ ] **If the target construction is unverified, the evidence that would resolve it is stated.** Test: does §5 name the evidence (the field or check) that would close the question, and the limitation that records the unresolved case?
- [ ] **The target framing is not silently a different definition.** Test: does the framing match the standard's framing, or does the record say why it differs? A 16+ day target framed against a 30-day standard is a difference; the difference has to be named.

## Section 6 — the constraints

- [ ] **Every constraint states what it means, not just its name.** Test: for each row, can the reviewer answer "what does this constraint prevent?" If the answer is "the constraint" (e.g. "public dataset — the dataset is public"), the constraint is not yet stated.
- [ ] **Constraints are distinguished from limitations.** Test: does the record distinguish constraints (design boundaries; intentional) from limitations (open risks; recorded elsewhere)? A limitations table in §6 is a §6 that is not yet a constraints section.

## Section 7 — what happens if the model is wrong

- [ ] **The consequence is stated in financial or analytical terms.** Test: does §7 say "if the model is wrong, the consequence is X" where X is a financial or analytical outcome? "The model would be wrong" is not a consequence.
- [ ] **The guardrails are pre-registered, not described.** Test: for each guardrail, is there a threshold and a source? A guardrail without a threshold is a hope.
- [ ] **The escalation is stated.** Test: when a guard fires, what happens? Who sees it? What is recorded? A guardrail without an escalation path is a guardrail that fires into a void.
- [ ] **The mitigants are named, and each is stated as a mitigant, not a claim of correctness.** Test: does §7 distinguish "the model's wrongness is bounded by these mitigants" from "the model is not wrong"? A mitigant that is described as eliminating the risk is a mitigant that is overclaimed.

## Cross-cutting checks

- [ ] **Every section has a status line.** Test: count the sections and count the status lines. If the counts differ, a section is missing its state.
- [ ] **No status line is `Decided` when the section contains a `[ANALYST: ...]` placeholder that isn't a decision.** Test: for each `[ANALYST: ...]`, is it a decision the author hasn't made, or a fact the author hasn't looked up? The former can be `Open`; the latter is execution contamination.
- [ ] **No observed values.** Test: search the record for digits. Every digit should be a threshold, a count of a planned quantity, or a regulatory reference. A digit that is an observed value is contamination.
- [ ] **The record cites the other artifacts, and the citations resolve.** Test: for each cross-reference (`A03 §4.1`, `A05 §3.1`), does the target section exist and say what the citation claims?
- [ ] **The record's own status (metadata) is `pre-execution`, not `draft`.** Test: does the version say `1.0.0-pre-execution`? A `0.x-draft` version is a signal the record is not yet reviewable.

---

## How to use this checklist

1. **Read the record first, without the checklist.** Get the shape of the argument.
2. **Then apply the checklist, section by section.** Mark each item pass/fail. Do not soften a fail; if it's a fail, it's a fail.
3. **For each fail, quote the section.** The author needs to know what to fix; "§2 is incomplete" is not actionable; "§2's D3 has no contribution cell" is.
4. **The cross-cutting checks come last.** They are the ones that catch the contamination a section-by-section review misses.
5. **A record with one fail is not ready.** The checklist is not a scoring rubric; it's a gate. The record is either ready or it isn't.

The most common failure mode is not a missing section — it's a section that *reads as complete* and isn't. The test that catches this is "can the reviewer answer the question the section poses?" If the answer is no, the section is not done, regardless of how finished it looks.
