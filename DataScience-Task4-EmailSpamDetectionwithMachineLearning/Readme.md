# Email Dataset Exploratory Data Analysis (EDA) & Observations

## 1. Initial Dataset Characteristics

* **Dimensions:** The dataset contains **3,796 rows** and **2 initial columns**: `email` (the raw text body) and `category` (the classification label).
* **Class Balance:** The target class variable is remarkably well-balanced, minimizing potential algorithmic bias during model training:
* **Not-Spam:** 1,900 instances
* **Spam:** 1,896 instances


* **Missing Data:** There are **0 missing or null values** across all records, ensuring data integrity from the start.
* **Duplicates:** The initial scanning revealed **142 exact duplicated rows**, which were successfully removed to prevent statistical leakage, leaving a clean set of unique entries.

---

## 2. Structural & Non-Text Element Metadata

During the text parsing phase, specific structural features were extracted using regular expressions to evaluate empirical differences between regular communications and spam:

* **Punctuation Density:** Tracks the total count of special characters per email.
* **Hyperlink Indicators:** Identifies the volume of embedded URLs (`http/https`). Spam records structurally favor direct outlinks, often acting as calls-to-action (CTAs).
* **Gibberish & Date Footprints:** Measures anomalous text patterns and temporal references embedded within email headers and signatures.

---

## 3. Linguistic & NLP Observations

### Feature Engineering Pipeline

To prepare the unstructured raw strings for text analytics, the following natural language processing (NLP) steps were observed via `nltk`:

1. **Normalization:** Removal of casing, numeric characters, and system formatting artifacts.
2. **Stopword Filtering:** Standard English grammar filler words (e.g., *the*, *is*, *at*) were stripped out to highlight core topical keywords.
3. **Lemmatization:** Inflected word forms were condensed back to their dictionary root base (e.g., *writes*, *wrote*, *writing* → *write*).

### Text Properties Extracted

* **Part-of-Speech (POS) Dominance:** The linguistic footprint across the dataset is heavily dominated by Singular Nouns (`NN`), tracking technical subject matters, platform tools, and specific nomenclature.
* **Topical Keyword Frequency:** Mapping the most frequent terms per message reveals immediate semantic contexts. For example, prominent terms dynamically alternate based on underlying sub-topics, including technical infrastructure terms (*content*, *spammer*, *dongle*) and specialized domains (*url*, *vaccinate*).