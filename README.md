# Global Economic Recovery Post-COVID-19

Analyzes GDP recovery patterns across 217 countries using World Bank data (2019–2025), comparing actual GDP trajectories against pre-pandemic forecasts to identify which income groups and regions were hit hardest and recovered fastest.

---

## Research Questions

1. How did COVID-19 affect GDP across different income groups and regions?
2. Which countries recovered faster or slower than pre-pandemic forecasts?
3. What structural patterns characterize post-COVID economic trajectories?

---

## Dataset

| File | Description |
|---|---|
| `data/gdp_data.csv` | Country-year panel: actual GDP, forecasted GDP, and gap metrics (2019–2025) |
| `data/country_classifications.xlsx` | World Bank country metadata: income group and regional classification |

**Key variables:**

| Variable | Description |
|---|---|
| `iso3c` | ISO 3-letter country code |
| `year` | Year of observation |
| `gdp` | Actual GDP index (2019 = 100) |
| `gdp_forc20` | Pre-pandemic GDP forecast (2020 baseline) |
| `gap_dollars` | Absolute gap: actual minus forecast (USD) |
| `gap_relative` | Relative gap (%) |

Coverage: **217 countries and territories**, 2019–2025

---

## Methods

### Data Cleaning
- Filled missing values using **per-year medians** to limit outlier distortion
- Verified internal consistency of `gap_dollars` and `gap_relative` by recalculating from source variables
- Merged World Bank income group and region classifications from supplementary data

### Data Structures
Two structures were implemented to support efficient analysis at scale:

**Hash Table** (`defaultdict`)
- Maps country codes to their full time-series records
- Enables O(1) lookups for country-specific queries

**Balanced BST** (Python `bisect` module)
- Stores `gap_dollars` values in sorted order
- Supports O(log n) range queries — e.g., "which countries had gaps between $0 and $1B?"

### Analysis
- Aggregated average GDP gaps by income group and region
- Ranked countries by average post-2019 `gap_relative` to identify fastest and slowest recoveries
- Visualized patterns across time, income, and geography

---

## Key Findings

**Income Group Patterns**
- High-income countries had the largest **absolute** gaps in dollar terms, reflecting their larger economic base
- Low- and lower-middle-income countries showed more severe **relative** gaps (%), indicating greater structural vulnerability

**Regional Patterns**
- **South Asia** and **East Asia & Pacific** had the deepest relative GDP gaps
- **Europe & Central Asia** and **North America** had comparatively shallower relative losses

**Recovery Outliers**

| Country | Avg Recovery Rate | Region | Note |
|---|---|---|---|
| Macao (MAC) | −39.1% | East Asia & Pacific | Fastest — tourism rebound |
| Turkmenistan (TKM) | −28.3% | Europe & Central Asia | Fast |
| Ireland (IRL) | +20.3% | Europe & Central Asia | Slowest — structural shifts |
| Timor-Leste (TLS) | +22.4% | East Asia & Pacific | Slowest |

*Negative recovery rate = outperformed forecast (better than expected)*
*Positive recovery rate = underperformed forecast (worse than expected)*

---

## Output

`outputs/gdp_gap_analysis.png` — four-panel figure:
- Average relative and absolute GDP gap by income group
- Average relative gap by region
- Global average gap trend over time (2019–2025)

---

## Project Structure

```
global-economic-recovery-covid19/
├── data/
│   ├── gdp_data.csv
│   └── country_classifications.xlsx
├── outputs/
│   └── gdp_gap_analysis.png
├── global_economic_recovery_covid19.ipynb
├── requirements.txt
└── README.md
```

---

## Requirements

```
pandas
numpy
matplotlib
openpyxl
```

Install with:
```bash
pip install -r requirements.txt
```

Run:
```bash
python analysis.py
```

---

## Context

This project was completed as part of DATA 219 (Data Structures and Algorithms) at Washington State University. It examines COVID-19's economic impact in alignment with **SDG Goal 8** (Decent Work and Economic Growth), using a combination of data engineering and algorithmic analysis to support evidence-based policy insights.

---

## Author

**Seohyeon Yoon**
B.S. Data Analytics (Economics Minor), Washington State University
[LinkedIn](https://www.linkedin.com/in/seohyeon-yoon-dataanalytics)
