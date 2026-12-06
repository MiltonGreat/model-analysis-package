# Reconciliation Record (A09)

> **Template.** Copy to `governance/reconciliation-record.md`. Variant (b), **written before any code change** — the baseline is the pre-reconciliation state. The record distinguishes "we fixed the code" from "we decided the spec was wrong." That distinction is the point.

| Metadata Field | Value |
|---|---|
| Document ID | FM-REC-001 |
| Version | 1.0.0-pre-reconciliation |
| Author / Owner | *(populated at execution)* |
| Artifact Type | Reconciliation record — spec-vs-implementation divergences and their resolutions |
| Baseline | *(the run ID and hash of the pre-reconciliation state)* |
| Cross-Referenced Artifacts | *(the other artifacts)* |

> **Governance & Scope Notice.** A divergence is recorded as a divergence, not reclassified as a design choice. Where the spec is authoritative, the code is wrong and will be fixed; where the spec was wrong, the spec change is recorded here with its rationale. A row may not be closed by editing the spec to match the code unless the spec was demonstrably wrong on its own terms.

---

## 1. Divergence register

*(Each row records the spec's requirement, the implementation's behavior, and the resolution. Resolution codes: **CODE** (fix the code to match the spec), **SPEC** (fix the spec, with rationale), **RECORD** (divergence accepted and disclosed; no fix).)*

| ID | Artifact | Spec says | Implementation does | Resolution | Status |
|---|---|---|---|---|---|
| D-01 | *(artifact)* | *(spec)* | *(impl)* | *(CODE / SPEC / RECORD)* | *(Open / Closed)* |

**Status: Open for the rows in progress; Decided for the resolution type of each row.**

---

## 2. Reconciliation sequence

*(The order of resolutions. Spec fixes first (if any), then code fixes, then additions (new checks), then re-run, then close or re-open. State the order and the reasoning: spec fixes before code fixes so the spec and the code don't conflict in opposite directions.)*

**Status: Decided for the sequence.**

---

## 3. What this record does not do

*(A short list. It does not decide whether the project is fit for purpose (that is A03 §9.3 and A07 §6). It does not re-open the anti-gaming provision. It does not resolve a limitation by assertion. It does not change A01, A04, or A07 — those artifacts were right; the divergences are recorded against them, not edited into them.)*

**Status: Decided.**

---

## 4. Document control

*(Version, status, owner, related documents, next review. The status names which rows are closed and which remain open, with the reasons.)*

---

## How to use this template

1. **Write §1 before any code change.** The baseline is the pre-reconciliation state; a divergence register written after the fixes cannot distinguish "we fixed it" from "we decided it was fine."
2. **Use the resolution codes consistently.** A `SPEC` resolution is a claim that the spec was wrong; it needs a rationale that would convince a reviewer who sees the original. A `RECORD` resolution is a claim that the divergence is acceptable and disclosed; it needs the disclosure.
3. **Write §2 before the fixes.** The sequence is the plan; the plan is what makes the fixes checkable.
4. **Write §3 last.** It is the boundary statement; it should read as the conclusion of the reconciliation, not as a caveat.
5. **Review against `checklists/reconciliation-review-checklist.md`.**
