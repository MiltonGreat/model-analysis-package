# Data Specification (A03)

> **Template.** Copy to `governance/data-specification.md`. Delete this note and the italic instructions. Variant (b) per `conventions/variant-b-conventions.md` — no measured values, no hashes of run outputs, no observed missingness counts. Every section ends with a status line.

| Metadata Field | Value |
|---|---|
| Document ID | MAP-DS-FM-001 |
| Version | 1.0.0-pre-execution |
| Author / Owner | *(populated at execution)* |
| Project Scope | *(one line)* |
| Regulatory Alignment | *(named references)* |
| Cross-Referenced Artifacts | *(the other artifacts)* |

> **Governance & Scope Notice.** *(What this specification covers: provenance, sampling, missingness handling, leakage prevention, quality metrics, fitness-for-purpose. What it does not cover: the modeling mechanism, which is A05's.)*

---

## 1. Where does the data come from?

*A provenance table. Every field either states a fact or names the check that will confirm it. "Verified from sample header" is not a provenance statement; "the header will be verified at load" is.*

| Field | Value |
|---|---|
| Source name | *(named source)* |
| Publisher | *(publisher)* |
| Access method | *(how it is obtained)* |
| Format | *(format and file structure)* |
| Total rows available | *(count, with "to be confirmed at load" if not yet confirmed)* |
| Total columns available | *(count, with "to be confirmed at load")* |
| Temporal coverage | *(range, with the confirmation method)* |
| Licence | *(terms, with "to be confirmed" if not yet confirmed)* |

### 1.1 Target provenance

*(If the target is derived — from a Kaggle derivative, from a construction — state it. State what is not documented about the derivation. State the limitation that records it.)*

### 1.2 Unit of analysis

*(If the source is a panel, state it. State the check that will confirm whether the sample is loan-month or loan-level. State the limitation that records the unresolved case.)*

**Status: Decided.**

---

## 2. How does it get from source to analysis?

### 2.1 Source publication

*(Rows, columns, vintage coverage, license terms. Same as §1 but at the file level.)*

### 2.2 Sampling

| Field | Value |
|---|---|
| Sample size | *(count)* |
| Sampling method | *(method)* |
| Random seed | *(seed)* |
| Sampling fraction | *(size / population)* |
| Reproducibility check | *(the rule: same seed + same file → same sample; the content hash is the check)* |

*Note on sampling: if the source is a panel, say so, and state the unit-of-analysis implication.*

### 2.3 Load path and fallback

*(The paths the loader resolves. The fallback rule: is a synthetic fallback permitted? If yes, under what conditions? If no, what happens on missing file? Name the rule and the check that enforces it.)*

**Status: Decided.**

---

## 3. What is the lineage?

*(A pipeline lineage diagram — as a text diagram, not a screenshot. A source-system lineage note: what is known about the upstream transformation, and what is not. A lineage-verification table: what checks are performed and where they are recorded.)*

**Status: Decided for the pipeline lineage; Open — decision needed by [milestone] for the source-system lineage (if the upstream is not documented).**

---

## 4. What is missing, and how is it handled?

*The handling rules, not the observed counts. The missingness threshold is stated as a two-tier rule if the project distinguishes investigation from drop. The indicator-before-imputation rule is stated as a rule.*

| Field | Rule |
|---|---|
| Investigation threshold | *(percentage; what happens — flag, not drop)* |
| Drop threshold | *(percentage; what happens — drop, and why this level)* |
| Numeric imputation | *(method)* |
| Categorical imputation | *(method)* |
| Missing indicators | *(rule: created before imputation, preserved as `*_missing`)* |
| Post-imputation state | *(expected; confirmed at execution)* |
| Sentinel handling | *(rule for values like 999 that are missingness in disguise)* |

**Status: Decided for the rules; Deferred to [artifact] for the measured counts.**

---

## 5. How is the sample drawn?

*(A short restatement of §2.2 for readers who come to §5 directly. The unit-of-analysis caveat applies here too.)*

**Status: Decided.**

---

## 6. How are features screened and split?

### 6.1 Feature inventory

*(The inventory schema: what it records per column, what the inclusion rule is, and what it does not record. The inventory is a contract; the specification states the contract, not its contents.)*

### 6.2 Development / validation split

*(The split rule. If the split is deterministic full-sample, say so and say why. If it is a named split, name the split and the seed.)*

**Status: Decided for the inventory schema and the split rule; Deferred to [artifact] for the inventory contents.**

---

## 7. Leakage prevention and diagnostics

### 7.1 The pre-registered leakage list

*(The frozen list is maintained in A04 §1.3. This specification cites it and states the categories. The full per-column enumeration lives in A04.)*

### 7.2 Why pre-registered

*(One paragraph: a post-hoc correlation scan cannot distinguish a true risk driver from post-outcome leakage; freezing the list before inspection is the control.)*

### 7.3 Diagnostic leakage scan

*(The scan: univariate correlation and missingness-correlation checks. What the scan does and what it cannot do. Where the results are recorded — not here.)*

**Status: Decided.**

---

## 8. Data quality score

*(The score formula, the bands, and the statement that the score is descriptive, not a decision threshold. The measured score is in the DCR.)*

**Status: Decided for the formula; Deferred to [artifact] for the measured score.**

---

## 9. Limitations and fitness for purpose

*(Two tables: the model-and-data limitations L1–Ln, and the data-specific limitations D1–Dn. A fitness-for-purpose statement: fit for what, not fit for what. A "what would this need to support a production implementation" list.)*

**Status: Decided.**

---

## 10. Data governance and access

*(Classification, sensitive attributes, geographic granularity, re-identification risk, access controls, retention. For a public dataset, most of this is "not applicable" — say so explicitly.)*

**Status: Decided.**

---

## 11. Document control

*(Version, status, owner, related documents, next review. The status names what is incomplete, if anything, and where the incomplete items are tracked.)*

---

## How to use this template

1. **Write §1 and §9 together.** The provenance and the limitations are the two ends of the same problem: §1 says where the data comes from, §9 says what that means for what the data can support.
2. **Write §4 as rules, not as counts.** The counts are outputs; the rules are the specification. A §4 that says "37 columns have missing values" is a results section; a §4 that says "investigation threshold is 20%, drop threshold is 50%" is a specification.
3. **Write §7.1 before §6.1.** The leakage list defines what the inventory must exclude; the inventory schema is downstream of it.
4. **Do not commit the data.** The specification is for the data, not the data itself. The data belongs in the repository's `.gitignore`.
5. **Review against `checklists/data-spec-review-checklist.md`.**
