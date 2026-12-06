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
- `data/g
