# 📊 Junior FP&A Analyst Practice Workbook

## 📌 Overview
This repository contains a structured practice workbook designed for a **Junior FP&A Analyst** simulation at *Siam Retail Co., Ltd.* (2 retail stores). The project models an end-to-end financial reporting workflow—transforming raw General Ledger (GL) accounting exports into structured P&L summaries, variance analyses, and management checks.

---

## 🛠️ Key Tasks & Excel Techniques Applied

* **Data Cleaning & Standardization (`03_Cleaning`):**
  * Standardized raw text fields using `TRIM` and `UPPER`.
  * Converted text-formatted numbers into clean numeric values using `VALUE` + `SUBSTITUTE`.
  * Built duplicate detection logic using `COUNTIFS`.
* **Chart of Accounts Mapping (`02_Account_Map` & `05_Lookup`):**
  * Mapped account codes (e.g., `4001` → Product Sales → Revenue) to standardized P&L categories using `VLOOKUP` and `XLOOKUP`.
* **P&L Aggregation (`04_SUMIFS` & `06_Pivot_Task`):**
  * Aggregated monthly financial data by store, scenario (Actual vs. Budget), and P&L group using multi-criteria `SUMIFS`.
  * Created dynamic PivotTables for multi-branch revenue comparison.
* **Variance Analysis (`07_Variance`):**
  * Calculated THB and % variances across Revenue, COGS, and Opex.
  * Evaluated Favorable (F) vs. Unfavorable (U) impact based on financial metric types.
* **Data Model Reconciliation (`09_Checks`):**
  * Implemented automated check formulas (`COUNTA`, `COUNTIF`, P&L logic) ensuring $0$ variance between raw source GL data and the final management report.

---

## 📈 Management Report Summary (Sample Output)

| Month | Actual Revenue | Budget Revenue | Actual EBIT | Budget EBIT | EBIT Variance |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Jan** | 1,911,000 | 1,955,987 | 339,640 | 337,094 | +2,546 (F) |
| **Feb** | 2,040,880 | 2,084,460 | 388,580 | 385,065 | +3,515 (F) |
| **Mar** | 2,162,750 | 2,173,327 | 423,650 | 405,755 | +17,895 (F) |

> **Key Takeaway:** While top-line revenue slightly missed budget across Q1, operating profit (EBIT) remained favorable due to effective cost management in COGS and Opex.
