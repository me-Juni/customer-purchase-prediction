# Customer Purchase Prediction & Marketing Optimization

## Business Problem

Marketing teams send discount vouchers to all customers, but most never purchase.
This wastes budget and reduces campaign ROI.

Goal: Predict which customers will purchase within 7 days so marketing targets only high-value users.

---

## Dataset

Online Retail transaction dataset (UCI)
~1M transactions | ~6k customers | 2 years of activity

---

## Approach

### 1. Prevented Data Leakage

Used time-based validation:

* Features built using historical data
* Labels from future purchase window

### 2. Feature Engineering

Built behavioral customer features:

* Recency
* Frequency
* Monetary value
* Average order value
* Customer lifetime
* Purchase rate (engagement intensity)

### 3. Modeling

Baseline: Logistic Regression
Handled class imbalance (~6% buyers)

### 4. Business Optimization

Instead of accuracy, optimized decision threshold based on marketing strategy.

---

## Results

| Strategy     | Precision      | Recall      | Business Meaning |
| ------------ | -------------- | ----------- | ---------------- |
| Conservative | High precision | Low recall  | Minimal waste    |
| Balanced     | Good precision | Good recall | Best ROI         |
| Aggressive   | Low precision  | High recall | Max conversions  |

Simulated Campaign Outcome:

* Revenue: ₱10,800
* Cost: ₱800
* **Net Profit: ₱10,000**

---

## Key Insight

Predictive targeting significantly outperforms mass marketing by identifying persuadable customers.

---

## Tech Stack

Python, Pandas, Scikit-Learn, Jupyter Notebook
