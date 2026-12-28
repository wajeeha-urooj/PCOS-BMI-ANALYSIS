# Computational Assessment of BMI on Endocrine Signatures and Reproductive Health in Women with PCOS

### MPhil Bioinformatics Research

[![Status](https://img.shields.io/badge/Status-Thesis%20Submitted-yellow)](#)
[![Research](https://img.shields.io/badge/Research-Bioinformatics-blue)](#)
[![Machine Learning](https://img.shields.io/badge/ML-Random%20Forest-orange)](#)

> Code repository for the computational and statistical analysis of my MPhil thesis.

**Researcher:** Wajeeha Urooj  
**Supervisor:** Dr. Ashfaq Ahmad  
**Department:** Bioinformatics, Hazara University Mansehra  
**Status:** Thesis submitted, defence passed  
**Year:** 2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wajeeha-urooj/pcos-bmi-endocrine-analysis/blob/main/Mphil_Analysis.ipynb)

---

## Research Overview

This project studies how body mass index (BMI) relates to endocrine parameters, reproductive health characteristics and lifestyle factors in women with polycystic ovary syndrome (PCOS), using statistical analysis and machine learning.

---

## Research Objectives

1. Examine the relationship between BMI and hormonal parameters among women with PCOS.
2. Examine the association between BMI (as a continuous variable) and reproductive health parameters.
3. Examine the association of lifestyle differences with BMI and reproductive parameters in PCOS positive women.

Additional analyses: Random Forest classification of PCOS status, K-means clustering of PCOS positive women, and post hoc power analysis.

---

## Dataset

The study used the open, anonymised PCOS dataset by P. Kottarathil (Kaggle, 2020), compiled from ten fertility clinics in Kerala, India:  
https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos

- **Original data:** 541 patients, 42 variables
- **Analysis sample:** 508 women aged 20 to 40 (women over 40 were excluded)
- **Groups:** 169 PCOS positive, 339 controls
- **Diagnosis:** 2003 Rotterdam criteria, as recorded in the original hospital files

### Variables

**Anthropometric:** BMI, weight, height, age, waist, hip  
**Hormonal:** AMH, LH, FSH, LH/FSH, TSH, prolactin, vitamin D, progesterone  
**Reproductive and ultrasound:** follicle number, average follicle size, endometrial thickness, cycle length, number of abortions  
**Lifestyle:** weight gain, fast food intake, regular exercise

Participant level data are not included in this repository. Please download the dataset from the Kaggle link above.

---

## Methodology

### 1. Data preparation
- Column names were standardised and measurement columns were converted to numeric values.
- Yes/No variables were encoded as 1 and 0.
- Regression analyses used listwise deletion for missing values.
- For Random Forest and K-means, missing numeric values were filled with the column median.

### 2. Statistical analysis (PCOS positive women)
- Descriptive statistics
- Spearman rank correlation between BMI and eight hormone variables
- Multivariable OLS regression of log transformed AMH, with HC3 robust standard errors
- Variance inflation factor (VIF) for collinearity
- Simple linear regression of reproductive parameters on BMI (continuous)
- Mann Whitney U tests for lifestyle groups (weight gain, fast food intake, regular exercise)

### 3. Machine learning (full sample)
- Random Forest classifier: 500 trees, balanced class weights, random seed 42
- 11 predictors: BMI, age, weight gain, fast food intake, regular exercise, FSH, LH, AMH, TSH, left and right follicle number
- Stratified 80:20 train and test split
- Evaluation: accuracy, precision, recall, F1 score, ROC AUC and feature importance

### 4. Unsupervised learning (PCOS positive women)
- K-means clustering with k = 3, using 7 standardised features: BMI, AMH, LH, FSH, weight gain, fast food intake, regular exercise
- n_init = 10, random seed 42

### 5. Power analysis
- Post hoc power analysis for a two sample t-test at the sample size of the PCOS positive group

### Analysis workflow

Data collection → Data cleaning → Descriptive analysis → Statistical analysis → Lifestyle analysis → Random Forest → K-means clustering

---

## Methodological Notes

- The dataset is cross sectional and retrospective, so analyses describe associations, not cause.
- The Random Forest uses follicle counts and AMH, which are closely tied to how PCOS is diagnosed, so classification performance is partly circular.
- The Random Forest was run on a single train and test split, without cross validation or hyperparameter tuning.
- The number of clusters was fixed in advance, and the clustering is exploratory.
- The analysis uses a single dataset without external validation.

---

## Repository Contents

```text
pcos-bmi-endocrine-analysis/
├── README.md
└── Mphil_Analysis.ipynb
```

---

## How to Run

1. Download the dataset from the Kaggle link above and prepare it as described in the first cell of the notebook.
2. Open `Mphil_Analysis.ipynb` in Google Colab (use the badge above).
3. Upload the data file to `/content`.
4. Run all cells (Runtime, then Run all).

**Tools:** Python 3 in Google Colab: pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, Seaborn.

---

## Academic Context

**Degree:** MPhil Bioinformatics  
**Institution:** Hazara University Mansehra  
**Supervisor:** Dr. Ashfaq Ahmad

This repository accompanies an unpublished MPhil thesis. It contains code only: no participant level data and no thesis text.

---

## Researcher

**Wajeeha Urooj**  
**ORCID:** [0000-0001-7352-8963](https://orcid.org/0000-0001-7352-8963)  
**GitHub:** [wajeeha-urooj](https://github.com/wajeeha-urooj)
