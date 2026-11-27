# Kakuma Fresh Mart: Sales Analysis with Python

An end-to-end data analysis of three weeks of retail sales across three branches, from raw, messy point-of-sale data to business findings and recommendations.

**Tools:** Python · Pandas · Jupyter Notebook
**Data:** 2,509 raw sales records, 1–21 October 2026, three branches (Kakuma Town, Lodwar, Kitale), 19 products, 6 categories

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Limitations and Open Questions](#limitations-and-open-questions)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Repository Structure](#repository-structure)

---

## Executive Summary

Kakuma Fresh Mart's net revenue over the period was **KES 949,214**. The analysis shows that sales are not weak at any one branch. Revenue is **concentrated in a few products and in the weekend**, so stock and staffing should follow those.

| # | Finding |
|---|---------|
| 1 | **Kakuma Town earns about 40% of revenue (KES 375,795)** because it sells more (1,000 sales lines vs about 730 elsewhere), not because customers spend more. Its average per line (KES 376) is the lowest of the three branches. |
| 2 | **Five of 19 products bring in 54% of revenue** (Eggs, Cooking oil, Rice, Wheat flour, Detergent). Three categories (Grains, Cooking, Dairy) account for about 72%. |
| 3 | **Returning and new customers spend the same per line** (KES 386 vs 384), and the payment mix is similar in every branch. |
| 4 | **Weekend days earn about 41% more than weekdays** (KES 57,141 vs 40,425 per day), and the lift appears in every branch. |

---

## Business Problem

The store manager needs to know where revenue comes from so that stock and staff can be placed where they matter most. The analysis answers four questions:

1. Which branch brings in the most revenue, and is it because customers spend more or because there are more of them?
2. Which categories and products drive revenue?
3. Do loyalty members spend differently from other shoppers, and how do customers pay?
4. When do we sell the most?

---

## Dataset

| Item | Detail |
|------|--------|
| Source file | `kakuma_fresh_mart_sales.csv` |
| Raw size | 2,509 rows × 9 columns |
| Columns | receipt, date, branch, product, category, qty, price, payment, customer |
| Period | 1–21 October 2026 (three weeks) |
| Clean size | 2,467 rows × 13 columns (4 flag columns added) |

### Data quality issues found

| Issue | Scale |
|-------|-------|
| Duplicate rows | 30 |
| Branch names in inconsistent case | 9 spellings for 3 branches |
| Category names in inconsistent case | 18 spellings for 6 categories |
| Payment labels inconsistent (`mpesa`, `Mpesa`, `M-PESA`) | 128 rows, plus 61 missing |
| Two date formats mixed (`YYYY-MM-DD` and `DD/MM/YYYY`) | 199 rows use slashes |
| Missing quantity | 12 |
| Missing price, plus `TBC` text and zero prices | 44 missing, 4 `TBC`, 5 zero |
| Extreme quantities | 999, 500 and 250 |
| Negative quantities (returns) | present (-1, -2) |
| Missing customer ID | 1,394 |

---

## Methodology

The work is split into three notebooks that follow the standard analysis workflow.

### 1. Explore (`Exploring_Data_with_pandas.ipynb`)
- Inspected shape, columns, data types and sample rows.
- Profiled missing values, duplicates and summary statistics.
- Checked each categorical column for inconsistent labels and the date column for mixed formats.

### 2. Clean (`Cleaning_Data_with_Pandas.ipynb`)
- **Duplicates:** removed 30 exact duplicates (2,509 → 2,479).
- **Labels:** standardised branch (title case), category (lower case) and payment (`M-Pesa`); missing payment set to `Unknown`.
- **Dates:** parsed ISO dates first, then parsed the remaining slash dates as day-first.
- **Types:** converted `price` from text to numeric; `TBC` became missing.
- **Missing quantity:** dropped the 12 rows, since quantity cannot be estimated (2,479 → 2,467).
- **Missing and zero prices:** treated zero as missing and filled with the **median price of the same product**, with an `imputed_price` flag so these rows stay traceable.
- **Flag, don't delete:** added `is_return` (negative quantity), `unusual_qty` (quantity above 100) and `new_customers` (no customer ID).
- Saved `kakuma_fresh_mart_sales_clean.csv`.

### 3. Analyse (`Analysing_Data_with_Pandas.ipynb`)
- Created `revenue = qty × price`.
- Excluded the three unusual quantities from all results (net revenue KES 949,214 over 2,464 sales lines).
- Used `groupby`, `agg`, `pivot_table` and `crosstab` to answer each business question.
- Normalised weekend vs weekday revenue by the **number of days in each group** so the comparison is per day, not in total.

---

## Key Findings

### 1. Branch performance
| Branch | Revenue (KES) | Sales lines | Average per line (KES) |
|--------|--------------:|------------:|-----------------------:|
| Kakuma Town | 375,795 | 1,000 | 376 |
| Lodwar | 287,493 | 727 | 395 |
| Kitale | 285,926 | 737 | 388 |

Kakuma Town leads on volume, not on spend per sale.

### 2. What drives revenue
- **Categories:** Grains 25.2%, Cooking 24.5%, Dairy 22.6%, Household 10.9%, Drinks 10.3%, Produce 6.5%.
- **Products:** Eggs 14.96%, Cooking oil 13.42%, Rice 9.90%, Wheat flour 8.45%, Detergent 7.73%, together 54% of revenue.
- **Revenue vs volume:** Eggs lead by revenue but rank 10th by units sold (298). Water leads by units (552) but is not a top revenue product.

### 3. Customer behaviour
| Customer type | Sales lines | Mean (KES) | Median (KES) |
|---------------|------------:|-----------:|-------------:|
| Returning (customer ID present) | 1,097 | 386 | 250 |
| New (no customer ID) | 1,367 | 384 | 260 |

No sign that returning or loyalty customers spend more per line. Cash and M-Pesa make up the large majority of payments in every branch (Kakuma Town 45.6% cash / 43.0% M-Pesa; Kitale 46.3% / 40.3%; Lodwar 41.7% / 44.8%).

### 4. Timing
- Average daily revenue is highest on **Sunday (KES 58,252)** and **Saturday (KES 56,029)**.
- Weekend days average **KES 57,141** vs **KES 40,425** on weekdays, about **41% more**.
- The lift holds in every branch: **Kakuma Town 38%, Kitale 42%, Lodwar 45%**.

---

## Recommendations

1. **Keep the top five revenue products always in stock:** Eggs, Cooking oil, Rice, Wheat flour and Detergent.
2. **Schedule more staff and fill stock fully for Saturday and Sunday** in all three branches.

---

## Limitations and Open Questions

- **Three weeks of data:** each weekday appears only three times, so differences between individual weekdays are weak evidence. The weekend vs weekday gap is more reliable.
- **Extreme quantities (999, 500, 250):** excluded as unusual. These should be confirmed with the business.
- **Date format:** slash dates were read as day-first (`DD/MM/YYYY`). Confirm with the data owner.
- **Imputed prices:** missing and zero prices were filled with the product median. They are flagged in the data.
- **Customer type:** "new" means the customer ID is blank. This is an assumption, so a blank ID may simply mean a shopper who is not in the loyalty scheme.
- **Not covered:** customer counts and visits, because the file records items sold, not shoppers.

---

## Skills Demonstrated

| Area | Detail |
|------|--------|
| **Data exploration** | `shape`, `info`, `describe`, `value_counts`, missing-value and duplicate profiling |
| **Data cleaning** | Deduplication, label standardisation, mixed date parsing, type conversion, median imputation, outlier flagging |
| **Data analysis** | `groupby`, `agg`, `pivot_table`, `crosstab`, derived metrics, per-day normalisation |
| **Analytical thinking** | Separating volume from spend, revenue from units, and total from per-day comparisons |
| **Data integrity** | Flagging instead of deleting, documenting assumptions and limitations |
| **Business communication** | Turning results into insights, "so what" actions and clear caveats |
| **Tools** | Python, Pandas, Jupyter Notebook |


Run the notebooks in order: Exploring, Cleaning, then Analysing.


Dut Gai Aguek
Data Analyst
