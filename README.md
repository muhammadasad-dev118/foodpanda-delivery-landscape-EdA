# Foodpanda Restaurant EDA & Pricing Analysis

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-EDA-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visuals-11557C)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4C72B0)](https://seaborn.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Portfolio_Ready-2E7D32)]()

An end-to-end Exploratory Data Analysis (EDA) project evaluating restaurant supply, customer engagement (votes), ratings, pricing dynamics, and service-flag hygiene on a **170-record Foodpanda extract** (`foodpanda_raw.csv`). Built for reproducibility with a structured Python workflow, visual diagnostics, an executive PDF report, and a slide deck.

---

## Executive Summary

The Foodpanda catalog in this extract is heavily weighted toward high-frequency delivery formats—**Fast Food** accounts for **47.6%** of listings (**81/170**) and **48.5%** of total votes (**1,754**). However, **higher pricing does not translate into higher ratings**: **Cafe** delivers the strongest value-to-rating profile (**4.17/5** at **7,540** average cost for two), whereas **Fine Dining** posts the highest cost (**14,391**) and lowest average rating (**3.64/5**).

> **Critical Data-Hygiene Callout:** Both `Online_Order` (`Yes`: 170/170) and `Book_Table` (`No`: 170/170) exhibit **zero variance** in this extract. Channel-lift and reservation-premium claims are intentionally withheld until upstream multi-class flags are available.

---

## Dataset Profile & Schema Audit

* **Source File:** `foodpanda_raw.csv` (170 rows × 7 columns, 40 unique restaurant/outlet names)
* **Integrity Checks:** 0 missing values, 0 exact duplicate rows; repeat brand entries exist (e.g., outlet-level rows), so aggregations are explicitly scoped to listing level

| Column | Data Type / Role | Observed Profile | Analytical Caveat |
| :--- | :--- | :--- | :--- |
| `Restaurant Name` | Categorical (ID) | 40 unique names across 170 rows | Deduplicate before brand-level KPIs |
| `Online_Order` | Binary flag | `Yes` (170/170) | Zero variance; no offline baseline |
| `Book_Table` | Binary flag | `No` (170/170) | Zero variance; no reservation lift test |
| `Rate` | Numeric (0–5 scale) | Mode `3.3/5` (16 rows) | Lower-rating tail warrants SLA audit |
| `Votes` | Integer | Mean `21.3`, Median `20.0`, Range `8–43` | Tightly clustered top leaderboard |
| `Approx_Cost(For Two People)` | Numeric | Mean `10,420`, Median `9,306`, Range `3,644–35,646` | Right-skewed; currency/unit undocumented |
| `Listed_In(Type)` | Categorical | 4 categories | Uneven sample sizes (`n = 10` to `81`) |

---

## Category Performance Matrix

| Category | Listings | Share | Total Votes | Avg. Rating | Avg. Cost (Two) | Primary Takeaway |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Fast Food** | 81 | 47.6% | 1,754 | 4.03 | 9,813 | Volume & engagement anchor |
| **Casual Dining** | 58 | 34.1% | 1,178 | 3.99 | 11,625 | Core mid-market pillar |
| **Cafe** | 21 | 12.4% | 454 | 4.17 | 7,540 | Best rating-to-cost efficiency |
| **Fine Dining** | 10 | 5.9% | 234 | 3.64 | 14,391 | Highest ticket, widest expectation gap |

---

## Key Analytical Findings

1. **Supply & Engagement Concentration:** Fast Food leads both catalog depth (81 listings) and votes (1,754), while Fine Dining represents under 6% of records.
2. **Fragile Popularity Rankings:** **Tim Hortons**, **Dunkin'**, and **Sushi King** tie at **43 votes**, followed by **Yoshinoya** (41) and **Pho Saigon** (37)—a 6-vote gap across the top five.
3. **Non-Linear Rating–Vote Behavior:** Scatter inspection shows wide vertical dispersion; high vote counts do not guarantee top ratings.
4. **Tail Risk on Ratings:** A modal rating of **3.3/5** (16 listings) signals packaging, transit-time, or listing-mapping friction that averages alone conceal.

---

## Methodology & Notebook Hardening

* **Deterministic Cleaning:** Normalize headers (`str.strip().str.lower()`), rename `approx_cost(for two people)` to `approx_cost`, parse `x/5` strings safely with `pd.to_numeric(..., errors="coerce")`, and guard against double-execution on already-numeric columns.
* **Reproducible Visual Exports:** Save Q2–Q10 figures to `visuals/` at `dpi=200` with explicit captions documenting single-class axes.
* **Line-Ending Hygiene:** Keep notebooks on `LF` via `.gitattributes` (`*.ipynb text eol=lf`) and exclude `.env`, `__pycache__/`, `.ipynb_checkpoints/`, and raw database dumps via `.gitignore`.

---

## Quickstart & Verification

```bash
git clone [https://github.com/muhammadasad-dev118/foodpanda-delivery-landscape-EdA.git](https://github.com/muhammadasad-dev118/foodpanda-delivery-landscape-EdA.git)
cd foodpanda-delivery-landscape-EdA

python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux / WSL:        source .venv/bin/activate

pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace food_panda.ipynb
