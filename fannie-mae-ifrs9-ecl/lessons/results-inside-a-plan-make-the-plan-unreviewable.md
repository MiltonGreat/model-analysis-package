# Results inside a plan make the plan unreviewable

**The finding.** A planning artifact that contains observed values — measured counts, run IDs, hashes, historical examples — is an artifact a reviewer cannot check against the plan it claims to be. The check the artifact is supposed to support is "does the code match the plan?" If the plan already contains the code's output, the check has nothing to verify.

**Where this surfaced.** A01 (Problem Definition Record), A04 (Feature Decision Log), A05 (Methodology Document), in the Fannie Mae reconciliation. All three were written after the code was run, and all three contained execution values: A01's §4 contained the observed sample default rate and the post-filter population; A04's §1.1 contained `[VERIFY: confirm risk_fico is a column in train4.csv]` markers that are fact-lookups, not decisions; A05's §7.2–§7.4 contained "planned rationale (to be written)" blocks that referred to what the run had shown. The artifacts were planning documents in label and run reports in content. The variant (b) pass (`conventions/variant-b-conventions.md`) is the fix: strip the results, state the rules, record the rules as `Decided` / `Deferred` / `Open`.

**The generalization.** The distinction between a plan and a report is not the *format*; it is *what the artifact contains*. A plan contains rules and decisions; a report contains observed values. An artifact that contains both is a report wearing a plan's clothes. The variants (b) and (a) are the two legitimate forms; a single artifact that tries to be both is neither checkable as a plan nor auditable as a report.

**The test.** Search the artifact for digits. Every digit should be a threshold, a parameter, a count of a planned quantity, or a regulatory reference. A digit that is an observed value is contamination. If the artifact contains an observed value, the value belongs in the report (variant a), not the plan (variant b).

**Why the contamination happens.** It happens because it is *easier* to write the plan after the run than before it. The analyst has the results in hand, the results are useful, and the sections "complete" naturally with them. The discipline of variant (b) is the discipline of *not* writing the result, even when it is available — because writing the result makes the plan uncheckable.

**Why the two-variant pipeline matters.** A project that has only variant (a) has no specification to check. A project that has only variant (b) has no record of what it did. The two-variant pipeline — write (b) before the code, write (a) after — is what produces both. The reconciliation compares them; the differences are the findings. A project that skipped variant (b) cannot do the comparison.

**What to do in your own project.** Write the variant (b) artifacts *before* running the code, or after writing the code but before executing it. If you wrote them after executing, do the variant (b) pass: strip the observed values, restate the rules, and record the rules as `Decided` / `Deferred` / `Open`. The stripped artifact is the plan; the unstripped one is the report. Keep both, cross-reference them, and do not pretend the plan was written first if it wasn't.

**The lesson in one sentence.** A plan that contains the results cannot be checked against the code, because the code is what produced the results the plan contains.
