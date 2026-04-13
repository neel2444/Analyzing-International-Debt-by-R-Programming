# 🌍 Analyzing International Debt by R Programming
> **124 Countries · 25 Indicators · 2,357 Records · $3.08 Trillion Total Debt**  
> *World Bank International Debt Statistics — R + Databricks + Excel*

---

## 📌 Project Overview

This project explores **$3.08 trillion in external debt** across 124 
developing countries using R (run on **Databricks**), ggplot2, and 
statistical hypothesis testing. The goal was to answer:

1. **Which countries carry the most external debt?**
2. **What type of debt instrument dominates globally?**
3. **Is China's per-indicator debt statistically different from Brazil's?**

**Key finding:** Despite China leading in total debt ($285.8B), its 
per-indicator debt is statistically **identical** to Brazil's (p = 0.97). 
Total dominance is driven by the number of indicators reported — not 
the size of individual debt records.

---

<img width="855" height="734" alt="Screenshot 2026-04-13 194851" src="https://github.com/user-attachments/assets/1b39a856-507d-4f91-a490-a00170cc82b0" />


## 📁 Repository Contents

| File | Description |
|------|-------------|
| `international_debt.csv` | Raw World Bank dataset — 2,357 records |
| `international_debt_analysis.R` | Full R analysis script — 8 graphs + 6 tests |
| `International_Debt_Dashboard.xlsx` | Excel dashboard — 5 sheets |
| `Rplot.pdf` | Exported R visualisation output |

---

## 🗃️ Dataset

| Field | Description |
|-------|-------------|
| `country_name` | Country full name (124 unique) |
| `country_code` | ISO 3-letter code |
| `indicator_name` | Full debt indicator description (25 unique) |
| `indicator_code` | World Bank code (e.g. DT.AMT.DLXF.CD) |
| `debt` | Debt amount in current USD |

**Indicator categories extracted:**
- **AMT** — Principal repayments (58% of total debt, $1.79T)
- **INT** — Interest payments (17%, $515B)
- **DIS** — Disbursements (25%, $776B)

---

## ☁️ Databricks Setup

This analysis was run on **Databricks** using the R kernel:

```r
# Install packages in Databricks notebook
install.packages(c("ggplot2","dplyr","tidyr","scales",
                   "corrplot","ggrepel","patchwork","car"))

# Read CSV from DBFS
df <- read.csv("/dbfs/FileStore/international_debt.csv",
               stringsAsFactors = FALSE)
```

Running R on Databricks allows distributed data processing and 
reproducible notebook-based workflows suitable for large-scale 
financial datasets.

---

## 📊 R Visualisations — 8 Graphs

```r
# Sample: Horizontal bar chart — Top 10 Countries
ggplot(top10, aes(x = reorder(country_name, total_debt),
                  y = total_debt, fill = total_debt)) +
  geom_col(width = 0.72) +
  coord_flip() +
  scale_fill_gradient(low = "#14B8A6", high = "#0D4F4A") +
  labs(title = "Top 10 Countries by External Debt") +
  theme_minimal()
```

| Graph | Type | Key Insight |
|-------|------|-------------|
| 1 | Horizontal bar | Top 10 countries by total debt |
| 2 | Log-scale histogram | Extreme right skew — mean 12× median |
| 3 | Box plot | AMT indicators carry the largest values |
| 4 | Scatter + LOESS | Power-law decay in country rank vs debt |
| 5 | Correlation heatmap | All 25 indicators highly inter-correlated |
| 6 | Faceted bar | Top 5 countries broken down by AMT/INT/DIS |
| 7 | ANOVA diagnostic | Residual plots — assumption checking |
| 8 | Patchwork dashboard | Graphs 1–4 combined in one output |

---

<img width="834" height="726" alt="Screenshot 2026-04-13 194859" src="https://github.com/user-attachments/assets/4b4a102c-2337-4195-9beb-9bd466ac8597" />

<img width="867" height="724" alt="Screenshot 2026-04-13 194912" src="https://github.com/user-attachments/assets/7ba4bb2a-24ee-489b-bf90-2a8bce655adf" />

<img width="841" height="729" alt="Screenshot 2026-04-13 194922" src="https://github.com/user-attachments/assets/249c5fe3-04d3-406a-81f4-f013aab3fcff" />

<img width="854" height="694" alt="Screenshot 2026-04-13 194930" src="https://github.com/user-attachments/assets/8bf331ca-052f-441f-b73d-6ed702214845" />

<img width="851" height="704" alt="Screenshot 2026-04-13 194937" src="https://github.com/user-attachments/assets/8abe3fcd-0c5e-4954-b2f0-a96b79f074b1" />

<img width="860" height="727" alt="Screenshot 2026-04-13 194944" src="https://github.com/user-attachments/assets/9b2ccd1f-8fb4-4ec4-8d8e-be016941bbe0" />

<img width="861" height="700" alt="Screenshot 2026-04-13 194951" src="https://github.com/user-attachments/assets/17c9e838-62b0-47c4-8adf-99b109c6ab0e" />


## 📊 Excel Dashboard — 5 Sheets

| Sheet | Contents |
|-------|----------|
| 📊 Dashboard | KPI cards, top 10 countries, top indicators, summary stats |
| 📋 Raw Data | All 2,357 records formatted and styled |
| 🧪 Statistical Tests | All 6 tests with Type I/II framework |
| 📈 Charts Data | Bar + pie charts with live data references |
| 💻 R Code Guide | Every R formula colour-coded by section |

---

## 🧪 Statistical Testing Results

| Test | H₀ | Statistic | p-value | Decision |
|------|----|-----------|---------|----------|
| One-Sample T-Test | Mean debt = $0 | t = 12.14 | < 0.001 | ✅ REJECT H₀ |
| T-Test: China vs Brazil | μ_China = μ_Brazil | t = 0.034 | 0.973 | ❌ FAIL TO REJECT |
| Z-Test: China vs Brazil | Large-sample approx | Z = 0.034 | 0.973 | ❌ FAIL TO REJECT |
| One-Way ANOVA (Top 5) | All country means equal | F = 0.175 | 0.951 | ❌ FAIL TO REJECT |
| Two-Way ANOVA (AMT/INT/DIS) | Indicator type means equal | F = 1.84 | 0.159 | ❌ FAIL TO REJECT |
| T-Test: High vs Low Indicators | Group means equal | t = 6.57 | < 0.001 | ✅ REJECT H₀ |

**Error Framework:** α = 0.05 (Type I) · β = 0.20 (Type II) · Power = 0.80

---

## 💡 Key Insights

| # | Insight |
|---|---------|
| 1 | 🏆 **China leads in total** — $285.8B, but statistically equal to Brazil per indicator |
| 2 | 📉 **Massive right skew** — Mean ($1.31B) is 12× the median ($107M) |
| 3 | 🔬 **Per-record parity** — T-test (p=0.97) proves total dominance = more indicators, not bigger ones |
| 4 | 💰 **Principal repayment dominates** — AMT accounts for 58% of all debt ($1.79T) |
| 5 | ⭐ **AMT indicators are significantly larger** — High vs Low T-test p < 0.001 |
| 6 | 🌏 **Near-universal coverage** — 15 of 25 indicators cover all 124 countries |

---

## 🛠️ Tools & Skills


- **R:** ggplot2, dplyr, tidyr, scales, car, corrplot, ggrepel, patchwork
- **Platform:** Databricks (R kernel, DBFS file access)
- **Excel:** 5-sheet dashboard, KPIs, charts, R code reference sheet
- **Statistics:** T-test, Z-test, One-Way ANOVA, Two-Way ANOVA,
  Type I & II error framework
- **EDA:** Log transformation, skewness, outlier analysis, indicator
  categorisation

---

## 👤 Author
**neel2444** · [GitHub](https://github.com/neel2444)
