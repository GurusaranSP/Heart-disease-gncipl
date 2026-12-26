
# Heart Disease Data Analysis Report

**Project:** Heart Disease Data Analysis  
**Program:** GNCIPL AI/ML Internship  
**Week:** 1  
**Report Generated:** 20 December 2026, 04:35 PM

---

## 1. Project Overview

This project explores the UCI Heart Disease dataset using Python
and exploratory data analysis techniques.

The objective is to understand the dataset structure, examine
data quality, identify patterns, and visualize relationships
between selected patient attributes and the target variable.

## 2. Dataset Information

| Metric | Value |
|---|---:|
| Total Records | 303 |
| Input Features | 13 |
| Total Columns | 14 |
| Duplicate Records | 0 |
| Missing Values Before Cleaning | 6 |
| Missing Values After Cleaning | 0 |

## 3. Data Cleaning

The original dataset contained missing values in the `ca`
and `thal` columns.

Missing values were handled using mode imputation.

The cleaned dataset was checked again to verify that no
missing values remained.

**Note:** Mode imputation replaces missing entries with the
most frequently occurring value. These replacements are
estimates, not actual patient measurements.

## 4. Descriptive Statistics

| Parameter | Result |
|---|---:|
| Average Age | 54.44 years |
| Minimum Age | 29 years |
| Maximum Age | 77 years |
| Average Cholesterol | 246.69 mg/dl |
| Average Resting Blood Pressure | 131.69 mm Hg |
| Average Maximum Heart Rate | 149.61 |

## 5. Target Variable Distribution

The original target variable `num` contains five categories.

| Target Category | Number of Records |
|---|---:|
| 0 | 164 |
| 1 | 55 |
| 2 | 36 |
| 3 | 35 |
| 4 | 13 |

Category 0 represents absence of heart disease.
Categories 1 to 4 represent different levels of disease
presence in the original dataset.

## 6. Visualizations Generated

The following visualizations were generated:

1. Age Distribution
2. Age Across Heart Disease Categories
3. Cholesterol Distribution
4. Resting Blood Pressure Distribution
5. Maximum Heart Rate Distribution
6. Correlation Heatmap
7. Chest Pain Category Distribution

All visualizations are saved in the `visualizations` directory.

## 7. Key Observations

- The dataset contains 303 patient records.
- The dataset has 13 input features.
- The original dataset contained 6 missing values.
- The cleaned dataset contains 0 missing values.
- The target variable has five categories.
- The generated visualizations provide an overview of
  selected patient attributes and their distributions.

These observations are descriptive and do not establish
causal relationships.

## 8. Conclusion

This project demonstrates the initial stages of a data
science workflow, including dataset loading, inspection,
data quality assessment, missing-value treatment,
descriptive statistics, and exploratory visualization.

The cleaned dataset and generated visualizations can
support further statistical analysis and the development
of a baseline machine learning model.

## 9. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- UCI Machine Learning Repository

## 10. Disclaimer

This is an educational data analysis project.

The dataset is historical and limited in size. The analysis
is not intended for medical diagnosis, treatment decisions,
or clinical use.
