# ⚽ Transfermarkt Analytics

> End-to-end football analytics project combining exploratory analysis, machine learning, and business intelligence to study European football performance using the Transfermarkt dataset.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-F7931E?logo=scikit-learn&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## 📖 About

Final capstone project of the **Workintech Data Scientist & AI Program**, developed by a team of four. The project analyzes European football data from Transfermarkt across **14 leagues and 389 teams**, delivering two interconnected analytical tracks plus a machine-learning prediction layer on top.

---

## 👥 Team & My Contribution

This was a **4-person team project**. I personally led two of the analytical tracks:

| Track | Lead | Notebook | Dashboard |
|-------|------|----------|-----------|
| 💰 **Squad Value vs. Team Success** | **Uğur Batuhan Tuna** *(me)* | `01_eda_squad_value/KadroDegeri_vs_Basari.ipynb` | 9.3 / 10 |
| ⚽ **Match Result Prediction** | **Uğur Batuhan Tuna** *(me)* | `02_eda_match_prediction/` + `03_ml_match_predictor/` | 10 / 10 |
| 📊 *[Track 3 name]* | *[Teammate name / @github]* | — | — |
| 🎯 *[Track 4 name]* | *[Teammate name / @github]* | — | — |

> This repository contains the tracks I led. For the full team project context, the other two tracks are briefly referenced but not included here.

---

## 🏗️ How the Pipeline Fits Together

```
           ┌─────────────────────────────┐
           │  Raw Transfermarkt Data     │
           │  (data/raw/)                │
           └──────────┬──────────────────┘
                      │
        ┌─────────────┴──────────────┐
        │                            │
        ▼                            ▼
┌───────────────────┐       ┌────────────────────┐
│ 01 EDA            │       │ 02 EDA             │
│ Squad Value vs    │       │ Match Prediction   │
│ Success           │       │ (data prep)        │
└─────────┬─────────┘       └──────────┬─────────┘
          │                            │
          ▼                            ▼
┌───────────────────┐       ┌────────────────────┐
│ Power BI          │       │ Processed dataset  │
│ Kadro Değeri      │       │ (data/processed/)  │
│ Dashboard         │       └──────────┬─────────┘
└───────────────────┘                  │
                                       ▼
                             ┌────────────────────┐
                             │ 03 ML Model        │
                             │ MacTahmini with    │
                             │ Predictor          │
                             └──────────┬─────────┘
                                        │
                                        ▼
                             ┌────────────────────┐
                             │ Power BI           │
                             │ Match Prediction   │
                             │ Dashboard          │
                             └────────────────────┘
```

Two EDA notebooks do the heavy lifting (cleaning, feature engineering, exploratory analysis). The match-prediction ML model is then trained on the cleaned dataset produced by notebook 02.

---

## 🏗️ Project Structure

```
transfermarkt-analytics/
│
├── 📁 notebooks/
│   ├── 01_eda_squad_value/
│   │   └── KadroDegeri_vs_Basari.ipynb          # EDA + squad value vs success analysis
│   ├── 02_eda_match_prediction/
│   │   └── eda_match_prediction.ipynb           # Data prep for the ML model
│   └── 03_ml_match_predictor/
│       └── MacTahminiwithPredictor_Model.ipynb  # ML training + predict_match() demo
│
├── 📁 data/
│   ├── raw/                                      # Raw Transfermarkt data (see data/README.md)
│   ├── processed/                                # Output of notebook 02, input to notebook 03
│   └── README.md
│
├── 📁 dashboards/
│   ├── KadroDegeriVsBasariFinalVersionDone.pbix
│   ├── Match_Prediction.pbix
│   └── README.md
│
├── 📁 docs/
│   ├── sunum_rehberi.md                          # Presentation guide
│   └── mac_tahmini_ozet.md                       # Match prediction technical summary
│
├── 📄 requirements.txt
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

---

## 🛠️ Tech Stack

**Data & Cloud**
- Google BigQuery — backup of the raw Transfermarkt dataset: `ace-ripsaw-484811-q9.Football_TransferMarket`
- Local CSV/Parquet — primary working format for analysis and modeling
- Google Colab — notebook environment

**Python**
- `pandas`, `numpy` — data manipulation
- `scikit-learn` — ML models (Logistic Regression, Random Forest)
- `matplotlib`, `seaborn` — plots inside notebooks

**Visualization**
- Power BI Desktop — interactive dashboards

**Collaboration**
- GitHub, Trello

---

## 📊 Track 1 — Squad Value vs. Team Success

**Question:** *Do teams with higher squad market values actually win more? Who punches above their weight?*

**Notebook:** [`notebooks/01_eda_squad_value/KadroDegeri_vs_Basari.ipynb`](notebooks/01_eda_squad_value/)

### Approach
- Clean and join Transfermarkt squad-value data with league standings across 14 leagues.
- Compute correlation between total squad value and sporting outcomes (points, wins, goal difference).
- Identify outlier clubs — over-performers and under-performers relative to their market value.
- Export aggregated metrics for the Power BI dashboard.

### Dashboard

**File:** `dashboards/KadroDegeriVsBasariFinalVersionDone.pbix`

![Kadro Değeri Dashboard](dashboards/kadro_degeri_dashboard.png)

> *Screenshot will appear here once added.*

**Project Review Score: 9.3 / 10**

---

## ⚽ Track 2 — Match Result Prediction

**Question:** *Can we predict home-win / draw / away-win from squad value, form, and head-to-head history?*

This track is split across **two notebooks**: one for data preparation, one for the ML model.

### 🧪 Step 1 — EDA & Data Preparation

**Notebook:** [`notebooks/02_eda_match_prediction/eda_match_prediction.ipynb`](notebooks/02_eda_match_prediction/)

- Load raw match and club data from `data/raw/`.
- Clean, join, and engineer features:
  - Squad market value differential (home vs. away)
  - Recent form (points in last N matches)
  - Head-to-head historical record
  - Home advantage indicator
  - League-level context features
- Export the processed dataset to `data/processed/` for use by the ML notebook.

### 🤖 Step 2 — ML Model & Live Predictor

**Notebook:** [`notebooks/03_ml_match_predictor/MacTahminiwithPredictor_Model.ipynb`](notebooks/03_ml_match_predictor/)

- Load the processed dataset from `data/processed/`.
- Train and compare Logistic Regression and Random Forest.
- Evaluate with accuracy, precision/recall, and confusion matrices.
- Expose a `predict_match(home_team, away_team)` function returning probabilities for each outcome.

### Dashboard

**File:** `dashboards/Match_Prediction.pbix`

![Match Prediction Dashboard](dashboards/match_prediction_dashboard.png)

> *Screenshot will appear here once added.*

**Dashboard highlights**
- Dark-themed UX for readability
- Consistent color coding: 🟢 Home / 🟠 Draw / 🔴 Away
- Interactive match selector backed by the ML model

**Project Review Score: 10 / 10**

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Power BI Desktop (to open the `.pbix` files) — [download here](https://powerbi.microsoft.com/desktop/)

### Install dependencies

```bash
git clone https://github.com/ubtuna/transfermarkt-analytics.git
cd transfermarkt-analytics

python -m venv venv
source venv/bin/activate          # Linux/Mac/WSL
# venv\Scripts\activate           # Windows PowerShell

pip install -r requirements.txt
```

### Running the notebooks

The notebooks are designed to run in **order**:

1. **Track 1 (standalone):**
   - Open `notebooks/01_eda_squad_value/KadroDegeri_vs_Basari.ipynb`
   - Make sure `data/raw/` is populated (see [data/README.md](data/README.md))
   - Run all cells

2. **Track 2 (two-step):**
   - First run `notebooks/02_eda_match_prediction/eda_match_prediction.ipynb` → produces a cleaned dataset in `data/processed/`
   - Then run `notebooks/03_ml_match_predictor/MacTahminiwithPredictor_Model.ipynb` → trains the model and exposes `predict_match()`

### Using Google Colab

All three notebooks also run on Colab. Just upload the raw data files to your Colab session (or mount Google Drive) and point the data paths accordingly.

---

## 📚 Documentation

- [📑 Presentation Guide](docs/sunum_rehberi.md) — overview used during the project defense
- [📋 Match Prediction Summary](docs/mac_tahmini_ozet.md) — technical summary of the ML track

---

## 🔭 Next Steps

Ideas I'd like to explore in a future version:

- [ ] Add a `dbt` layer for modular data transformations
- [ ] Benchmark Random Forest against XGBoost and LightGBM
- [ ] Wrap `predict_match()` in a simple Streamlit app
- [ ] Schedule BigQuery refreshes for a live demo

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Uğur Batuhan Tuna**
Data Scientist / Data Analyst | Workintech Graduate | Ex-Capgemini

- 🔗 LinkedIn: [linkedin.com/in/ugur-tuna-187504160](https://www.linkedin.com/in/ugur-tuna-187504160/)
- 🐙 GitHub: [@ubtuna](https://github.com/ubtuna)
- 📧 Email: ubtuna@gmail.com

---

<p align="center">
  <sub>Built with ☕ and an unreasonable amount of football statistics.</sub>
</p>
