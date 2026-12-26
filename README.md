# Healthcare Readmission Analytics

An end-to-end educational analytics project exploring hospital encounters and assessing whether routinely recorded variables can help distinguish **readmission within 30 days**. The project combines data preparation, exploratory analysis and reproducible machine learning evaluation.

## Dataset and scope

The [Diabetes 130-US Hospitals for Years 1999–2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) dataset contains 101,766 hospital encounters across 71,518 patient identifiers. The unit of analysis is an encounter, not a unique patient.

| Recorded readmission category | Encounters | Share |
|---|---:|---:|
| Within 30 days | 11,357 | 11.2% |
| After 30 days | 35,545 | 34.9% |
| No recorded readmission | 54,864 | 53.9% |

Source: Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). UCI Machine Learning Repository. [DOI: 10.24432/C5230J](https://doi.org/10.24432/C5230J). Dataset distributed under CC BY 4.0.

## Analysis workflow

1. [Data loading](notebooks/01_Data_Loading.ipynb): inspect the source data.
2. [Data cleaning](notebooks/02_Data_Cleaning.ipynb): review missingness and prepare data.
3. [Exploratory analysis](notebooks/03_EDA.ipynb): examine encounter distributions and readmission patterns.
4. [Machine learning](notebooks/04_Machine_Learning.ipynb): binary 30-day readmission endpoint, patient-group holdout and train-only preprocessing.
5. [Business insights](reports/business_insights.md): exploratory findings and limitations.

## Model evaluation

An 80/20 patient-group holdout yielded 81,613 training encounters and 20,153 test encounters, with zero patient identifiers shared between sets. Identifiers were excluded from predictors. Imputation and categorical encoding were fitted only on training data. The positive class is the recorded <30 category; NO and >30 are the negative class.

| Model | Accuracy | Balanced accuracy | Precision | Recall | F1 | ROC-AUC | Average precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| Majority baseline | .893 | .500 | .000 | .000 | .000 | .500 | .107 |
| Logistic regression | .673 | .587 | .158 | .478 | .238 | .627 | .179 |
| Random forest | .703 | .591 | .167 | .449 | .244 | .631 | .177 |

Metrics are from the same held-out patient groups; classification metrics use the default 0.5 threshold. The majority baseline has high accuracy because the target is imbalanced, but it identifies no positive cases. Both learned models have only modest discrimination and low precision. No operating threshold has been optimized or validated for deployment.

## Reproduce the analysis

Tested with Python 3.13.9 and the direct dependencies in [requirements.txt](requirements.txt).

```bash
git clone https://github.com/SBK250/healthcare-readmission-analytics.git
cd healthcare-readmission-analytics
python -m venv .venv
# Activate the virtual environment for your platform, then:
python -m pip install -r requirements.txt
python -m notebook
```

Open the notebooks in order from the Jupyter interface. The source CSVs are in `data/raw/`. The revised model notebook runs directly from the raw encounter CSV.

## Limitations and next steps

- Historical US diabetes-related encounter data is not representative of all hospitals or current populations.
- The recorded endpoint is not a validated CMS risk-standardized readmission measure; no clinical deployment or causal inference is claimed.
- Missing fields, repeated encounters, class imbalance and unmeasured confounders limit interpretation.
- Future work: group-aware cross-validation, calibration, subgroup assessment, SQL analysis and a BI dashboard. Dashboard, SQL pipeline and deployment are not yet implemented.

## Author

Sai Baba Kancherla | M.Sc. Applied Data Science & Artificial Intelligence | [GitHub](https://github.com/SBK250)
