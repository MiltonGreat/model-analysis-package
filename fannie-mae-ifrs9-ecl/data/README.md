# Data

This repository does **not** commit the Fannie Mae tape, the clean frame, or the raw sample. It commits the **contract** for the data: how to get it, what the pipeline does with it, and which artifacts are hashed and verifiable. The data itself is regenerable from the ZIP and the run, and it is excluded from the repository by `.gitignore`.

---

## Getting the tape

The pipeline expects `Fannie Mae.zip`, containing `train4.csv`, from the **Fannie Mae Single-Family Loan Performance** dataset (distributed on Kaggle as the derivative `train4.csv`).

Place the ZIP at the repository root:
