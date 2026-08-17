# 🛍️ Online Retail Analytics — Sales, Customer & Product Intelligence

**An end-to-end data analytics project**: SQL + Python analysis, RFM customer
segmentation, and a fully interactive dashboard — built on 527K+ real e-commerce
transactions from a UK-based online retailer.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-DuckDB-FFF000?logo=duckdb&logoColor=black)
![Pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-interactive%20viz-3F4F75?logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)

---

## 📌 Overview

This project analyzes twelve months (Dec 2010 – Dec 2011) of transaction-level data
from a UK online gift & homeware retailer — **527,387 line items**, **4,339 customers**,
**38 countries**. It answers the questions a retail analytics stakeholder would actually
ask: where is revenue coming from, which products and markets matter, when do customers
buy, and which customers are worth investing in.

The full analytical workflow is here — from raw data validation to SQL aggregation,
RFM customer segmentation, and a polished interactive dashboard — packaged the way a
real deliverable to a business stakeholder would be.

## 🖥️ Live Dashboard Preview

<img src="assets/dashboard_preview.png" alt="Interactive dashboard preview" width="100%">

*Fully interactive, self-contained HTML dashboard (Plotly) — filter by country, hover
for exact figures, no server required. [Open it here](dashboard/dashboard.html).*

## 🔑 Key Insights

| Metric | Value |
|---|---|
| Total revenue (sales) | **£10,631,048.74** |
| Total orders (invoices) | 20,725 |
| Unique customers | 4,339 |
| Countries served | 38 |
| Average order value | £512.96 |
| UK revenue share | ~84.6% |
| Repeat purchase rate | 65.6% |
| Peak sales month | November 2011 (£1.50M) |
| No-trade day | Saturday (storefront closed) |

**Customer segmentation (RFM):** the top **970 customers ("Champions", ~22% of the
base) generate £5.78M — over half of total revenue** — a textbook Pareto pattern that
directly shapes the loyalty and win-back recommendations in the report.

| Segment | Customers | Revenue | Avg. Value |
|---|---|---|---|
| Champions | 970 | £5,782,154.50 | £5,960.98 |
| Loyal Customers | 1,021 | £1,514,725.87 | £1,483.57 |
| Needs Attention | 696 | £754,217.02 | £1,083.65 |
| At Risk | 248 | £465,235.28 | £1,875.95 |
| Lost | 866 | £200,633.65 | £231.68 |
| New Customers | 285 | £105,410.13 | £369.86 |
| Promising | 253 | £64,832.44 | £256.25 |

## 🧠 What This Project Demonstrates

- **SQL analysis** — revenue aggregation, ranking, and RFM logic written and executed
  as real SQL queries (DuckDB) against the dataset.
- **Python / pandas** — data quality validation, feature engineering, quantile-based
  RFM scoring, and matplotlib visualization.
- **Customer segmentation** — a practical RFM model translated into specific,
  numbered business recommendations, not just a chart.
- **Dashboard design** — a hand-built, distinctively themed interactive dashboard
  (Plotly + custom HTML/CSS) rather than a generic default template.
- **Business communication** — findings written up as an executive-ready Word report
  with figures, tables, and a methodology section.

## 📁 Repository Structure

```
├── notebook/
│   ├── Online_Retail_Analysis.ipynb   # Full SQL + Python analysis, fully executed
│   └── Online_Retail_Clean.csv        # Source dataset
├── dashboard/
│   └── dashboard.html                 # Self-contained interactive dashboard (Plotly)
├── report/
│   └── Online_Retail_Analysis_Report.docx  # Executive report (10 pages)
├── charts/                            # Standalone PNG exports of every chart
├── assets/
│   └── dashboard_preview.png          # Dashboard screenshot for this README
└── README.md
```

## ▶️ How to Run

**Notebook** — open `notebook/Online_Retail_Analysis.ipynb` in Jupyter Lab, Jupyter
Notebook, or VS Code with the Jupyter extension, then *Run All* to reproduce every
number and chart from the raw CSV.

```bash
pip install pandas duckdb matplotlib jupyter
jupyter notebook notebook/Online_Retail_Analysis.ipynb
```

**Dashboard** — just open `dashboard/dashboard.html` in any browser. It's a single
file with the charting library embedded, so it works fully offline.

**Report** — open `report/Online_Retail_Analysis_Report.docx` in Word or any
compatible editor.

## 🗒️ Data Notes

- `CustomerID` is missing for ~25.5% of rows (guest/unlinked transactions) — included
  in revenue totals but excluded from customer-level RFM analysis.
- `Return` rows have `UnitPrice`/`Revenue` zeroed out in this pre-cleaned dataset —
  returns are tracked for volume, not netted against revenue.
- No duplicate rows were found in the source file.

## 💡 Recommendations Summary

1. Protect and grow **Champions** with loyalty perks and dedicated support.
2. Launch a targeted **win-back campaign for At-Risk customers** before they churn to Lost.
3. Plan inventory, staffing, and marketing spend around the **Sep–Nov seasonal ramp**.
4. Invest deliberately in **second-tier EU markets** (Netherlands, Ireland, Germany, France) to diversify away from ~85% UK concentration.
5. Build a **post-purchase email sequence** to convert one-time buyers (~35% of customers) into repeat customers.

*Full detail, charts, and methodology in the [Word report](report/Online_Retail_Analysis_Report.docx).*

---

> **Note on Power BI:** this project doesn't include a native `.pbix` file, since Power
> BI Desktop isn't available in the environment used to build it. The interactive HTML
> dashboard above is a fully working substitute, and every aggregated table used to
> build it is in the notebook and ready to drop into Power BI's data model.

**Tools used:** Python (pandas, matplotlib, DuckDB) · SQL · Jupyter · Plotly · HTML/CSS/JS
