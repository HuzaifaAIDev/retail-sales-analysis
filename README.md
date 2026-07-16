# 🛒 Retail Sales Performance Analysis

### Data Cleaning • Exploratory Data Analysis • Category, Regional & Seasonal Performance

<p align="center">
  <img src="images/monthly_sales_trend.png" width="650" alt="Monthly Sales and Profit Trend">
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white">
  <img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green.svg">
  <img alt="Status" src="https://img.shields.io/badge/Status-Completed-brightgreen">
  <img alt="PRs" src="https://img.shields.io/badge/PRs-Welcome-blue">
</p>

---

## 📖 Table of Contents

- [Project Description](#-project-description)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Dataset Overview](#-dataset-overview)
- [Key Features](#-key-features)
- [Workflow](#-workflow)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [How to Run](#-how-to-run)
- [Notebook Walkthrough](#-notebook-walkthrough)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Future Improvements](#-future-improvements)
- [Screenshots](#-screenshots)
- [Results Summary](#-results-summary)
- [Conclusion](#-conclusion)
- [License](#-license)
- [Author](#-author)

---

## 📝 Project Description

This project analyzes one year (2023) of daily retail transaction data spanning **5 product
categories** and **4 sales regions**, to determine which categories and regions drive revenue
and profit, how demand shifts across the calendar year, and what actions a retail business
should take as a result. It demonstrates a full analytical workflow — from a raw, imperfect
CSV export through cleaning, statistical validation, and business-ready reporting — using a
clean, professionally documented Jupyter Notebook.

---

## 💼 Business Problem

Retail businesses must decide where to invest limited inventory budget, marketing spend, and
staffing hours across product categories and regions. Decisions made without reliable data lead
to over-stocked low-margin categories, under-served high-demand regions, and staffing plans
that don't match actual demand patterns. This project builds the clean, validated performance
view a retail analytics team needs before making those calls.

---

## 🎯 Project Objectives

- Audit and clean a raw daily sales export, including a hidden data-quality issue (invalid
  text placeholders stored in categorical columns).
- Quantify total and average sales, profit, and quantity for the year.
- Compare performance across product categories, using both revenue **and** profit margin.
- Compare performance across the four sales regions.
- Identify monthly/seasonal and day-of-week demand patterns.
- Quantify the relationship between sales, quantity, and profit.
- Translate every finding into concrete business recommendations.

---

## 📊 Dataset Overview

| Property | Value |
|---|---|
| **File** | `retail_sales.csv` |
| **Rows** | 1,825 daily category-level records (365 days × 5 categories) |
| **Columns** | 6 |
| **Reporting Period** | January 1, 2023 – December 31, 2023 |
| **Categories** | Electronics, Clothing, Home Goods, Sports, Books |
| **Regions** | North, East, South, West |

### Column Dictionary

| Column | Type | Description |
|---|---|---|
| `Date` | date | Transaction date |
| `Category` | text | Product category |
| `Sales` | float | Revenue generated ($) |
| `Quantity` | float | Units sold |
| `Profit` | float | Profit generated ($) |
| `Region` | text | Sales region |

> ℹ️ The raw export contains two data-quality issues by design: standard missing values in
> `Sales`/`Quantity`, and invalid text placeholders (`"Null"`, `"NaN"`, `"NaN?"`, `"Nan"`)
> stored as literal strings in `Category`/`Region`. Both are identified and cleaned
> transparently in the notebook — see [Notebook Walkthrough](#-notebook-walkthrough).

---

## ✨ Key Features

- 🧹 **Two-layer data cleaning** — handles both standard missing values and hidden invalid
  text tokens in categorical fields.
- 📈 **Full correlation analysis** between Sales, Quantity, and Profit.
- 🏷️ **Category performance analysis** — revenue *and* profit margin, which do not agree on
  a single "best" category.
- 🌍 **Regional performance comparison** across four sales regions.
- 📅 **Seasonal and weekly pattern analysis** — monthly trend and day-of-week comparison.
- 📊 **9 publication-ready visualizations**, all saved automatically to `images/`.
- 📄 **Auto-generated executive summary** (`business_insights.txt`) — a plain-text business
  report anyone on a lending or retail team could read without opening the notebook.
- 🔁 **Fully reproducible** — one notebook, one dataset, minimal dependencies.

---

## 🔄 Workflow

```
Raw CSV Data
     │
     ▼
Step 1 — Load & Inspect (df.info(), df.describe())
     │
     ▼
Step 2 — Data Quality Assessment (standard nulls + hidden invalid text tokens)
     │
     ▼
Step 3 — Data Cleaning (standardize tokens → drop unrecoverable rows → median-impute Quantity)
     │
     ▼
Step 4 — Feature Enrichment (Month, MonthName, Quarter, DayOfWeek)
     │
     ▼
Step 5 — EDA (Sales / Profit / Quantity distributions)
     │
     ▼
Step 6 — Statistical & Correlation Analysis
     │
     ▼
Step 7 — Business Analysis (Category, Region, Monthly, Day-of-Week)
     │
     ▼
Business Insights & Recommendations
     │
     ▼
Automatic Export (CSVs, charts, executive summary)
```

---

## 🛠️ Technologies Used

| Category | Tool |
|---|---|
| Language | Python 3.10+ |
| Environment | Jupyter Notebook |
| Data Manipulation | pandas |
| Numerical Computing | numpy |
| Visualization | matplotlib, seaborn |
| Version Control | Git & GitHub |

---

## 📁 Project Structure

```
Retail-Sales-Analysis/
│
├── data/
│   └── retail_sales.csv                     # Raw dataset (1,825 daily records)
│
├── notebook/
│   └── Retail_Sales_Analysis.ipynb          # Main analysis notebook
│
├── images/
│   ├── sales_distribution.png
│   ├── profit_distribution.png
│   ├── quantity_distribution.png
│   ├── correlation_heatmap.png
│   ├── category_performance.png
│   ├── profit_margin_by_category.png
│   ├── regional_sales_distribution.png
│   ├── monthly_sales_trend.png
│   └── day_of_week_performance.png
│
├── outputs/
│   ├── cleaned_dataset.csv
│   ├── summary_statistics.csv
│   ├── category_performance.csv
│   ├── regional_performance.csv
│   ├── monthly_sales.csv
│   ├── day_of_week_performance.csv
│   └── business_insights.txt                # Auto-generated executive summary
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Retail-Sales-Analysis.git
cd Retail-Sales-Analysis

# 2. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## ▶️ How to Run

```bash
jupyter notebook notebook/Retail_Sales_Analysis.ipynb
```

Run all cells (`Kernel → Restart & Run All`). The notebook reads `data/retail_sales.csv` and
automatically regenerates every chart in `images/`, every processed dataset in `outputs/`, and
the plain-text executive summary — no manual steps required.

---

## 📓 Notebook Walkthrough

### Data Cleaning
The raw export contains two distinct issues:
1. **Standard missing values** — 2 missing `Sales`, 5 missing `Quantity`.
2. **A hidden issue** — `Category` and `Region` contain invalid text placeholders
   (`"Null"`, `"NaN"`, `"NaN?"`, `"Nan"`) stored as literal strings, not true nulls, which
   `isnull()` alone does not catch.

Cleaning approach: text tokens are standardized to true `NaN`, rows with unrecoverable
`Category`/`Region`/`Sales` values are dropped (0.7% and 0.1% of records respectively — a
category or a revenue figure cannot be safely guessed), and the small number of missing
`Quantity` values are median-imputed. **Only 0.8% of records were removed overall.**

### Business Analysis
Category, regional, monthly, and day-of-week breakdowns are computed with `groupby`
aggregation, including a profit-margin calculation (`Profit / Sales`) that reveals the
top-revenue category is *not* the top-margin category.

### Reproducibility
A manifest cell at the end of the notebook verifies that every output file and image expected
by this README actually exists on disk after running the notebook.

---

## 💡 Key Insights

1. **Revenue leader ≠ margin leader.** Books drives the most total sales ($370,972), but
   Sports converts sales into profit most efficiently (26.1% margin vs. Books' 24.9%).
2. **The five categories are closely matched in scale** — the gap between the highest and
   lowest revenue category is only ~7.6%, indicating a genuinely diversified product mix.
3. **East region is the clear regional laggard**, trailing the top region (West) by ~17% in
   total sales.
4. **Demand is seasonal, not weekly.** Sales peak in July and again in November/December, with
   a January/February trough — while day-of-week variation is under 5%.
5. **Sales volume does not predict revenue** (Quantity–Sales correlation ≈ 0.06) — price point
   and category mix drive revenue, not units moved.
6. **Overall profitability is healthy and consistent** — a 25.3% blended profit margin, with
   no category falling below ~24.7%.

---

## 📌 Business Recommendations

- **Rebalance marketing investment toward margin, not just revenue** — favor Sports and
  Clothing, the two highest-margin categories.
- **Investigate the East region's underperformance** — a focused pricing/assortment/
  competitive review is warranted.
- **Align inventory and staffing with the confirmed seasonal pattern** — build up ahead of
  July and Q4, use Q1 as the clearance window.
- **Do not over-invest in day-of-week staffing variation** — redirect that effort toward the
  much larger seasonal swings.
- **Protect the Electronics category's margin** — at 24.7%, it's the thinnest of the five.

---

## 🚀 Future Improvements

| Improvement | Description |
|---|---|
| **Sales Forecasting Model** | Time-series forecasting (Prophet/SARIMA) on the monthly trend. |
| **Category × Region Interaction Analysis** | Break down category performance within each region. |
| **Streamlit Dashboard** | Interactive self-service reporting for category/regional managers. |
| **Automated Monthly Reporting Pipeline** | Schedule this notebook to refresh `business_insights.txt` automatically. |
| **Price Elasticity Analysis** | Test whether margin differences stem from pricing or cost structure. |
| **CI/CD Validation** | GitHub Actions to execute the notebook on every push. |
| **Data Warehouse Integration** | Replace the static CSV with a live warehouse connection. |

---

## 🖼️ Screenshots

| # | File | Description |
|---|---|---|
| 1 | `sales_distribution.png` | Distribution of daily category sales |
| 2 | `profit_distribution.png` | Distribution of daily category profit |
| 3 | `quantity_distribution.png` | Distribution of daily units sold |
| 4 | `correlation_heatmap.png` | Correlation matrix — Sales, Quantity, Profit |
| 5 | `category_performance.png` | Total sales by product category |
| 6 | `profit_margin_by_category.png` | Profit margin (%) by product category |
| 7 | `regional_sales_distribution.png` | Sales distribution by region |
| 8 | `monthly_sales_trend.png` | Monthly sales & profit trend across 2023 |
| 9 | `day_of_week_performance.png` | Average sales by day of week |

---

## 📈 Results Summary

| Metric | Value |
|---|---|
| Records analyzed (post-cleaning) | 1,810 of 1,825 (99.2%) |
| Total annual sales | $1,774,525.37 |
| Total annual profit | $449,303.67 |
| Overall profit margin | 25.32% |
| Top category by sales | Books ($370,971.87) |
| Top category by margin | Sports (26.13%) |
| Strongest region | West ($469,407.52) |
| Weakest region | East ($391,774.03) |
| Peak sales month | July |
| Lowest sales month | February |

---

## ✅ Conclusion

This project demonstrates a complete, professional retail analytics workflow — cleaning a
realistically imperfect dataset (including a hidden text-token data-quality issue), validating
statistical relationships, and producing category, regional, and seasonal performance views
that directly inform merchandising, regional management, and operational planning decisions.
The result is a reproducible reporting pipeline, not just a one-off analysis.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## 👤 Author

**[HAFIZ MUHAMMADH HUZAIFA]**
Aspiring Data Scientist / Data Analyst

- 🔗 GitHub: [github.com/HuzaifaAIDev](https://github.com/HuzaifaAIDev)
- 📧 Contact: muhammadhuzaifawd1st@gmail.com.com

---

<p align="center"><i>⭐ If you found this project useful, consider starring the repository!</i></p>
