# CMAT 651 Capstone: 30-day readmission prediction among diabetic inpatients
# Shirley Kimaite Nakumiza

## Research question
Among diabetic inpatients, can we predict 30-day readmission using information known at discharge, and does the prediction work well across age groups?

## Data card
The raw data, "Diabetes 130-US hospitals for years 1999-2008", consists of 101,766 rows(encounters), 47 features, having 71518 patients.
Our data source is the UCI Machine learning Repository. 
Download the raw data file, `diabetic_data.csv` from the UCI dataset page: https://archive.ics.uci.edu/static/public/296/diabetes+130-us+hospitals+for+years+1999-2008.zip

### Missing from the data
Outpatients, inpatients without diabetes, years after 2008
Patients readmitted to hospitals that are not in the dataset
Fields with many unrecorded values

To rebuild the clean data, run the notebook `00_freeze.ipynb` on the raw data file.

## Cleaning steps
Notebook: `00_freze.ipynb` 
- Load the raw data file, values with '?', 'None', 'Unknown/Valid' are treated as missing values.
- Keep each patient's first encounter, leaving 71,518 patients.
- Check for missing values among the 71,518 patients.
- Drop 3 rows with invalid biological sex(gender) and drop `weight`(~ 96% missing values).
- Remove patients whose first encounter ended in death/hospice(`discharge_disposition_id`: 11, 13, 14, 19, 20, 21).
- Recode ID columns and group diagnoses: `admission_type_id` replaced by `admission_type`, `discharge_disposition_id` replaced by `discharge_group`, `admission_source_id` replaced by `admission_source_group`; `diag_1`, `diag_2`, `diag_3` were replaced by `diag_1_group`, `diag_2_group`, and `diag_3_group`.
- Fill the missing fields in the categories
- Evaluate the 23 drug columns and drop 13 drug columns(Not used by 99.5% of patients).
- Create the age variables: `age_midpoint`, which is the middle age for each 10-year bracket, and `age_group`; the youngest four age brackets are merged into one age group, "under 40".
- Reset the index and assert that no values are missing.
- Lastly, we save `data/clean.csv`, `data/sample.csv`(consists of 10,000 rows, `random_state=651`), and `data/freeze_receipt.json`.

The clean data file, `clean.csv`, consists of 69933 rows, 40 columns, having one row per patient.(71518 patients- 3 invalid biological sex - 1582 death/hospice = 69933 valid patients)

## Methodology
**Outcome family:** Bernoulli(yes or no), the variance equals p(1-p)
**One number:** The overall readmission rate with SE, CLT interval, bootstrap, derived-by-hand MLE with Fisher SE, Hoeffding sample-size check
**Bayesian view:** Beta priors(flat, informed(weight 500), posterior, 95% credible interval, MAP versus MLE
**One test:** Readmission rate for 80+ vs the rest, effect size and bootstrap interval, permutation p-value, sample size for 80% power, Benjamini Hochberg across the age groups
**Model:** Logistic regression(6 predictors), stratified 5-fold cross validation, scaling and encoding for each training fold(prevent leakages). 
**Evaluation:** Developed two other models(L2 and Decision trees), Metrics we use are recall and precision when flagging the top 20% riskiest patients(a stand in for follow-up capacity; 10% and 30% checked as well), AUC and average precision are used as supporting metrics, calibration plot, and results for each group

## Notebooks for each part(random seed=651)
**Question and data card:** `00_freeze.ipynb`, `Dead or hospice explained.ipynb`, `Missing_data.ipynb`
**Study design:** `Exploration.ipynb`
**One number with its uncertainity:** `One_number_with_its_uncertainity.ipynb`
**Bayesian view:** `Bayesian_view.ipynb`
**One test:** `Hypothesis_testing.ipynb`
**Model:** `LR_model.ipynb`
**Models comparison:** `Models_comparison.ipynb`
**Does it work equally well across age groups:** `LR_model.ipynb`

## Summary of results
- The overall readmission rate is **9.01%**, with 6298 of 69933 patients being readmitted; 95% CI(8.8% to 9.2%)
- The logisitic regression model ranks risk better than chance(AUC 0.634); flagging the top 20% riskiest patients catches about **35%** of readmissions at **16%** precision.
- `discharge_group` has the strongest coefficient association with the outcome.
- The model does not work equally well across age groups. The richer models(L2 and Decision trees) improve AUC by 0.006 and 0.014(within standard deviation).

log p(1-p) = -1.9626 + 0.2308(number_inpatient) + 0.0371(number_emergency) + 0.0684(time_in_hospital) + 0.0673(number_diagnoses)
+discharge groupp: - 0.7206(Home) - 0.5223(Home health) - 0.4260(Left AMA) + 0.0851(Other) - 0.3456(Unknown 
 [age_group: + 0.1457(60-69) + 0.2156(70-79) + 0.0874(80+) - 0.0017(under 4)]
 


## Conclusion
- Observational data: association not causation.
- Readmission rises with age.
- The two developed models do not fix the age gap, but perform slightly better than the Logisitic Regression.
- The Logistic Regression model is modest but not accurate enough to be used.
- Biggest limitation is lack of adequate information.
- The youngest age group is small despite being a merged group(4,485 patients), therefore its estimates are the least certain.

## AI note
I used Claude to develop my code throughout the capstone.
I typed every code and ran every notebook myself, fixed the errors, and checked that the outputs produced matched my data.


