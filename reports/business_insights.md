# Business insights: hospital readmission

## Observed encounter-level findings

The historical dataset contains 101,766 encounters from 71,518 patient identifiers. Of the encounters, 11,357 (11.2%) were recorded as readmitted within 30 days, 35,545 (34.9%) after 30 days, and 54,864 (53.9%) as no recorded readmission. These are descriptive dataset proportions, not hospital performance benchmarks.

The age distribution describes representation in the data; encounter counts on their own do not establish which age groups have elevated readmission risk. A subgroup analysis should compare readmission rates with adequate denominators and uncertainty estimates.

## Data quality

Missingness is substantial for weight (98,569 encounters), medical specialty (49,949) and payer code (40,256). Future analysis should assess missingness patterns and document inclusion criteria.

## Predictive assessment

The revised machine learning notebook focuses on the recorded 30-day endpoint. Its patient-group holdout has zero shared patient identifiers. Logistic regression and random forest achieve ROC-AUC of approximately 0.627 and 0.631 respectively, but both have low precision at the default threshold. These findings are exploratory, not a basis for patient-level action.

## Next steps

- Build a descriptive dashboard with counts, rates and denominators.
- Explore feature associations and uncertainty, rather than causal claims.
- Validate the endpoint, model calibration, subgroup performance and generalizability before any applied use.

Source: [UCI Diabetes 130-US Hospitals for Years 1999–2008](https://doi.org/10.24432/C5230J).
