# Chronic Kidney Disease (CKD) Patient Analysis & Dashboard

## 📌 Executive Summary
This project analyzes 5,000 patient records to understand which clinical and demographic factors are linked to chronic kidney disease. I cleaned the data, engineered new categories (age bracket, combined risk factor) and built an interactive Excel dashboard for clinicians. About 1 in 4 patients (26.3%) in the dataset has CKD, and the combination of diabetes and hypertension carries the highest CKD rate.

![CKD dashboard](CKD%20visuals/dashboard.png)

## ⭐ Key Highlights
* **Overall CKD prevalence:** 1,315 of 5,000 patients (26.3%) have CKD.
* **Comorbidity effect:** Patients with both diabetes and hypertension have the highest CKD rate at 28.7% (158 of 550), compared with 24.8% for diabetes only.

---

## 🗂️ Dataset & Methodology
* **Source & Scope:** Kaggle kidney disease dataset, 5,000 patient records covering kidney function markers (creatinine, BUN, GFR), urine output, protein in urine, water intake, age, diabetes, hypertension, medication and CKD status.
* **Tools Used:** Microsoft Excel (formulas, pivot tables, pivot charts, slicers).
* **Data Preparation:**
  * Checked for duplicates and rounded clinical values to 2 decimal places.
  * Converted binary 0/1 fields (diabetes, hypertension, CKD status) to Yes/No and CKD/No CKD for readability.
  * Converted urine output to litres and pasted as values to remove formula dependencies.
  * Engineered two new columns with IF logic: **Risk Factor** (None / Diabetes only / Hypertension only / Both) and **Age Bracket** (Young Adults / Middle Aged / Late Middle Age / Elderly).

---

## 🔍 Key Insights & Findings

### 1. About one in four patients has CKD
* **Finding:** 26.3% of patients have CKD and 73.7% do not.
* **Chart:** ![CKD status pie chart](CKD%20visuals/CKD%20status%20pie%20chart.png)
* **Business Impact:** This sets the baseline for the clinic. Any risk group above 26.3% deserves closer screening.

### 2. Having both diabetes and hypertension carries the highest CKD rate
* **Finding:**

| Risk Factor | Patients | CKD | CKD Rate |
|---|---|---|---|
| Both | 550 | 158 | 28.7% |
| Hypertension only | 1,341 | 378 | 28.2% |
| None | 2,189 | 551 | 25.2% |
| Diabetes only | 920 | 228 | 24.8% |

* **Chart:** ![CKD by risk factor](CKD%20visuals/CKD%20by%20risk%20factor.png)
* **Business Impact:** Comorbid patients should be prioritized for regular kidney screening. Percentages were used instead of raw counts because group sizes differ a lot (550 vs. 2,189), and counts would be misleading.

### 3. CKD rates across age brackets are fairly even
* **Finding:** CKD rates sit at roughly 24–28% across all four age brackets.
* **Chart:** ![CKD by age bracket](CKD%20visuals/CKD%20across%20age%20brackets.png)
* **Business Impact:** Age alone is not a strong separator in this dataset, so screening should not focus only on older patients.

### 4. Diuretic users have the highest CKD rate among medication groups
* **Finding:** CKD rates were 30.3% for patients on diuretics, 27.9% on ACE inhibitors, 25.8% on no medication and 25.0% on ARBs.
* **Chart:** ![CKD by medication](CKD%20visuals/CKD%20by%20medication.png)
* **Business Impact:** Kidney function in patients on diuretics is worth monitoring. This does not show that diuretics cause CKD, since patients may be prescribed them because of existing health problems.

---

## 💡 Strategic Recommendations
1. **Screen comorbid patients first:** Flag patients with both diabetes and hypertension for routine kidney function tests → *Expected impact: earlier CKD detection in the highest-rate group.*
2. **Don't rely on age alone:** Use risk factors alongside age when deciding who to screen → *Expected impact: fewer missed cases in younger patients.*
3. **Monitor patients on diuretics:** Include kidney function tests in their routine reviews → *Expected impact: earlier detection of kidney problems.*

**Limitations:** This is observational data. The percentages show association, not cause, and the differences between groups are modest.

---

## 📂 Repository Structure
* `kidney_dashboard.xlsx` — full workbook (raw data, working sheet, pivot tables, dashboard with slicers)
* `CKD visuals/` — dashboard and chart screenshots
* `README.md` — this file
