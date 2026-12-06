# Feature Decision Log (A04)

> **Template.** Copy to `governance/feature-decision-log.md`. Variant (b). Every section ends with a status line.

| Metadata Field | Value |
|---|---|
| Document ID | FM-FDL-001 |
| Version | 1.0.0-pre-execution |
| Author / Owner | *(populated at execution)* |
| Cross-Referenced Artifacts | *(the other artifacts)* |

> **The leakage test this log applies.** For every feature, the log answers: **is the feature available at the moment of the decision the analysis supports?** A feature that becomes available only after the decision is leakage, however strong its correlation. A feature excluded for redundancy (collinearity) is recorded distinctly from a feature excluded for temporal leakage; the two are different failures.

---

## 1. Which features are included, and which are excluded?

### 1.1 Named exclusions — redundancy

*(Features excluded because they carry no independent information. A collinearity exclusion, not a leakage exclusion.)*

| Feature | Decision | Rationale | Availability |
|---|---|---|---|
| *(feature)* | EXCLUDE | *(reason)* | *(origination; redundant)* |

### 1.2 Named exclusions — target-derived

*(Features excluded because they are deterministic transforms of the target.)*

| Feature | Decision | Rationale | Availability |
|---|---|---|---|
| *(feature)* | EXCLUDE | *(reason)* | *(target-derived)* |

### 1.3 Post-origination fields — evaluated and excluded (`KNOWN_LEAKAGE`)

**This is the authoritative `KNOWN_LEAKAGE` list.** Every column here becomes available only after origination. The list is frozen before data inspection; additions require explicit governance approval and a version bump.

| Category | Example columns | Why it leaks |
|---|---|---|
| Delinquency-status fields | *(examples)* | *(observed after origination)* |
| UPB / balance history | *(examples)* | *(post-origination evolution)* |
| Servicing / modification flags | *(examples)* | *(post-origination events)* |
| Target transforms | *(examples)* | *(derived from the target)* |

### 1.4 Included inputs

*(The feature list, with role, transform pointer, and availability. The inclusion rule: feature_inventory records INCLUDE, does not match KNOWN_LEAKAGE, passes the leakage scan, and is available at or before the decision point.)*

| Feature | Role | Transform (pointer) | Available at decision time? |
|---|---|---|---|
| *(feature)* | *(role)* | *(A05 §x.y)* | *(Y / N / Conditional)* |

### 1.5 The decision point

*(What "available at decision time" means. For a reporting-date decision, it means available at or before the reporting date. State the test.)*

**Status: Decided for §1.1–§1.3 and §1.5; Deferred to [artifact] for the complete included-feature enumeration (§1.4).**

---

## 2. How is each feature transformed?

*(A pointer section. The per-feature transform specification is owned by another artifact — name it. The log records the decision that transforms are owned there; it does not duplicate the detail.)*

**Status: Deferred to [artifact] — owner: [role].**

---

## 3. Which features are proxies, and what gap do they introduce?

*(Proxy, intended concept, gap, mitigation. The target proxy's gap is the one that matters most; it must state what is unverified about the target's construction.)*

| Proxy | Intended concept | Gap introduced | Mitigation |
|---|---|---|---|
| *(proxy)* | *(concept)* | *(gap)* | *(mitigation)* |

**Status: Decided for the proxy list and gaps; Deferred to [artifact] for the target-proxy framing.**

---

## 4. Why does each feature matter (business meaning)?

*(One line per feature. The meaning is the analyst's judgment; the log records the decision to assign a meaning, not the wording.)*

| Feature | Intended business meaning | Status |
|---|---|---|
| *(feature)* | *(meaning)* | *(Decided / Deferred)* |

**Status: Decided for the requirement; Deferred to [artifact] for the per-feature wording.**

---

## 5. How stable is each feature?

*(The planned stability evidence, not the measured stability. A separate open item if the feature set for stability evidence is not yet decided.)*

| Evidence | What it will show | Planned location |
|---|---|---|
| *(evidence)* | *(what)* | *(artifact)* |

**Status: Deferred to [artifact] for the evidence; Open — decision needed by [milestone] for the feature set.**

---

## 6. What fairness implications does each feature carry?

*(A fairness implication and testing plan per feature. The scope caveat: no direct protected-class testing is possible on this dataset, and geographic proxies are not protected classes.)*

| Feature | Fairness implication | Testing plan |
|---|---|---|
| *(feature)* | *(implication)* | *(plan)* |

**Status: Decided that all fairness testing is proxy-based; Deferred to [artifact] for the per-feature plan.**

---

## 7. Deferral and open-item register

*(Every Deferred and Open status line has a row here. The register is the index of what is unfinished.)*

| # | Item | Deferred to | Owner | Trigger |
|---|---|---|---|---|
| 1 | *(item)* | *(artifact)* | *(role)* | *(milestone)* |

---

## How to use this template

1. **Write §1.3 before §1.1 and §1.2.** The leakage list is the most important part of the log; the redundancy and target-derived exclusions are easier to add once the leakage categories are named.
2. **Do not let §2 become a duplicate.** The transform detail belongs in the methodology document; the feature log points at it. A feature log that restates the transforms is a feature log that will drift from the methodology.
3. **Write §1.5 before §1.4.** The test for "available at decision time" has to be stated before the features are evaluated against it, or the test will be tuned to the features.
4. **Review against the leakage test at the top of the template**, not against a general "is this a good feature" intuition.
