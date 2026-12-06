# Data specification review checklist

The reviewer's tool for a Data Specification (A03). The template is `artifact-templates/DataSpec.template.md`. This checklist is applied *after* the author has finalized the specification.

---

## Section 1 — provenance

- [ ] **Every field states either a fact or a confirmation method.** Test: for each row, can the reviewer answer "is this verified, or is it to-be-confirmed?" A field that states a value with no confirmation method is a field the reviewer cannot check.
- [ ] **The target provenance is stated if the target is derived.** Test: if the target comes from a Kaggle derivative or a construction, does §1.1 name it, state what is not documented, and name the limitation? A derived target with no provenance is a target whose meaning is unverified.
- [ ] **The unit of analysis is stated, with the check that will confirm it.** Test: does §1.2 name the panel structure (if any) and the check (e.g. ID repetition)? A unit-of-analysis section that does not name a check is a section that is not yet a specification.

## Section 2 — source to analysis

- [ ] **The sampling method, seed, and fraction are stated.** Test: can the reviewer reproduce the sample from §2.2? If the seed is missing, the answer is no.
- [ ] **The load path and fallback rule are stated.** Test: does §2.3 name the paths the loader resolves, and does it state what happens on a missing file? If the fallback is permitted, the conditions are stated; if it is forbidden, the error behavior is stated.
- [ ] **The reproducibility check is stated.** Test: does §2.2 state the check (same seed + same file → same sample; the content hash is the check)? A reproducibility claim without a check is a claim the reviewer cannot verify.

## Section 3 — lineage

- [ ] **The pipeline lineage is a text diagram, not a screenshot.** Test: can the reviewer read, diff, and version-control the lineage? A screenshot cannot be diffed; a text diagram can.
- [ ] **The source-system lineage is stated, or its absence is a limitation.** Test: if the upstream transformation is not documented, does §3 say so and name the limitation? A lineage section that is silent about the upstream is a section that assumes the upstream.
- [ ] **The lineage-verification table lists the checks, not the results.** Test: for each check, is the "how it is verified" cell a method, not an observed hash? A hash in the specification is a result; a method for recording the hash is a specification.

## Section 4 — missingness handling

- [ ] **The handling rules are stated as rules, not as observed counts.** Test: does §4 say "investigation threshold 20%; drop threshold 50%" or does it say "37 columns have missing values"? The first is a specification; the second is a result.
- [ ] **The two-tier rule is stated if the project distinguishes investigation from drop.** Test: if the project has both a 20% flag and a 50% drop, does §4 distinguish them? A single-threshold section that describes a two-tier rule in the code is a section that does not match the implementation.
- [ ] **The indicator-before-imputation rule is stated.** Test: does §4 state that missing indicators are created before imputation? This is the OSFI E-23 traceability control; a section that omits it is a section that does not implement the control.
- [ ] **The sentinel-handling rule is stated.** Test: if the data has sentinel values (999, -1, etc.), does §4 state how they are handled? A sentinel that is not handled is a missing value that is being read as a number.

## Section 5 — sampling (if restated)

- [ ] **The restatement does not contradict §2.2.** Test: if §5 repeats §2.2, do the numbers match? A restatement that drifts is a restatement that should have been a pointer.

## Section 6 — features and split

- [ ] **The inventory schema is stated.** Test: does §6.1 name the columns the inventory records (type, missing %, IV, inclusion decision, exclusion reason) and the inclusion rule?
- [ ] **The inventory's limitations are stated.** Test: does §6.1 name what the inventory does *not* record (interactions, encoding choices, full narrative rationale)? An inventory that is described as complete when it isn't is an inventory a reviewer will over-trust.
- [ ] **The split rule is stated.** Test: does §6.2 name the split (deterministic full-sample, or named split with seed)? A split that is described as "a train/test split" without the parameters is not yet a split.

## Section 7 — leakage

- [ ] **The leakage list is cited, not restated.** Test: does §7.1 point at the authoritative list (A04 §1.3) rather than duplicating it? A duplicated list will drift.
- [ ] **The pre-registration rationale is stated.** Test: does §7.2 explain *why* the list is pre-registered? A pre-registered list without a rationale is a list a future reviewer will question.
- [ ] **The diagnostic scan is stated, and the results are deferred.** Test: does §7.3 name the scan (univariate correlation, missingness correlation) and say where the results are recorded? A scan that is described as run without saying where the results are is a scan the reviewer cannot find.

## Section 8 — quality score

- [ ] **The formula is stated, and the score is described as descriptive, not decisive.** Test: does §8 state the score formula and say the score is not a pass/fail threshold? A score that is described as decisive without a decision rule is a score whose use is unstated.
- [ ] **The measured score is deferred.** Test: does §8 contain a measured value, or does it say "the measured score is in DCR §4"? A measured score in the specification is contamination.

## Section 9 — limitations and fitness for purpose

- [ ] **The limitations table is complete.** Test: does every limitation from the CFR (L1–Ln) appear? A limitations section that names "key limitations" without listing them all is a section that hides the ones it didn't name.
- [ ] **The fitness-for-purpose statement is two-sided.** Test: does §9.3 say both "fit for X" and "not fit for Y"? A one-sided statement ("fit for demonstration") is a statement that doesn't name the boundary.
- [ ] **The production-readiness gap is stated.** Test: does §9.4 name what the data would need to support production? A gap that is described as "more data" is not a gap; a gap that names the missing pieces is.

## Section 10 — governance

- [ ] **Classification and re-identification risk are stated.** Test: does §10.1 say the classification and the re-identification risk, with the basis? For a public dataset, the basis is why it is low-risk.
- [ ] **Access controls and retention are addressed, even if "not applicable."** Test: does §10.2 and §10.3 say "not applicable" with the reason? A section that is silent on access controls is a section that assumes public access without saying so.

## Cross-cutting checks

- [ ] **No observed values.** Test: search for digits. Every digit should be a threshold, a parameter, or a regulatory reference. An observed count is contamination.
- [ ] **Every section has a status line.** Test: count sections vs. status lines.
- [ ] **The lineage diagram is text.** Test: is §3.1 a Mermaid block or a text diagram? A screenshot is not a lineage diagram; it's an image of one.
- [ ] **The cross-references resolve.** Test: for each `A04 §1.3` or `DCR §3.1`, does the target exist and say what the citation claims?
- [ ] **The `[cite: 1]` markers (if present) resolve.** Test: are the citation markers defined somewhere, or do they render as broken artifacts? A citation marker with no reference is a reference the reader cannot follow.

---

## The most common failure mode

The most common failure is not a missing section — it is a section that contains a *result* disguised as a *specification*. "The missingness threshold is 20%, which resulted in 0 columns flagged" is a specification with a result appended. The result is contamination; it will go stale the moment the data changes. The specification's job is the rule, not the count.

The second most common is a section that *says* it will record something but doesn't say where. "The measured values are recorded" is not a specification; "the measured values are recorded in DCR §4" is. The destination is part of the specification; a value with no destination is a value that will be lost.
