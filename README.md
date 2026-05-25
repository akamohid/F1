<div align="center">

# 🏎️ Formula 1 World Championship — Data Visualization & Analytics

### Exploratory Data Analysis, Python Cleaning Pipeline & Power BI Dashboarding on 70 Years of F1 Data

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://python.org)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi)](https://powerbi.microsoft.com)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter)](https://jupyter.org)
[![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?style=flat-square&logo=kaggle)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

> 🏁 A full-stack data visualization study on the **Formula 1 World Championship (1950–2020)** — covering multi-dataset integration, EDA, a Python cleaning pipeline, and an interactive 3-page Power BI dashboard.

</div>

---

## 📋 Contents

- [About the Project](#-about-the-project)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Repo Structure](#-repo-structure)
- [Getting Started](#-getting-started)
- [Dashboard Previews](#-dashboard-previews)
- [Team](#-team)

---

## 🔍 About the Project

Formula 1 is one of the most data-rich sports in the world — and its 70-year historical record offers a unique lens for multi-dimensional visual analytics. This project applies the **What-Why-How visualization framework** to surface meaningful patterns across driver careers, team rivalries, circuit geographies, and race telemetry.

Rather than working with a single flat file, this project integrates **6 relational CSV datasets** from the Ergast API — requiring non-trivial data engineering before a single chart could be drawn. The cleaning pipeline (Python / pandas) handles custom null encoding (`\N`), lap-time string parsing, granularity mismatches (26K race records vs. 600K+ lap records), and cross-table joins — all documented and reproducible in a single Jupyter notebook.

The cleaned data feeds directly into a **Power BI** report with a Star Schema model, DAX measures, and three thematic dashboard pages.

---

## 🏆 Key Insights

| Dimension | Finding |
|---|---|
| **Dominant Constructors** | Ferrari leads all-time in race entries; Mercedes dominates the hybrid era (2014–2020) |
| **Driver Longevity** | Schumacher & Hamilton account for 40%+ of all WDC titles between 1994–2020 |
| **Circuit Geography** | European circuits account for 60%+ of all races; highest altitude: Interlagos (São Paulo) |
| **Lap Consistency** | Consistency StdDev correlates with finishing position — top finishers show tighter lap distributions |
| **DNF Analysis** | Engine failures peaked in the 1980s; collision DNFs spike at street circuits |
| **Points Inflation** | 2010 points system change significantly altered championship dynamics vs. pre-2003 scoring |

---

## 📦 Dataset

**Formula 1 World Championship (1950–2020)** — Ergast API via Kaggle (rohanrao)

| File | Description | Key Attributes |
|---|---|---|
| `results.csv` | Central fact table | points, grid, position, rank, status |
| `drivers.csv` | Driver demographics | nationality, DOB, driverRef |
| `constructors.csv` | Constructor/team info | constructorRef, nationality |
| `races.csv` | Race metadata | year, round, date, circuitId |
| `circuits.csv` | Circuit geospatial data | lat, lng, alt, country |
| `lap_times.csv` | Telemetry (600K+ rows) | lap, milliseconds |

**After joining:** 15+ meaningful attributes across numeric, categorical, temporal, and geospatial dimensions.

**Data challenges addressed:**
- `\N` used as null sentinel (non-standard) — required custom parsing
- Lap times stored as `"1:24.102"` strings → converted to float seconds
- Granularity mismatch between `lap_times` (per-lap) and `results` (per-race) → aggregated to mean/std per race

---

## ⚙️ Methodology

**Pipeline Stages:**

- `Stage 1` — Data acquisition & schema mapping across 6 CSVs (Ergast relational model)
- `Stage 2` — EDA: distribution analysis, null profiling, outlier detection per table
- `Stage 3` — Python cleaning pipeline: null handling, type coercion, derived feature engineering (`Avg_Lap_Time_Sec`, `Consistency_StdDev`)
- `Stage 4` — Data reduction: `lap_times` aggregated to race-level to resolve granularity mismatch
- `Stage 5` — Power BI: Star Schema modeling, DAX measures, 3-page interactive report

**🔍 What-Why-How Framework applied to every visualization:**
- *What* — data type and mark/channel encoding
- *Why* — analytical task (compare, summarize, discover, present)
- *How* — idiom choice justified against alternatives

**📊 Visualization Types Used:**
Choropleth maps (circuit countries), line charts (points over seasons), bar/lollipop charts (driver comparisons), scatter plots (grid vs. finish), box plots (lap consistency), treemaps (constructor share), KPI cards

---

## 📁 Repo Structure

```
F1/
│
├── data/
│   ├── raw/                          # Original Kaggle CSVs (gitignored — too large)
│   └── cleaned/
│       ├── circuits_clean.csv
│       ├── constructors_clean.csv
│       ├── drivers_clean.csv
│       ├── races_clean.csv
│       ├── results_clean.csv
│       └── lap_stats_clean.csv
│
├── notebooks/
│   └── EDA+Cleaning.ipynb            # Full EDA and cleaning pipeline
│
├── dashboards/
│   └── PowerBI_DV_Project.pbix       # Power BI report file
│
├── report/
│   └── DV_Project_Report.docx        # Full written report
│
├── presentation/
│   └── DV_Presentation.pptx          # Final presentation deck
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

**Requirements**

```bash
pip install -r requirements.txt
```

**Run the EDA + Cleaning Notebook**

```bash
jupyter notebook notebooks/EDA+Cleaning.ipynb
```

The notebook walks through every cleaning decision with inline commentary. Cleaned outputs are written to `data/cleaned/`.

**Open the Power BI Dashboard**

Open `dashboards/PowerBI_DV_Project.pbix` in **Power BI Desktop**. If prompted, update the data source path to your local `data/cleaned/` directory via *Transform Data → Data Source Settings*.

> ⚠️ Raw CSVs from Kaggle are excluded from this repo due to file size. Download from [here](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) and place in `data/raw/`.

---

## 📊 Dashboard Previews

The Power BI report spans three pages:

| Page | Focus |
|---|---|
| **Executive Summary** | Championship overview — wins, points, constructors by era |
| **Driver Stats** | Career trajectories, head-to-head comparisons, nationality breakdown |
| **Track DNA** | Circuit-level analysis — altitude, location, DNF rates by venue |

---

## 👥 Team

- **Mohid Arshad** — [GitHub](https://github.com/akamohid) | [LinkedIn](https://www.linkedin.com/in/akamohid/)
- **Mohammad Hasnain** — [LinkedIn](https://www.linkedin.com/in/mohammad-hasnain-3670452a7/)
- **Tahir Mehmood** — [LinkedIn](https://www.linkedin.com/in/tahir-mehmood-622a412a0/)

---

<div align="center">
Made with 🏎️ speed, 📊 precision, and 70 years of racing data.
</div>
