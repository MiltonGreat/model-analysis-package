# Reproduction

The package is reproducible end-to-end. A reader who clones the pipeline
repository, downloads the data, installs the pinned requirements, and runs
the five notebooks produces the same content hashes as the artifacts in this
package (assuming the same seed, the same data, and the same notebook versions).

## The claim

> Any re-run with the same seed, same data, and same notebook versions
> produces the same content hash. A different content hash means the input
> data, the cleaning, or the code changed.

This is the sentence from LC-A06-PS §6.3. It is the reproduction's contract.

## How to reproduce

### 1. Clone the pipeline repository

The code is in the companion repository (the one with `notebooks/`,
`config/`, `requirements.txt`). It is not in this package.

### 2. Download the data

See `data/README.md` in the pipeline repository. The two datasets are:

- `data/loans_full_schema.csv` — the OpenIntro extract (10,000 rows, 55 columns).
- `data/german_credit_data.csv` — the UCI Statlog German Credit, German-named variant.

The pipeline logs the SHA-256-16 of each on load. A different hash means a
different file.

### 3. Install the pinned requirements

pip install -r requirements.txt


The versions are pinned because the content hashes depend on them. A different
version of `scikit-learn` or `xgboost` will produce slightly different
floating-point results and therefore different hashes.

### 4. Run the five notebooks, in order

01_exploratory_data_analysis.ipynb
02_model_development.ipynb
03_model_validation.ipynb
04_governance_compliance_report.ipynb
05_german_credit_cross_validation.ipynb


The order is not optional. NB02 reads NB01's output; NB03 reads NB02's;
NB04 and NB05 read NB03's.

**One gotcha (the "already authored" guard):** NB03 refuses to run on a
`performance_summary_v2.json` that already has `authored_by != null`. If you
re-run NB03 after a previous NB03 run, you must first re-run NB02 to reset
the summary to `authored_by: null`. This is the verdict-ownership discipline
working; it is not a bug.

### 5. Compare the hashes

After the five notebooks have run, compute the SHA-256-16 of each artifact:

```python
import hashlib
from pathlib import Path

def sha256_16(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()[:16]

for f in sorted(Path("outputs/reports").iterdir()):
    if f.is_file():
        print(f"{f.name}\t{sha256_16(f)}")

Compare against 05_audit/ARTIFACT_MANIFEST.tsv. Every hash should match.

### 6. What to do if the hash does not match

A different hash means one of three things:

1. **The input data changed.** Check the SHA-256-16 of
    data/loans_full_schema.csv against the value in the pipeline's log. If
    it differs, the file is not the one the artifacts were produced against.

2. **The cleaning or feature engineering changed.** Check the notebook
    versions against 05_audit/RUN_LEDGER.tsv. A different
    notebook_version produces a different hash.

3. **The code changed without a version bump.** This is a defect. The
    notebook_version is supposed to change when the code changes; if it
    did not, the hash mismatch is the evidence.

#### What the reproduction does not cover

The reproduction covers the artifacts (the JSON and CSV files in
03_evidence/). It does not cover:

-  The **model pickles** (models/*.pkl) — they are reproducible but binary;
    the evidence is the predictions and the metrics, not the trained objects.

-   The **logs** (logs/*.log) — per-run, timestamped; the RUN_LEDGER.tsv
    is the summary.

-   The **audit trail** in the package's 05_audit/ — the manifest and the
    ledger are the package's own; they are written by hand, not by the
    pipeline.

#### The one caveat

The xgboost version is pinned at 3.0.0. The NB02 code uses
use_label_encoder=False, which is deprecated in XGBoost 3.x. It still works
(the notebook runs), but a fresh run may emit a deprecation warning. The
warning is not a failure; it is a forward-compatibility note.

### Historical runs

The RUN_LEDGER.tsv includes the v2.1 run (the earlier run, with verdict
REJECT, risk score 6, 11 validation findings) for context. The v3.x run is
the one this package describes. The v2.1 artifacts are not in this package;
if you want to reproduce them, use the v2.1 notebook versions and the v2.1
data (the same loans_full_schema.csv, but with the KNOWN_LEAKAGE list
from the v2.1 code, which included months_since_last_delinq,
months_since_90d_late, and months_since_last_credit_inquiry — three
features the v3.x pipeline does not remove as leakage, because the v3.x
leakage list is the DS §5 set of six).


**Check before committing:** the claim and the caveat are accurate for your environment. The xgboost 3.0.0 deprecation warning is worth keeping; it is the kind of forward-compatibility note a reviewer appreciates.

---

## What to create, in order

1. **`00_orientation/package-map.md`** — copy the draft, check the spec IDs and directory names.
2. **`00_orientation/reading-order.md`** — copy the draft.
3. **`00_orientation/glossary.md`** — copy the draft, check the finding ID prefixes.
4. **`04_summary/VERDICT.md`** — copy the draft, check the numbers against `03_evidence/nb03/performance_summary_v2.json`.
5. **`04_summary/FINDINGS.md`** — copy the draft, check the counts against the three registers.
6. **`04_summary/COMPLIANCE.md`** — copy the draft, check the status counts against `03_evidence/nb04/compliance_scorecard_v2.json`.
7. **`05_audit/ARTIFACT_MANIFEST.tsv`** — generate with the script (do not hand-write; the hashes must be the actual ones).
8. **`05_audit/RUN_LEDGER.tsv`** — write by hand, reading `run_id` and `notebook_version` from the artifacts.
9. **`05_audit/REPRODUCTION.md`** — copy the draft.

The two TSVs are the only files that need real data (the hashes and the run_ids). The seven markdown files are drafted; they need a check, not a write.

If you paste the content of `03_evidence/nb03/performance_summary_v2.json` and the three findings registers, I can fill in the exact numbers in the drafts and give you the final versions. Otherwise, the drafts are accurate to the v3.x run as I understand it from the output you have pasted across the conversation.
