# 📊 Data

This folder holds the datasets used by the notebooks. It's split into two sub-folders that reflect the analysis pipeline.

## 📂 Structure

```
data/
├── raw/          # Raw Transfermarkt data — input for notebooks 01 and 02
└── processed/    # Cleaned data produced by notebook 02 — input for notebook 03
```

## 📥 What each folder contains

### `data/raw/`
The original Transfermarkt dataset used for:
- **Notebook 01** (Squad Value vs. Success analysis)
- **Notebook 02** (Match Prediction EDA / data preparation)

Both notebooks start from these files — the EDAs do their own cleaning and feature engineering.

### `data/processed/`
The output of **Notebook 02** (`eda_match_prediction.ipynb`). This is the cleaned, feature-engineered dataset that **Notebook 03** (the ML predictor) consumes to train models and make predictions.

> If you clone the repo and want to run Notebook 03 directly, you need to run Notebook 02 first to generate the processed data — or place your own processed file in `data/processed/`.

---

## 🗄️ Original Data Source

The raw data was sourced from [Transfermarkt](https://www.transfermarkt.com/) and a backup of it lives in BigQuery for the course:

- **BigQuery Project:** `ace-ripsaw-484811-q9`
- **Dataset:** `Football_TransferMarket`
- **Access:** private / course-internal. Most of the analysis was done on local copies of the data rather than against BigQuery directly.

---

## ⚙️ If You Want to Reproduce the Analysis

If you'd like to run the notebooks with your own Transfermarkt data:

1. Place the raw CSV/Parquet files in `data/raw/` using the same filenames referenced in the notebooks.
2. Run the notebooks in order (01 → 02 → 03).
3. The processed dataset will land in `data/processed/` automatically.

---

## ⚠️ Committed vs. Ignored

Raw data files are **not** committed to the repository to keep it lightweight. The `.gitignore` excludes common data extensions (`.csv`, `.xlsx`, `.parquet`, `.json`). Only `data/README.md` itself (this file) and the folder structure are committed.

If you received the data via the course or from the team, drop it into `data/raw/` locally and you're ready to go.
