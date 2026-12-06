# Problem Definition Record (A01)

> **Template.** Copy this file to `governance/problem-definition-record.md` and fill the fields. Delete this note and the italic instructions before finalizing. Every section ends with a status line per `conventions/status-line-convention.md`. The finished artifact is a **variant (b)** per `conventions/variant-b-conventions.md` — it contains decisions and boundaries, not results.

| Metadata Field | Value |
|---|---|
| Document ID | FM-PDR-001 |
| Version | 1.0.0-pre-execution |
| Run ID / Timestamp | *(populated at execution)* |
| Author / Owner | *(populated at execution)* |
| Project Scope | *(one line: what the project is)* |
| Regulatory Alignment | *(named references, with the "illustrative, not a certification" caveat)* |
| Cross-Referenced Artifacts | *(the other artifacts this one depends on)* |

> **Governance & Scope Notice.** *(Two or three sentences stating what the record is and is not: it defines a decision and a boundary, not a result; it is a planning artifact; it is not a compliance claim.)*

---

## 1. What business problem does the model address?

*One paragraph. The problem, the decision context, and the boundary. No results. No claimed benefits.*

**Status: Decided.**

---

## 2. What decisions does the model support?

*A table with one row per decision. The contribution column is the one most often omitted and most often needed — a decision the analysis names but does not contribute to is a topic dressed as a decision.*

| # | Decision | Decision-maker | Frequency | What the analysis contributes |
|---|---|---|---|---|
| D1 | *(the decision, not the topic)* | *(role, not "the business")* | *(cadence)* | *(one sentence: what the analysis supplies to the decision, and what it does not decide)* |

*If a decision was considered and removed, note it here with the reason. A removed decision with a traceable note is better than a decision that silently vanished.*

**Status: Decided.**

---

## 3. What decisions does the model **not** support?

*A list. Every item is a hard boundary. The items should be specific enough that a reader can check whether the pipeline crosses them.*

- *(e.g. individual loan pricing or underwriting)*
- *(e.g. regulatory capital under a named framework)*
- *(e.g. any decision affecting a specific borrower)*

*End with: "Those judgments belong to [the role] in [the approval artifact], not to this analysis."*

**Status: Decided.**

---

## 4. What is the population and unit of analysis?

*Tables for population parameters and for the unit of analysis. The unit-of-analysis section is the one that catches the loan-month-vs-loan error; it must state the check that will be performed and the limitation if it cannot be resolved.*

**Planned population parameters:**

| Field | Value |
|---|---|
| Source population | *(named source)* |
| Full population size | *(count)* |
| Sample size | *(count)* |
| Sample method | *(method + seed)* |
| Sample-quality check | *(the pre-registered expectation, not the observed value)* |

**Unit of analysis — verification status.** *(State what the pipeline will treat as one observation, and what check will confirm it. If the source is a panel, say so. Name the limitation if the check cannot resolve it.)*

**Status: Decided for the planned parameters; Deferred to [artifact] for the verification outcome.**

---

## 5. What is the target?

*Target variable, threshold framing, and the relationship to the regulatory definition. The target-construction section is the one that catches the TARGET-is-a-delinquency-flag error; it must state what evidence would resolve it.*

| Field | Value |
|---|---|
| Target | *(variable name)* |
| Threshold / framing | *(the definition, and how it relates to the standard's definition)* |
| Exclusions | *(what is excluded from the target, and why)* |

**Target definition — verification status.** *(State what is not known about the target's construction, and what evidence would close the question. Name the limitation.)*

**Status: Decided for the framing; Open — decision needed by [milestone] for the construction verification.**

---

## 6. What are the constraints?

*A table. Every constraint states what it means, not just its name.*

| Constraint | What it means |
|---|---|
| *(public dataset)* | *(no proprietary data)* |
| *(jurisdiction)* | *(not validated for other jurisdictions)* |

*End with a note distinguishing constraints (design boundaries) from limitations (open risks). Constraints are deliberate; limitations are recorded elsewhere.*

**Status: Decided.**

---

## 7. What happens if the model is wrong?

*The consequence analysis, the pre-registered guardrails, and the compensating mitigants. The "what happens" section is where a reader learns whether the project has thought about failure, or only about success.*

**Consequence.** *(One paragraph: if the model is wrong, what is the financial or analytical consequence?)*

**Pre-registered guardrails.** *(The criteria that will fire if the model is wrong, with their thresholds and their source.)*

| Criterion | Threshold | Source |
|---|---|---|
| *(AP-xx)* | *(band)* | *(DCR section)* |

**Designed escalation.** *(When a guard fires, what happens? Who sees it? What is the record?)*

**Compensating mitigants.** *(Three mitigants, named. If there are fewer than three, say so; if there are more, the three most important.)*

**Status: Decided.**

---

## How to use this template

1. **Fill the metadata first.** A record with a placeholder author is a record whose owner is not yet accountable.
2. **Write §1 and §2 together.** The problem and the decisions should be coherent; if they aren't, one of them is wrong.
3. **Write §3 before §1 is finalized.** The boundary is part of the definition; a problem without a boundary is a topic.
4. **Write §§4–5 last among the planning sections.** They depend on the data, which is usually not yet in hand.
5. **Write §7 after §2.** The consequence analysis is the mirror of the contribution analysis: §2 says what the analysis gives the decision; §7 says what goes wrong if it gives the wrong thing.
6. **Review against `checklists/PDR-review-checklist.md`** before finalizing.
