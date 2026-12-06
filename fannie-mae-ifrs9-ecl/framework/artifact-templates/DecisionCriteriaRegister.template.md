# Decision Criteria Register (A07)

> **Template.** Copy to `governance/decision-criteria-register.md`. Variant (b). The register is **frozen** before execution and is not modified by results. The freeze and anti-gaming provision is in `conventions/freeze-and-anti-gaming.md`.

| Metadata Field | Value |
|---|---|
| Document ID | FM-DCR-001 |
| Version | 1.0.0-pre-execution |
| Freeze timestamp | *(populated at freeze)* |
| Author / Owner | *(populated at execution)* |
| Artifact Type | Planning register — pre-registers criteria and thresholds before execution |

> **The disclosure field.** Every criterion records what it **produces** and, where that is not a measurement, the standard it does not meet.

| `Produces` value | Meaning | Required field |
|---|---|---|
| Measurement | The criterion measures the property it names | — |
| Construction | The criterion assigns the property by construction | `Standard not met` |
| Mixed | Partly measured, partly constructed | `Standard not met` for the constructed part |

---

## 1. Criterion catalogue

*(The frozen front door. The three-column threshold discipline: threshold is the target, investigate band is the range that triggers investigation (WARNING), fail condition is the range outside which the criterion fails (ERROR).)*

| ID | Criterion | Threshold | Critical? | Investigate band | Fail condition | Produces | Standard not met |
|---|---|---|---|---|---|---|---|
| AP-01 | *(criterion)* | *(threshold)* | *(Y/N)* | *(band)* | *(fail condition)* | *(Measurement/Construction/Mixed)* | *(if not Measurement)* |

**Status: Decided for the criterion set, thresholds, and disclosure fields.**

---

## 2. Freeze and anti-gaming provision

*(The rule: frozen before execution; any change requires a version bump and disclosure; the original is retained. See `conventions/freeze-and-anti-gaming.md`.)*

**Status: Decided.**

---

## 3. Worked example — reporting a failure as a failure

*(One criterion, its failure, and the correct disclosure. The example must show the original criterion retained, the version bumped, and the change disclosed alongside the original. Do not use a real run's failure as the "worked example" — that is a variant (a) item. Use a historical or hypothetical example.)*

**Status: Decided.**

---

## 4. Results against criteria (planning posture)

*(The planned measured-value locations, not the run verdicts. Every row: measured value source, status. No measured value appears here.)*

| ID | Measured value source | This-run status |
|---|---|---|
| AP-01 | *(artifact)* | *(Deferred to A11)* |

**Status: Deferred to [artifact] for all measured values.**

---

## 5. Guard design

*(The interpretation of the three-column discipline: what WARNING and ERROR mean for action. The critical rule: guards fire on thresholds, not on analyst judgment; a threshold change is a register change, not a code change.)*

**Status: Decided.**

---

## 6. Verdict record

*(No verdicts are recorded in this artifact. Verdicts are recorded in the results artifact. The worked example in §3 is a historical illustration, not this run's verdict.)*

**Status: Decided.**

---

## 7. Change control and versioning

*(Change types and their version bumps. The version history. Any change that affects a parameter or a guard's behavior is MAJOR.)*

**Status: Decided.**

---

## 8. Authority and approval

*(Who proposes, who approves, what rationale is required. The freeze is valid only if the freeze timestamp is populated before execution.)*

**Status: Decided.**

---

## 9. Completeness and coverage check

*(Per criterion: defined, disclosure field populated, measured, verdict recorded. The register checks its own completeness.)*

| ID | Defined? | Produces populated? | Standard not met populated? | Measured? | Verdict? |
|---|---|---|---|---|---|
| AP-01 | *(Y/N)* | *(Y/N)* | *(Y/N/n/a)* | *(Deferred)* | *(Deferred)* |

**Register-level open items:** *(the freeze timestamp; any unresolved threshold; any measured-value discrepancy — each with a pointer.)*

**Status: Decided for completeness; Open for the freeze timestamp (populated at freeze).**

---

## How to use this template

1. **Write §1 with the disclosure field from the start.** A criterion whose `Produces` is `Construction` needs the `Standard not met` field; deciding that after the criterion is written is harder than deciding it as you write.
2. **Write §2 before §3.** The worked example is an illustration of the rule; the rule has to be stated before the example illustrates it.
3. **Do not let §4 fill in during execution.** The moment a measured value appears in §4, the register has become a run report. The values go to A11.
4. **Write §9 last.** It is the register's self-check.
5. **Review against `checklists/reconciliation-review-checklist.md`** for the cross-artifact check; the register's own completeness check is §9.
