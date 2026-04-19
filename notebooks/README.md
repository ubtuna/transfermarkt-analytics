# 📓 Notebooks

Three notebooks, covering the two tracks I led in the project.

## 📂 Structure

```
notebooks/
├── 01_eda_squad_value/
│   └── KadroDegeri_vs_Basari.ipynb           # Track 1 — full EDA + analysis
│
├── 02_eda_match_prediction/
│   └── eda_match_prediction.ipynb            # Track 2 — data prep for ML
│
└── 03_ml_match_predictor/
    └── MacTahminiwithPredictor_Model.ipynb   # Track 2 — ML model + predict_match()
```

## ▶️ Execution Order

The notebooks are designed to run in this sequence:

1. **`01_eda_squad_value/KadroDegeri_vs_Basari.ipynb`** — fully self-contained, reads from `data/raw/`.
2. **`02_eda_match_prediction/eda_match_prediction.ipynb`** — reads from `data/raw/`, writes the cleaned dataset to `data/processed/`.
3. **`03_ml_match_predictor/MacTahminiwithPredictor_Model.ipynb`** — reads the cleaned dataset from `data/processed/` and trains the ML model.

> Notebook 03 **depends on** the output of Notebook 02. Run them in order the first time.

---

## 💰 Notebook 01 — Squad Value vs. Team Success

**Goal:** Quantify the relationship between squad market value and sporting success across 14 European leagues.

**What it does:**
- Loads raw Transfermarkt data (squad values, league standings).
- Cleans, joins, and aggregates to the club-season level.
- Computes correlation between total squad value and league points / wins / goal difference.
- Identifies outlier clubs (over- and under-performers).
- Produces the aggregated metrics consumed by the Power BI dashboard.

---

## ⚽ Notebook 02 — Match Prediction EDA & Data Prep

**Goal:** Turn raw match data into a clean, feature-engineered dataset ready for ML.

**What it does:**
- Loads raw match data and club data from `data/raw/`.
- Cleans and joins tables; handles missing values and type issues.
- Engineers predictive features:
  - Squad market value differential (home vs. away)
  - Recent form (rolling points over the last N matches)
  - Historical head-to-head record
  - Home advantage indicator
  - League-level context features
- Writes the processed dataset to `data/processed/` for Notebook 03.

---

## 🤖 Notebook 03 — ML Match Predictor

**Goal:** Train a classifier that predicts match outcomes and expose it as an easy-to-use function.

**What it does:**
- Loads the processed dataset from `data/processed/`.
- Trains and compares **Logistic Regression** and **Random Forest** classifiers.
- Evaluates with accuracy, precision/recall, and a confusion matrix.
- Exposes a `predict_match(home_team, away_team)` function that returns:
  - `P(home_win)`, `P(draw)`, `P(away_win)`
- Feeds predictions into the Match Prediction Power BI dashboard.

---

## ☁️ Running on Google Colab

All three notebooks were originally developed in Colab. To run them there:

1. Open the `.ipynb` file in Colab (`File → Upload notebook`).
2. Upload the required data files to the Colab session (or mount your Google Drive).
3. Update any hard-coded file paths if needed (look for `/content/...` or similar).
4. Run cells in order.

---

## 🔐 Authentication Notes

If any notebook reconnects to BigQuery (optional — most of the work was done on local files), you'll need Google Cloud credentials:

```bash
gcloud auth application-default login
```

Or in Colab, use the built-in authentication helper:

```python
from google.colab import auth
auth.authenticate_user()
```
