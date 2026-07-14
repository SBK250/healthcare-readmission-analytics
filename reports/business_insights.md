# 🏥 Healthcare Readmission Analytics

## Executive Summary

This project analyzes **101,766 hospital encounters** to understand patterns associated with patient readmission. The goal is to identify opportunities for improving patient care and reducing avoidable hospital readmissions through data-driven insights.

---

# Key Findings

## 1. Readmission Overview

- **53.9%** of patients were **not readmitted**.
- **34.9%** of patients were readmitted **after 30 days**.
- **11.2%** of patients were readmitted **within 30 days**.

These results indicate that nearly half of the patients experienced a subsequent hospital admission, highlighting the importance of effective discharge planning and follow-up care.

---

## 2. Patient Age Distribution

- The largest proportion of patients falls within the **60–80 years** age range.
- Older adults represent a significant portion of the hospitalized population and may benefit from additional post-discharge support.

---

## 3. Data Quality

The dataset contains several columns with substantial missing values.

Major columns requiring attention include:

- `weight`
- `payer_code`
- `medical_specialty`

These fields require appropriate handling before developing predictive machine learning models.

---

# Business Recommendations

Based on the current analysis:

1. Strengthen discharge planning for patients identified as being at higher risk of readmission.
2. Prioritize follow-up programs for older adults after hospital discharge.
3. Improve the completeness of important clinical fields such as weight and medical specialty.
4. Continue exploratory analysis to identify additional factors associated with readmission risk.

---

# Next Steps

- Perform advanced exploratory data analysis (EDA)
- Engineer predictive features
- Build machine learning models to predict patient readmission
- Develop an interactive dashboard for healthcare stakeholders
