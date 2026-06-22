# FMCG Sales Performance Intelligence
 
An end-to-end data analytics project analysing 98,000 FMCG transactions across 8 Indian cities to diagnose revenue underperformance and deliver actionable business recommendations to the National Sales Head and CFO.
 
---
 
## Business Problem
 
An Indian FMCG company selling packaged goods across 8 cities is underperforming on quarterly revenue targets. The National Sales Head needs answers to five questions before the board meeting:
 
- Which cities are underperforming and by how much?
- Which product categories drive the most revenue vs most margin?
- Which sales representatives are consistently underperforming?
- Is the revenue problem seasonal or structural?
- What will revenue look like next quarter if nothing changes?
---
 
## Stakeholders
 
| Stakeholder | What they need |
|---|---|
| National Sales Head | City performance breakdown, sales rep scorecard |
| CFO | Revenue forecast, variance explanation for board |
| Regional Sales Managers | Team performance ranked and actioned |
 
---
 
## Dataset
 
**Source:** Retail FMCG Sales Dataset 2024 — Kaggle  
**Link:** https://www.kaggle.com/datasets/arannayavadebnath/retail-fmcg-sales-dataset-2024
 
| Property | Detail |
|---|---|
| Raw rows | 100,000 transactions |
| After cleaning | 98,000 transactions |
| Cities | 8 (Kolkata, Delhi, Hyderabad, Chennai, Mumbai, Pune, Ahmedabad, Bengaluru) |
| Categories | 8 (Fruits, Snacks, Beverages, Dairy, Grocery, Home Care, Personal Care, Vegetables) |
| Brands | 8 (ITC, HUL, Nestle, Britannia, Amul, Tata, PepsiCo, Parle) |
| Date range | January 2024 — December 2024 |
| Columns | 21 raw → 37 after feature engineering |
 
A 1,000-row sample of the cleaned dataset is included in the `data/` folder.  
Full dataset available at the Kaggle link above.
 
---
 
## Project Structure
 
```
fmcg-sales-intelligence/
│
├── data/
│   └── fmcg_sample.csv              ← 1,000 row sample of cleaned data
│
├── notebooks/
│   ├── phase1_cleaning.ipynb
│   ├── phase2_sql.ipynb
│   ├── phase3_eda.ipynb
│   ├── phase4_forecasting.ipynb
│   └── phase4_excel.ipynb
│
├── outputs/
│   ├── FMCG_Sales_MIS_Report.xlsx   ← Automated Excel MIS report
│   ├── city_revenue_forecast.csv
│   └── sql_*.csv                    ← SQL query results
│
├── dashboard/
│   └── FMCG_sales_performance_dashboard.pbix
│
├── charts/
│   └── *.png                        ← EDA and forecasting charts
│
└── README.md
```
 
---
 
## Tools and Technologies
 
| Tool | Purpose |
|---|---|
| Python (Pandas, NumPy) | Data cleaning, feature engineering |
| Python (Matplotlib, Seaborn) | Exploratory data analysis, charts |
| Python (SciPy) | Statistical testing — ANOVA, T-Test, Correlation |
| Python (Scikit-learn) | Linear regression forecasting model |
| Python (openpyxl) | Automated Excel MIS report generation |
| MySQL + SQLAlchemy | ETL pipeline, business SQL queries |
| Power BI | 3-page executive dashboard |
 
---
 
## Project Phases
 
### Phase 1 — Data Cleaning and Feature Engineering
- Loaded 100,000 raw FMCG transactions
- Handled 40,081 missing Customer_Age values (filled with median)
- Handled 5,048 missing Customer_Gender values (filled with mode)
- Removed 2,000 extreme outliers using 1st–99th percentile method
- Engineered 16 new features including:
  - Sales Rep assignment per city (seeded, reproducible)
  - Monthly revenue target per city (115% stretch target)
  - Indian season mapping (Monsoon, Summer, Winter, Festive Season)
  - RAG performance flags, margin tiers, age groups, time of day
- Final clean dataset: 98,000 rows, 37 columns
### Phase 2 — ETL Pipeline and SQL Queries
- Loaded cleaned data into MySQL using SQLAlchemy
- Wrote 8 business SQL queries:
| Query | Business Question |
|---|---|
| 1 | Revenue, margin, transactions by city |
| 2 | City vs monthly target gap |
| 3 | Category revenue and margin with RANK() |
| 4 | Sales rep ranking using RANK() OVER PARTITION BY City |
| 5 | Quarterly revenue by city using CTE |
| 6 | Channel performance — Online vs Offline vs Omnichannel |
| 7 | Brand revenue and margin ranking |
| 8 | Seasonal revenue trend by month |
 
### Phase 3 — EDA and Statistical Testing
- Revenue distribution analysis — right skewed, mean ₹388, median ₹313
- City revenue comparison — Kolkata leads (₹48.3L), Bengaluru lowest (₹46.6L)
- Category analysis — Fruits #1 revenue, Snacks #1 margin
- Channel analysis — all three channels within 0.5% of each other
- Loyalty analysis — only 29.7% loyal customers, spend only ₹3 more per transaction
**Statistical Testing Results:**
 
| Test | Result | Business Meaning |
|---|---|---|
| ANOVA — Cities | p = 0.1853 | City differences are normal variation, not structural |
| ANOVA — Categories | p = 0.6288 | Category performance is balanced |
| T-Test — Loyalty | p = 0.1393 | Loyalty programme not driving higher spend |
| Correlation — Revenue vs Margin | r = 0.86 | Margin is the strongest driver of revenue |
 
### Phase 4 — Forecasting
- Built 3-month linear regression forecast for Q1 2025
- Forecast: ₹31.4L–₹31.5L per month — stable but flat trend
- Monthly decline: ₹3,117 per month — stagnation risk
- City-level forecast built for all 8 cities
### Phase 4 — Excel MIS Report
- Automated Excel report built using openpyxl
- 4 sheets: Cover Page, City Performance, Sales Rep Scorecard, Category Performance
- RAG status colour coding on Sales Rep Scorecard:
  - GREEN: Sanjay Desai (Mumbai) — top performer
  - RED: Hardik Patel (Ahmedabad) — needs intervention
  - AMBER: All other 22 representatives
### Phase 4 — Power BI Dashboard
3-page executive dashboard:
 
**Page 1 — National Overview**
Revenue and Margin KPI cards, Revenue by City, Revenue by Category, Channel donut chart, Monthly revenue trend
 
**Page 2 — Regional Drilldown**
City vs Quarter clustered bar, Season performance, Store Format breakdown, Sales Rep table, interactive City slicer
 
**Page 3 — Forecast and Recommendations**
Monthly trend, Loyalty comparison, Brand performance, Age Group analysis, written business recommendations
 
---
 
## Key Business Findings
 
1. **Bengaluru is the lowest revenue city** — ₹46.6L vs Kolkata's ₹48.3L — increase distributor coverage
2. **Snacks has the highest margin** (19.33%) despite ranking 4th in revenue — prioritise marketing budget
3. **Loyalty programme is not effective** — loyal customers spend only ₹3 more per transaction (p=0.14, not significant)
4. **Revenue is stable but flat** — monthly decline of ₹3,117 — growth intervention needed in Q1 2025
5. **ITC is the top brand** — ₹48.9L revenue, 19.41% margin — strongest portfolio performer
6. **Sanjay Desai (Mumbai) is top sales rep** — ₹16.7L revenue — replicate his approach across regions
---
 
## How to Run
 
**Requirements:**
```
pip install pandas numpy matplotlib seaborn scipy scikit-learn sqlalchemy pymysql openpyxl
```
 
**Steps:**
1. Download full dataset from Kaggle link above
2. Run notebooks in order: Phase 1 → Phase 2 → Phase 3 → Phase 4
3. Update MySQL credentials in Phase 2 notebook before running
4. Open `FMCG_sales_performance_dashboard.pbix` in Power BI Desktop
---
 
## Author
 
**Aiswarya K P**  
MSc Data Analytics — National College of Ireland  
MSc Statistics — Pondicherry University  
 
GitHub: https://github.com/Aiswaryakp799  
LinkedIn: https://linkedin.com/in/aiswarya-k-p