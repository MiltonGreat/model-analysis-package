# Methodology Document (A05)

> **Template.** Copy to `governance/methodology-document.md`. Variant (b). The document is written to `conventions/reproducibility-standard.md`. Every section ends with a status line.

| Metadata Field | Value |
|---|---|
| Document ID | FM-MD-001 |
| Version | 1.0.0-pre-execution |
| Author / Owner | *(populated at execution)* |
| Artifact Type | Planning specification — records the methodology to be built |
| Cross-Referenced Artifacts | *(the other artifacts)* |

> **Reproducibility statement.** This specification is written to the standard: *a second analyst, given the inputs named here, produces the same output.* Where a quantity depends on the sample, that dependence is stated explicitly and justified, or removed.

---

## 1. Purpose and scope

*(What the methodology document is, and what it is not. What it covers: the mechanism. What it does not cover: the judgment (A08's), the criteria (A07's), the results (A11's).)*

**Status: Decided.**

---

## 2. Methodology overview

*(The ECL formula and its components, at a level of detail that is complete enough to orient a reader and not so detailed that it duplicates §3–§5. A statement of whether parameters are specified or fitted.)*

**Status: Decided.**

---

## 3. PD construction

### 3.1 — The PD algorithm

*(The algorithm in reproducible form: ordered steps, named inputs, stated operators, stated clipping, stated normalizer. If a normalizer is used, state what it ranges over. The reproducibility standard is the test.)*

### 3.2 — Lifetime PD

*(The composition rule, the exponent, the clip. The relationship to §3.1: is the lifetime PD applied on top of the period PD, or instead of it? State it.)*

### 3.3 — Stage allocation

*(Stage 1, 2, 3 rules. The Stage 2 proxy's meaning: it is a construction, not a measurement. The Stage 3 rule's conditionality, if the target's construction is unverified.)*

**Status: Decided for the mechanism; Deferred to [artifact] for the measured values.**

---

## 4. LGD and EAD construction

### 4.1 — LGD

*(The construction rule, the adjustments, the clip. The order of operations: sum-then-clip, or clip-each-then-sum. State it.)*

### 4.2 — EAD

*(The EAD formula, the input units, the clip. The `ccf` rule for the relevant mortgage type.)*

### 4.3 — The `ccf = 0` assertions

*(If the pipeline asserts a rule at multiple boundaries, name the boundaries and the mechanism. The rationale for multiple assertions is a method-specification item, not a methodology item — point at A08.)*

**Status: Decided for the construction; Deferred to [artifact] for the measured values.**

---

## 5. ECL computation

### 5.1 — Order of operations

*(The full order: start from PD; apply lifetime transformation; apply stage multiplier; clip; apply scenario multipliers; weight; sum. If two mechanisms could apply, state which and in what order — this is where the specification most often contains a contradiction.)*

### 5.2 — Scenario design

*(The scenarios, weights, PD multipliers, LGD multipliers. The hard requirement: weights sum to 1.0. The note on the severity check: what it compares and what it cannot compare.)*

### 5.3 — Discount factor

*(The discount factor and its basis. Whether it is single-period or multi-period. If single-period, state it as a methodological choice.)*

**Status: Decided for the computation; Deferred to [artifact] for the measured values.**

---

## 6. Fairness testing

*(What is tested, what is not, and why. The distinction between "the test cannot tell you" and "the test was performed and failed.")*

**Status: Decided.**

---

## 7. Bounds and their rationale

*(A table per bound family: PD, LGD, EAD, scenario. For each bound, the value and the rationale. A bound without a rationale is a bound a reviewer will question; state the rationale, or state that the bound is conventional.)*

**Status: Decided for the values; Open — decision needed by [milestone] for the rationale of any bound without one.**

---

## 8. Limitations and their mechanism

*(For every limitation in the CFR, the mechanism in the methodology that produces it. This section is the methodology's contribution to the CFR: the CFR records what the limitation is; this document records how the methodology produces it.)*

| Limitation | Mechanism |
|---|---|
| *(L1)* | *(mechanism)* |

**Status: Decided.**

---

## 9. Deferral and open-item register

*(Every Deferred and Open status line in §§1–8 has a row here.)*

| # | Item | Deferred to | Owner | Trigger |
|---|---|---|---|---|
| 1 | *(item)* | *(artifact)* | *(role)* | *(milestone)* |

---

## How to use this template

1. **Write §5.1 before §3 and §4.** The order of operations is the spine; the components are easier to specify once the order is stated.
2. **Write §7 after §3–§5.** The bounds are values in the components; the rationale is the argument for each one. Do not leave a bound without a rationale — a bound whose rationale is "we chose it" is a bound a reviewer will question.
3. **Write §8 last.** It depends on the CFR's limitation list, which depends on §§3–§7.
4. **Apply the reproducibility standard to each section.** For every computed quantity, ask: "could a second analyst produce the same output from this?" If not, the section is not done.
5. **Review against `checklists/method-spec-review-checklist.md`** before finalizing.
