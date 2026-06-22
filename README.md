# Customer Value Engine

*A reusable tool that turns raw transaction data into customer value tiers and lifetime-value estimates.*

> **Status:** in active development — core analysis first, then the reusable engine, then an interactive app. See the [Roadmap](#roadmap).

## What it does
Point it at a customer transaction log — `customer_id`, `purchase_date`, `amount` — and for every customer it returns:
- their **RFM profile** (Recency, Frequency, Monetary),
- a **value segment** — High / Mid / Low, and
- an estimated **lifetime value (LTV)**.

The goal: a business can run it on their own data and immediately see who their most valuable customers are, who's slipping away, and where to focus retention and marketing spend.

## Why it exists
Most companies spend marketing and retention budget as if every customer were equally valuable. They aren't. This engine quantifies customer value and segments the base so spend can be prioritized — protect the high-value customers, win back the at-risk ones, and stop overspending on the rest.

## How it works
A transparent **RFM → CLV** method:
1. Compute Recency, Frequency, and Monetary value per customer from raw transactions.
2. Rank and tier customers into High / Mid / Low value segments.
3. Estimate each customer's LTV from their purchase behavior.
4. Return a labeled table plus charts showing where value concentrates.

## Configurable
The method is fixed; the parameters aren't:
- **Tiers / cutoffs** — default 3 (High / Mid / Low)
- **CLV assumptions** — profit margin, expected customer lifespan
- **Column mapping** — so it runs on differently-structured datasets

## Tech stack
| Layer | Tools |
|---|---|
| Data & RFM logic | SQL (DuckDB) — aggregations, window functions |
| Analysis & value model | Python, pandas |
| Visualization | matplotlib, seaborn |
| App | Streamlit — upload a CSV, see segments + LTV |

## Roadmap
- [x] Project scope & design
- [ ] **Core analysis** — RFM + CLV on a real dataset (Online Retail II)
- [ ] **Engine** — refactor the logic into a reusable function
- [ ] **App** — Streamlit interface that runs on any uploaded CSV
- [ ] **Optional** — data-driven segments (k-means) + a suggested action per segment

## Dataset
Validated on **Online Retail II** (UCI Machine Learning Repository) — a real UK e-commerce transaction log. The raw data file isn't committed; download it and place it in `/data`.

## Repository structure
```
customer-value-engine/
├── README.md
├── data/                 <- dataset (download separately, not committed)
├── sql/
│   └── rfm_analysis.sql
├── notebooks/
│   └── analysis.ipynb
└── app/
    └── streamlit_app.py  <- added in the app phase
```

## Live demo
*Coming soon.*

## Results
*Headline numbers, segment insights, and screenshots — added as the analysis is completed.*
