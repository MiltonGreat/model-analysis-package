# Data

This repository does **not** commit the Fannie Mae tape, the clean frame, or the raw sample. It commits the **contract** for the data: how to get it, what the pipeline does with it, and which artifacts are hashed and verifiable. The data itself is regenerable from the ZIP and the run, and it is excluded from the repository by `.gitignore`.

---

## Getting the tape

The pipeline expects `Fannie Mae.zip`, containing `train4.csv`, from the **Fannie Mae Single-Family Loan Performance** dataset (distributed on Kaggle as the derivative `train4.csv`).

Place the ZIP at the repository root: Fannie Mae.zip


NB01 resolves the file in one location: `Fannie Mae.zip` in the **current working directory** at the time the notebook runs. If you launch the notebook from `notebooks/`, that directory is `notebooks/`, and the ZIP must be there (or the notebook must `chdir` to the repo root — see "Where outputs go" below).

If the ZIP is not found, NB01 falls back to synthetic data. **The fallback is not silent.** It is loud, recorded as `NON_AUTHORITATIVE`, and the output is named with a `*_synthetic.csv` suffix so no downstream artifact can cite it as real. This is the behavior the reconciled NB01 implements (A03 §2.3, A09 D-06). A reader who needs to confirm whether a run used real or synthetic data should check the audit log for the line `Data Source: Real Fannie Mae Data (Random Sample)` vs. `Data Source: Synthetic Data (NON-AUTHORITATIVE)`.

---

## Where outputs go

NB01 and NB02 write to `outputs/`, `data/`, and `logs/` **relative to the directory the notebook was launched from**. If you launch from `notebooks/`, those directories are created under `notebooks/`, not at the repository root. Two options:

1. **Launch from the repository root** (recommended). Open Jupyter with `jupyter notebook` from the repo root, then open `notebooks/01_data_preparation.ipynb`. The working directory will be the repo root, and outputs will land where the repo structure expects them.
2. **Move the outputs** after the run: move `notebooks/outputs`, `notebooks/data`, and `notebooks/logs` to the root. This works but recurs on every fresh clone unless you adopt option 1.

`run/verify.py` checks artifacts against `run_manifest.md`, which lists them with repo-root-relative paths. If your outputs are under `notebooks/`, `run/verify.py` will report them as `MISSING` at the paths it expects.

---

## What is committed

| File | Produced by | Why it is committed |
|---|---|---|
| `data/assumptions_register.csv` | NB01 | Small, stable, the audit anchor. Every threshold, parameter, and assumption in one file. |
| `data/schema.md` | Hand-written | The 179-column schema: what each column is, which are constructed, which are `KNOWN_LEAKAGE` candidates. |
| `data/sample/fannie_mae_final_clean_sample.csv` | `generate_sample.py` | 100 rows plus header, for inspection. Not the data. |
| `data/sample/generate_sample.py` | Hand-written | Produces the sample from the clean frame. Run after NB01 if you want the sample to match your run. |

## What is not committed, and why

| File | Why not |
|---|---|
| `Fannie Mae.zip` | ~500 MB compressed, ~1.67M rows. Regenerable from Kaggle; the hash and the run ID make it verifiable without committing it. |
| `data/fannie_mae_final_clean.csv` | ~83 MB, regenerable from the ZIP and the run. The hash is in `run_manifest.md`; the hash is the reproducibility check. |
| `data/fannie_mae_raw_sample.csv` | Regenerable from the ZIP; not needed for the pipeline's outputs. |
| `logs/*.log` | Regenerable; the run IDs are in `run_manifest.md`. |

---

## The two things that are hashed, not committed

The clean frame and the tape are the two artifacts that are **hashed but not committed**. The hash is the reproducibility check: a reader who regenerates the frame can compare its hash against `run_manifest.md` and know whether they produced the same artifact the committed outputs were produced from.

| Artifact | Hash | Where recorded |
|---|---|---|
| `data/fannie_mae_final_clean.csv` | *(the 16-char hash from `run/hash_artifacts.py`)* | `run_manifest.md` |
| `Fannie Mae.zip` | *(the 16-char hash of the ZIP)* | *(not recorded; the ZIP is the input, not the output)* |

The clean frame's hash is recorded in `run_manifest.md` and in the `input.hash` field of `ecl_results.json`. If your regenerated frame's hash differs, your frame is not the one the committed outputs were produced from.

---

## What the data contains

The Fannie Mae Single-Family Loan Performance tape is a **loan-month panel**: each row is a loan's status in a reporting month, not a distinct loan. The 100,000-row sample the pipeline draws is therefore 100,000 loan-month observations, not 100,000 distinct loans. NB01's L11 check records this:

> `L11 check: rows=100000, unique IDs=65057, repeats=34943`
> `L11 CONFIRMED: sample is loan-month rows, not distinct loans`

The target column, `TARGET`, is a **loan-month delinquency flag**, not a loan-level default flag. NB01's L12 check records the evidence:

> `L12 check: TARGET by DPD_INT: DPD_INT=0 → 0.008021, DPD_INT=1 → 1.000000`

This means `TARGET` is 100% at `DPD_INT=1` and 0.80% at `DPD_INT=0` — the signature of a delinquency-month flag. L12 is closed on this evidence: the Stage 3 share in the ECL output is a share of loan-month observations in a delinquent reporting month, **not** a share of loans that have reached a credit event.

Both of these are recorded in A09 (the reconciliation record) and in the `stage_disclosure` field of `ecl_results.json`. A reader who uses the data should read A09's rows D-04, D-05, D-12, and D-16 before drawing any conclusion from a portfolio-level figure.

---

## Provenance and limitations

- **Source:** Fannie Mae Single-Family Loan Performance Data, published by the Federal National Mortgage Association, distributed on Kaggle as `train4.csv`.
- **Licence:** public dataset; terms permit analytical use. Confirm the exact Fannie Mae / Kaggle distribution terms before redistributing.
- **Temporal coverage:** vintage years 2021–2023 *(to be confirmed against `YEARMONTH` at load)*.
- **Known limitations:**
  - **L11** — unit of analysis confirmed open. The sample is loan-month rows, not distinct loans.
  - **L12** — target construction closed on evidence. `TARGET` is a loan-month delinquency flag.
  - **D1** — source-system lineage not recorded. The pipeline records the sample's provenance (hash), not the upstream Fannie Mae / Kaggle transformation.
  - **D3** — joint/co-borrower imputation is independent. Median/mode imputation does not preserve conditional relationships across related columns.

The full limitation list is in `governance/data-specification.md` (A03) §9.

---

## Why the data is not committed, in one sentence

The tape is ~500 MB and the clean frame is ~83 MB; both are regenerable from the ZIP and the run, and both are hashed in `run_manifest.md`. Committing them would not make the pipeline more reproducible — the hash and the run ID already do that — and it would make the repository difficult to clone. **The contract is committed; the data is not.**
