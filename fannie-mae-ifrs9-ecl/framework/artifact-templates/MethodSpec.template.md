# Method Specification (A08)

> **Template.** Copy to `governance/method-specification.md`. Variant (b). The method specification records the *judgment* behind each technique; the methodology document (A05) records the *mechanism*. Each technique entry uses the same four-field structure.

| Metadata Field | Value |
|---|---|
| Document ID | FM-MS-001 |
| Version | 1.0.0-pre-execution |
| Author / Owner | *(populated at execution)* |
| Artifact Type | Planning specification — records technique choices and rationale |
| Cross-Referenced Artifacts | *(the other artifacts, especially A05 and A07)* |

> **Governance & Scope Notice.** A choice not recorded cannot be reviewed; a choice recorded without its rejected alternatives cannot be distinguished from the only option. Every technique entry below states: the technique, the rationale, the alternatives considered and why rejected, and the limitations.

---

## 1. Scope and the configuration record

*(The parameters are frozen in the configuration record; that record is the parameter register, not the method specification. This document supplies the judgment; A05 supplies the mechanism.)*

| Parameter | Value | Where decided |
|---|---|---|
| *(parameter)* | *(value)* | *(A05 / DCR)* |

**Status: Decided.**

---

## 2. [Technique family] — e.g. PD

**Technique.** *(Named, with a pointer to A05 for the mechanism.)*

**Rationale.** *(Why this technique, in terms of the decision the analysis informs.)*

**Alternatives considered.**
- *(Alternative 1)* — *(why rejected.)*
- *(Alternative 2)* — *(why rejected.)*

**Limitations.** *(What the technique cannot do, and the CFR limitation ID.)*

**Status: Decided for technique and rationale; alternatives recorded above.**

---

## 3. [Technique family] — e.g. Lifetime PD

*(Same four fields. If the method's output is a number that means something other than what it appears to mean, state that explicitly — this is where the specification earns its keep.)*

**Status: Decided.**

---

## 4. [Technique family] — e.g. LGD and EAD

*(Same four fields. If a technique is shared across two components, say so and say why the shared input makes the outputs correlated.)*

**Status: Decided.**

---

## 5. [Technique family] — e.g. Staging

*(Same four fields. If the technique includes a rule whose rationale is not yet known — e.g. a multi-assertion rule — record it as `Open` rather than guessing.)*

**Status: Decided for the technique; Open — decision needed by [milestone] for the rationale of [specific rule].**

---

## 6. [Technique family] — e.g. ECL computation, scenarios, discounting

*(Same four fields, one per sub-technique.)*

**Status: Decided.**

---

## 7. Summary of techniques, alternatives, and limitations

*(A single table: technique, chosen, principal alternative rejected, limitation IDs. This is the one-page view of the method specification.)*

| # | Technique | Chosen | Principal alternative rejected | Limitation IDs |
|---|---|---|---|---|
| 1 | *(technique)* | *(chosen)* | *(rejected)* | *(IDs)* |

---

## 8. Deferral and open-item register

*(Every Deferred and Open status line has a row here.)*

| # | Item | Deferred to | Owner | Trigger |
|---|---|---|---|---|
| 1 | *(item)* | *(artifact)* | *(role)* | *(milestone)* |

---

## How to use this template

1. **Write the four fields in order: Technique, Rationale, Alternatives, Limitations.** The rationale is the hardest; the alternatives are the most often omitted; the limitations are the easiest.
2. **Write one entry per technique family, not per parameter.** A parameter's value is a DCR matter; the technique is a method-spec matter.
3. **Do not restate the formula.** The method spec cites A05 for the mechanism. If you find yourself writing a formula, it belongs in A05.
4. **Write §7 last.** It's the summary; it depends on the entries.
5. **Review against `checklists/method-spec-review-checklist.md`.**
