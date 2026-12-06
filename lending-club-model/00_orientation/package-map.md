# Package Map

This package contains the specifications, contracts, and evidence for the
Lending Club consumer credit risk validation. It is the **reviewer's view** of
a pipeline whose **code** lives in the companion pipeline repository.

## The three layers

┌─────────────────────────────┐
│ 01_specifications/ │ The pre-registration suite (6 documents)
│ LC-A01-PDR LC-A03-DS │ What problem, what data, what features,
│ LC-A04-FDL LC-A05-MD │ what method, what artifacts, what thresholds
│ LC-A06-PS LC-A07-DCR │
└──────────────┬──────────────┘
│ executed by
▼
┌─────────────────────────────┐
│ (pipeline repository) │ NB01 → NB02 → NB03 → NB04 → NB05
│ notebooks/01..05 │ The code. Not in this package.
└──────────────┬──────────────┘
│ produces
▼
┌─────────────────────────────┐
│ 03_evidence/ │ The artifacts the specifications required
│ nb01/ nb02/ nb03/ │ the pipeline to produce. Organized by
│ nb04/ nb05/ │ the notebook that wrote them.
└──────────────┬──────────────┘
│ summarized by
▼
┌─────────────────────────────┐
│ 04_summary/ 05_audit/ │ One-page verdict, findings, compliance;
│ VERDICT FINDINGS │ manifest and run ledger for reproducibility.
│ COMPLIANCE MANIFEST │
└─────────────────────────────┘


## The six specifications

| ID | Document | Owns | Executed by |
|---|---|---|---|
| LC-A01-PDR | Problem Definition Record | Problem, intended use, population, target, pre-registered criteria, boundary | All notebooks (as constraints) |
| LC-A03-DS | Data Specification | Data provenance, schema, missingness, leakage list, limitations | NB01 (load, schema, leakage) |
| LC-A04-FDL | Feature Decision Log | Per-feature inclusion/exclusion rules, engineered features, proxy notes | NB01 (inventory), NB02 (engineering) |
| LC-A05-MD | Methodology Document | Model candidates, frozen parameters, pipeline steps, fairness/calibration methods | NB02 (training), NB03 (validation) |
| LC-A06-PS | Pipeline Specification | Stage outputs, artifact schemas, acceptance criteria, contract enforcement, seed owner | All notebooks (as contracts) |
| LC-A07-DCR | Decision Criteria Register | Thresholds, bands, point weights, guards, change authority | NB03 (applies), NB04 (maps to frameworks) |

## The two contracts

| File | Mirrors | Read by |
|---|---|---|
| `02_contracts/ds_appendix_a.tsv` | LC-A03-DS Appendix A | NB01 (schema set-equality) |
| `02_contracts/ds_section5_leakage.tsv` | LC-A03-DS §5 | NB01, NB02 (leakage set-equality) |

## The evidence

Each `03_evidence/nbXX/` directory contains the artifacts that notebook wrote.
The most important single file is `03_evidence/nb03/performance_summary_v2.json`:
it carries the verdict (`authored_by: "NB03"`), the risk score, and the
component points. NB02's version of the same file (in `03_evidence/nb02/`) has
`authored_by: null` — that is the verdict-ownership discipline made visible.

## Reading order

If you are new to the package, read in this order:

1. `00_orientation/package-map.md` (this file)
2. `00_orientation/reading-order.md`
3. `00_orientation/glossary.md`
4. `01_specifications/LC-A01-PDR.md`
5. `04_summary/VERDICT.md`
6. `04_summary/FINDINGS.md`
7. `04_summary/COMPLIANCE.md`
8. The full specifications (LC-A03-DS through LC-A07-DCR)
9. The evidence, as needed
10. `05_audit/REPRODUCTION.md`

The PDR comes before the verdict because the verdict is only meaningful against
the criteria the PDR pre-registered. The summary comes before the full
specifications because a reader should know the answer before reading the rules.
