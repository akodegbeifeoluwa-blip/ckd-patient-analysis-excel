
# Chronic Kidney Disease (CKD) Patient Analysis & Dashboard

## 📌 Executive Summary
This project analyzes 5,000 patient records to understand which clinical and demographic factors are linked to chronic kidney disease. I cleaned the data, engineered new categories (age bracket, combined risk factor, proteinuria level) and built an interactive Excel dashboard for clinicians. About 1 in 4 patients (26.3%) in the dataset has CKD, and the combination of diabetes and hypertension carries the highest CKD rate.

## ⭐ Key Highlights
* **Overall CKD prevalence:** 1,315 of 5,000 patients (26.3%) have CKD.
* **Comorbidity effect:** Patients with both diabetes and hypertension have the highest CKD rate at 28.7% (158 of 550), compared with 24.8% for diabetes only.
* **Proteinuria:** [X% of patients with severely elevated protein in urine have CKD vs. Y% of those with normal levels]

---

## 🗂️ Dataset & Methodology
* **Source & Scope:** Kaggle kidney disease dataset, 5,000 patient records covering kidney function markers (creatinine, BUN, GFR), urine output, protein in urine, water intake, age, diabetes, hypertension, medication and CKD status.
* **Tools Used:** Microsoft Excel (formulas, pivot tables, pivot charts, slicers).
* **Data Preparation:**
  * Checked for duplicates and rounded clinical values to 2 decimal places.
  * Converted binary 0/1 fields (diabetes, hypertension, CKD status) to Yes/No and CKD/No CKD for readability.
  * Converted urine output to litres and pasted as values to remove formula dependencies.
  * Engineered three new columns with IF logic: **Risk Factor** (None / Diabetes only / Hypertension only / Both), **Age Bracket** (Young Adults / Middle Aged / Late Middle Age / Elderly) and **Proteinuria level** (Normal / Severely Elevated).

---

## 🔍 Key Insights & Findings

### 1. About one in four patients has CKD
* **Finding:** 26.3% of patients have CKD and 73.7% do not.
* **Chart:** ![CKD status](CKD%20visuals/CKD%20status%20pie%20chart.png)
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
* **Finding:** CKD rates sit at roughly 24–28% across all four age brackets. [Confirm exact figures from your pivot table]
* **Chart:** ![CKD across age brackets](CKD%20visuals/CKD%20across%20age%20brackets.png)
* **Business Impact:** Age alone is not a strong separator in this dataset, so screening should not focus only on older patients.

### 4. Medication and proteinuria
* **Finding:** [Add your medication finding and proteinuria finding with exact percentages]
* **Chart:** [Insert screenshots]
* **Business Impact:** [Why it matters]

---

## 💡 Strategic Recommendations
1. **Screen comorbid patients first:** Flag patients with both diabetes and hypertension for routine kidney function tests → *Expected impact: earlier CKD detection in the highest-rate group.*
2. **Don't rely on age alone:** Use risk factor and urine protein levels alongside age when deciding who to screen → *Expected impact: fewer missed cases in younger patients.*
3. **Track proteinuria routinely:** [Adjust after confirming proteinuria numbers] → *Expected impact: earlier intervention.*

**Limitations:** This is observational data. The percentages show association, not cause, and the differences between groups are modest.

---

## 📂 Repository Structure
* `kidney_dashboard.xlsx` — full workbook (raw data, working sheet, pivot tables, dashboard with slicers)
* `visuals/` — dashboard and chart screenshots
* `README.md` — this file
