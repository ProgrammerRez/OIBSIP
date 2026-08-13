# E-commerce Sales Prediction Dataset - Data Observations & Insights

This document outlines the exploratory data analysis (EDA) and structural insights derived from the `Ecommerce_Sales_Prediction_Dataset.csv` containing 1,000 unique transaction entries from the year 2023.

---

## 📊 Dataset Overview

The dataset provides a comprehensive snapshot of sales operations across various parameters.

* **Total Records:** 1,000 rows
* **Total Features:** 7 columns (`Date`, `Product_Category`, `Price`, `Discount`, `Customer_Segment`, `Marketing_Spend`, `Units_Sold`)
* **Data Quality:** Excellent. There are **0 missing values** and **0 duplicate entries** across all records.

---

## 🔍 Numerical Data Insights

A statistical evaluation of the continuous variables highlights the operational scales and boundaries of the e-commerce platform:

| Metric | Price ($) | Discount (%) | Marketing Spend ($) | Units Sold |
| --- | --- | --- | --- | --- |
| **Minimum** | 14.59 | 0.01% | 100.30 | 5 |
| **Average (Mean)** | 505.24 | 24.92% | 4,912.83 | ~30 |
| **Median (50%)** | 509.31 | 24.96% | 4,837.25 | 30 |
| **Maximum** | 999.42 | 49.92% | 9,995.62 | 57 |

### Key Takeaways:

* **Pricing & Discounts:** Product prices are evenly distributed up to approximately $1,000. Discounts are applied liberally, maxing out right at the standard retail threshold of 50%.
* **Volume Constraints:** Single-transaction order volumes are tightly bounded, ranging from a minimum of 5 units to a maximum of 57 units per order.

---

## 🏷️ Categorical Distributions & Cardinality

The dataset categorizes transactions into discrete operational pillars:

### 1. Product Categories (5 Unique Classes)

Inventory and sales records span exactly five distinct product domains:

* `Electronics`
* `Fashion`
* `Home Decor`
* `Sports`
* `Toys`

### 2. Customer Segmentation (3 Unique Classes)

The consumer base is qualified through three explicit behavioral layers:

* `Regular`: Consistent base consumers.
* `Premium`: High-value or loyalty-tier consumers.
* `Occasional`: Strategic or seasonal buyers.

---

## 📆 Temporal Architecture & Visual Distribution

```
   Price       Discount    Marketing_Spend   Units_Sold
   (Uniform)    (Uniform)     (Uniform)       (Normal)
  ┌─────────┐  ┌─────────┐   ┌─────────┐      ┌───┐   
  │         │  │         │   │         │     ┌┘   └┐  
  │         │  │         │   │         │    ┌┘     └┐ 
  └─────────┘  └─────────┘   └─────────┘   ─┴───────┴─

```

* **Distribution Behaviors:** Preliminary visual plots reveal that `Price`, `Discount`, and `Marketing_Spend` follow a mostly uniform distribution across their operational bounds. Conversely, `Units_Sold` mimics a classic bell curve (normal distribution) centered right around the 30-unit mark.
* **Temporal Limitations:** The tracking environment records data systematically across continuous dates in 2023. Because timelines inherently dictate purchasing behavior, expanding the raw string `Date` column into standalone sub-features (`day`, `month`, `year`, and `day_name`) provides the most critical path forward for identifying seasonal trends, mid-week slumps, or holiday spikes.