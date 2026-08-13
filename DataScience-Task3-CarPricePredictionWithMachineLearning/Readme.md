# Dataset Observation Report
---

## Technical Overview

The dataset consists of **19,237 records** and **18 distinct features** describing various automotive attributes targeted toward vehicle valuation tasks. A high-level view reveals a mixture of numeric metrics, structural physical configurations, and nominal categorical features.

### Statistical Baseline Metrics

An analysis of the natively indexed numeric columns highlights extreme variance and the presence of significant data anomalies:

* **Price:** Shows an extreme spread, ranging from a minimum value of `1` up to a maximum value of `26,307,500`. The standard deviation ($1.90 \times 10^5$) drastically exceeds the calculated mean ($1.85 \times 10^4$), signaling a heavy-tailed distribution influenced by significant outliers or uncleaned pricing anomalies.
* **Production Year:** Features span structural generations ranging from `1939` to `2020`. The median production year sits at `2012`, indicating the data is primarily skewed toward modern vehicles.
* **Airbags & Cylinders:** Engine architectures range from 1 to 16 cylinders, while integrated safety profiles include configurations with 0 up to 16 structural airbags.

---

## Critical Data Quality & Structural Observations

### 1. Missing Data Hidden as Placeholders

While a standard program inquiry reports `0` formal `NaN` values across all features, structural gaps are present via placeholder characters:

* The **Levy** column contains prominent string placeholders (`"-"`) indicating unrecorded or exempt financial operational metrics.

### 2. High Cardinality and Categorical Skew

* **Granular Identity Columns:** The `ID` feature contains **18,924 unique values** out of 19,237 rows, confirming its status as a non-predictive, unique row identifier. Similarly, the `Model` feature exhibits high categorical cardinality with **1,590 distinct structural variants**.
* **Imbalanced Dimensions:** Physical structural components exhibit cleaner limits, including **11 Categories** (e.g., Jeep, Hatchback, Sedan), **7 Fuel Types**, **4 Gearbox Configurations**, and **16 Paint Colors**.

### 3. Data Integrity & Redundancy

* A subset scan confirms the presence of **313 duplicate rows**. These identical entries must be resolved to protect training/validation integrity.

### 4. Malformed Features Requiring Type Conversion

Several critical predictive columns are currently masked as structural string datatypes (`str`) due to embedded formatting units:

* **Mileage:** Appends the unit `" km"` explicitly to numeric values (e.g., `"186005 km"`), preventing immediate statistical profiling or vector evaluation.
* **Engine volume:** Natively processed as a string to accommodate string annotations such as `"Turbo"` alongside baseline displacements (e.g., `"2.0 Turbo"`, `"3.5"`).
* **Doors:** Contains corrupted structural conversions or parsing shifts, mapping values into anomalous calendar string labels like `"04-May"` and `"02-Mar"` instead of clean numerical intervals.

---

## Conclusion for Downstream Feature Engineering

Before applying this data to statistical models, the data pipeline requires clear pipeline adjustments: dropping unique identity keys, parsing numeric strings (stripping `" km"` and extracting `"Turbo"` flags), re-mapping corrupted date strings in the `Doors` attribute, resolving placeholders in `Levy`, and handling extreme outliers within the target variable `Price`.