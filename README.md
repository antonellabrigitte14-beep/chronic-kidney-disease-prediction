# Chronic Kidney Disease (CKD) Risk Prediction

This is a personal data analysis project I developed during my summer break to explore how machine learning can assist in identifying early clinical signs of Chronic Kidney Disease. As a Software Engineering student at the National University of San Marcos (UNMSM) interested in digital health and nephrology, I wanted to gain hands-on experience working with real clinical variables in Python.

## Dataset & Citation

For this analysis, I used the **Chronic Kidney Disease Dataset** from the *UCI Machine Learning Repository*, which includes 400 patient records and 24 clinical attributes. I focused primarily on key numerical blood and urine biomarkers, including hemoglobin (hemo), packed cell volume (pcv), serum creatinine (sc), red blood cell count (rbcc), and specific gravity (sg).

**Source:**
> Rubini, L., Soundarapandian, P., & Eswaran, P. (2015). *Chronic Kidney Disease* [Dataset]. UCI Machine Learning Repository. DOI: `10.24432/C5G020`

## Methodology

* **Data Cleaning & Preprocessing:** The raw .arff file contained missing values and formatting inconsistencies. I standardized the text fields and imputed missing numerical values using the median to avoid skewing the clinical distributions.
* **Exploratory Data Analysis (EDA):** I compared biomarker distributions between CKD and non-CKD patients using boxplots. The clinical contrast was clear: CKD patients exhibited noticeably lower hemoglobin levels (reflecting renal anemia) and elevated serum creatinine levels.
* **Classification Model:** I trained a Random Forest classifier using an 80/20 stratified train-test split. The model achieved ~100% accuracy on the test set, identifying hemo, pcv, and sc as the strongest predictors. *(Note: Given the relatively small sample size, n = 400, and the strong separation between clinical markers, this performance would naturally require external validation on larger, noisier hospital cohorts).*

## Results

![Hemoglobin and Serum Creatinine Levels by Diagnosis](biomarkers_distribution.png)

## Tools & Repository Contents

* **Notebook:** `chronic_kidney_disease.ipynb` (developed in Google Colab)
* **Stack:** Python (`pandas`, `scikit-learn`, `matplotlib`, `seaborn`)

