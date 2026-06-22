# Customer Segmentation & Lifetime Value Analysis
*An e-commerce business case — turning a raw transaction log into a customer strategy.*

## Overview
Most retailers spend their marketing and retention budget as if every customer were equally valuable. They aren't. This project analyzes real e-commerce transactions to identify which customers actually drive revenue, quantify what each segment is worth, and recommend where the business should focus its marketing and retention spend to protect and grow revenue.

It's a business question answered with data: **analyze → quantify → recommend.**

## Business Questions
1. Who are the most valuable customers, and what share of revenue do they represent?
2. How recently, how often, and how much does each customer buy (RFM)?
3. What is each customer worth over time (lifetime value)?
4. Which segments are growing vs. at risk — and where should marketing and retention budget go?

## Dataset
**Online Retail II** — a real transaction log from a UK-based online retailer (customer IDs, invoice dates, products, quantities, prices), available from the **UCI Machine Learning Repository** (also mirrored on Kaggle). It's the standard dataset for customer-analytics work and clean enough to start without a heavy wrangling slog.

> Note: the raw data file is **not** stored in this repo (it's large and licensed). Download it from the source above and place it in `/data`.

## Approach
**Phase 1 — Customer value segmentation (RFM).** Compute each customer's Recency, Frequency, and Monetary value in SQL, then rank customers into value tiers (e.g., Champions, Loyal, At-Risk, Lost) using window functions.

**Phase 2 — Lifetime value (CLV).** Estimate each segment's value over time using a simple, transparent calculation (average order value × purchase frequency × expected lifespan).

**Phase 3 — Retention & cohort analysis.** Group customers by their first-purchase month and track how each cohort retains over time, to see where and when customers drop off.

**Phase 4 — Recommendation.** Translate the segments into a prioritized, quantified action plan: where to spend, who to protect, who to win back.

## Skills & Tools Demonstrated
- **SQL** — aggregations, date functions, CTEs, window functions (`NTILE`, `RANK`)
- **Python** — pandas (data manipulation), matplotlib / seaborn (visualization)
- **Analytics** — RFM segmentation, customer lifetime value, cohort & retention analysis
- **Business** — translating analysis into a clear, quantified recommendation

## Repository Structure
```
customer-segmentation-clv-analysis/
├── README.md            <- this file
├── data/                <- place the downloaded dataset here (not committed)
├── sql/
│   └── rfm_analysis.sql <- the SQL queries
└── notebooks/
    └── analysis.ipynb   <- Python analysis + charts
```

## Key Findings
*To be added as the analysis progresses — the headline numbers and the most important segment insights, with a chart or two.*

## Recommendations
*To be added — the 2–3 prioritized actions the business should take, tied to the segments and their value.*
