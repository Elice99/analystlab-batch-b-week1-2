# analystlab-batch-b-week1-2

# AnalystLab Africa — Data Analytics Internship (Batch B)
**Week 1–2 Task: Data Cleaning & Exploratory Data Analysis**

This repo contains my Week 1–2 submission for the AnalystLab Africa Batch B internship program. The task covers data cleaning, EDA, and visualization across two real-world datasets.

---

## Datasets

| Dataset | Source | Rows (Raw) | Rows (Cleaned) |
|---|---|---|---|
| Netflix Movies & TV Shows | [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) | 8,807 | X,XXX |
| E-Commerce Transactions | [Kaggle](https://www.kaggle.com/datasets/vijayuv/onlineretail) | 541,909 | X,XXX |

---

## Repo Structure

```
analystlab-africa-eda-batch-b/
│
├── netflix/
│   ├── data/
│   │   ├── raw/                       # Original dataset as downloaded
│   │   └── processed/                 # Cleaned CSV files
│   ├── notebook/                      # Jupyter notebook — cleaning, EDA, visualizations
│   ├── output/                        # Saved visualization charts
│   └── doc/                           # One-page summary report
│
├── onlineretail/
│   ├── data/
│   │   ├── raw/                       # Original dataset as downloaded
│   │   └── processed/                 # Cleaned CSV files (sales + returns)
│   ├── notebook/                      # Jupyter notebook — cleaning, EDA, visualizations
│   ├── output/                        # Saved visualization charts
│   └── doc/                           # One-page summary report
│
└── README.md
```

---

## What Was Done

### Task 1 — Dataset Understanding
- Loaded both datasets into Python using Pandas
- Inspected shape, data types, numerical and categorical columns
- Identified primary keys and described what each dataset contains

### Task 2 — Data Cleaning
- Handled missing values column by column with documented reasoning
- Removed duplicate rows
- Standardized column names, date formats, text casing and data types
- Validated data for invalid values, outliers and inconsistent records
- Built a cleaning summary table for each dataset

### Task 3 — Exploratory Data Analysis
- Generated summary statistics for all numerical columns
- Ran 5 exploratory analyses per dataset covering distribution, trends, top performers and customer behavior

### Task 4 — Visualizations
- Built 5 charts per dataset using Matplotlib and Seaborn
- Charts include bar charts, line charts, pie charts, histograms and box plots
- Each chart has a title, labels and a short finding

### Task 5 — Insights
- Documented 4–5 key insights per dataset
- Each insight is supported by the analysis and references the relevant visualization

---

## Key Findings

### Netflix
- Movies make up ~70% of the catalogue — not TV shows
- Content additions peaked between 2017 and 2020
- The US dominates production. India is second
- International Movies is the top genre tag — reflects Netflix's global push
- TV-MA dominates ratings — the platform skews toward mature audiences

### E-Commerce
- The UK accounts for the overwhelming majority of revenue
- Median transaction value is £9.36 — high volume, low value business
- Revenue peaks sharply in November — driven by Christmas gift shopping
- A small set of low-cost decorative products drives most of the sales volume
- Median order values are similar across the top 10 countries

---

## Tools Used

- Python — Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

---

## About

**Elice Bassey** — Data Analyst & Analytics Engineer
AnalystLab Africa Internship | Batch B | June–August 2026
GitHub: [github.com/Elice99](https://github.com/Elice99)
