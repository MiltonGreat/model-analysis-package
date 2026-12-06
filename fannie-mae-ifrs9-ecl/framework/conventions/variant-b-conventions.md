# Variant (b) conventions

Every governance artifact exists in two variants:

- **Variant (b) — the pre-code artifact.** The artifact as it existed *before* the code was run. It states the rules, the criteria, the mechanism, and the decision, but it does not contain observed values, run IDs, hash values, or results. It is the *specification* a second analyst would implement from.
- **Variant (a) — the annotated/reconstructed artifact.** The same artifact *after* the code was run, with the observed values, the results, and the notes about what changed. It is the *record* of what actually happened.

Both variants are legitimate. Variant (b) is what makes the specification checkable; variant (a) is what makes the results auditable. A project that has only variant (a) has no specification to check; a project that has only variant (b) has no evidence of what it did. The two are not rivals; they are the two halves of the same artifact.

## The rule: variant (b) contains no results

**If a sentence in a variant (b) artifact could only have been written after running the code, it does not belong in variant (b).**

This is the rule that separates the two. It is also the rule that most artifacts violate, because a document written after the run will *naturally* contain observed values — the analyst wrote them down, they are useful, and they "complete" the section. But a document that contains observed values cannot be checked against the code, because the code is what *produced* those values. The check is not "does the code match the document"; it is "does the document predict what the code produces." A document that already contains the output cannot be tested against the output.

## What belongs in variant (b)

- **Decisions.** "We will use a fixed-domain PD construction" — decided before the run.
- **Rationale.** "Because a sample-dependent normalizer makes PD a function of the population."
- **Alternatives considered.** "We rejected `x / max(x)` for this reason."
- **Rules and thresholds.** "The missingness threshold is 20% for investigation, 50% for drop."
- **Placeholders.** "The measured value will be recorded in DCR §4." — a placeholder is a decision to defer, which is a decision.
- **Pre-registered expectations.** "The population default rate is expected near 1%; the sample will be checked against it."
- **Deferred decisions.** "The rationale for the three CCF assertions is Open — needed by [milestone]."

## What belongs in variant (a), not variant (b)

- **Observed values.** "The measured PD is 3.54%."
- **Run IDs.** "Run 20261202_153118 produced the clean frame."
- **Hashes.** "The clean frame's SHA-256-16 is c0b5546e5bbd8a73."
- **Historical examples with specific numbers.** "The earlier run measured 44.29%."
- **Comparison to a prior run.** "The reconciled NB01 produced a different LGD."
- **Findings.** "AP-02 fired at 13.16%."

Variant (a) contains the results; variant (b) contains the rules.

## What "pre-code" means

The "pre-code" state does not require the code to have *existed* — it requires the code to have *not been run*. A specification written after the code was written but before it was executed is a valid variant (b) if it does not contain execution results. A specification written after the code was executed is a variant (a), and it should be labeled as such.

The test is: **does the artifact contain a value that could only have been produced by running the code?** If yes, it is variant (a). If no, it is variant (b), regardless of when it was written.

## Why the distinction matters

A specification that a reviewer can check against the code is more valuable than one that describes the code. The check requires the specification to be independent of the code's output — if the specification already contains the output, the reviewer has nothing to check.

The variant (b) / variant (a) pairing is what makes this possible. The variant (b) artifact is the specification; the variant (a) artifact is the record. The reviewer compares them: "does variant (a) contain the values variant (b) predicted?" If yes, the code matches the specification. If no, the divergence is a finding.

## Where each variant lives

- **Variant (b)** — in the repository's `governance/` folder, as the current artifact. It is what a reader of the repository sees.
- **Variant (a)** — in the case-study folder (if the project is being used as a case study), as the annotated version. It is what a reader of the case study sees, alongside the variant (b) for comparison.

A project that is not being used as a case study may have only variant (b) in its repository and no variant (a) at all. That is fine. The variant (b) is the artifact; the variant (a) is the teaching version.

## The divergence note

A variant (b) artifact may contain a **divergence note**: a statement that the current code differs from the specification, with the divergence tracked in A09. This is *not* a violation of the variant (b) rule — the divergence is a fact about the specification-versus-implementation relationship, not an observed value. A divergence note says "the code does X, the specification says Y, the reconciliation record has the resolution"; it does not say "the code produced Z."

Example:

> **Divergence from prior implementation.** The current NB01 implementation normalizes by the sample maximum. This specification replaces that with a fixed-domain construction. The divergence is tracked as D-01/D-02 in A09.

This is a valid variant (b) statement. The specification says what it says (fixed-domain); the divergence note records that the code disagrees; A09 records the resolution. The specification has not been contaminated by the code's output — it has been *honest* about the code's disagreement with it.

## The two-variant pipeline

For a project that is being used as a case study, the pipeline is:

1. **Write the variant (b) artifacts first** — before the code is run, or after the code is written but before it is executed.
2. **Run the code.**
3. **Write the variant (a) artifacts** — the same artifacts with the observed values and the reconciliation notes.
4. **Compare the two** — the differences are the findings, and they go into the reconciliation record (A09).
5. **Update the variant (b)** — if the reconciliation reveals a specification error, the specification is fixed (and the fix is recorded as a SPEC resolution in A09); if the code is wrong, the code is fixed (a CODE resolution).

The two-variant pipeline is the full cycle. A project that has only variant (b) has done steps 1 and 5; a project that has only variant (a) has done steps 2, 3, and (hopefully) 4.
