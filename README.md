# Lung Cancer Analysis with Logistic Regression

**Author:** Miguel Estrada

## Project Overview

This Jupyter Notebook explores a lung cancer dataset and builds a **Logistic Regression** classification model to predict the dataset's recorded `LUNG_CANCER` outcome.

The notebook combines data-quality checks, exploratory data analysis (EDA), preprocessing, model training, classification evaluation, and coefficient interpretation.

> **Disclaimer:** This is an educational data-analysis project. It is not a medical diagnostic tool and must not be used for clinical decisions. Model associations do not establish causes or individual health outcomes.

## Objective

- Explore the distribution of the recorded lung cancer labels.
- Examine age, gender, symptoms, and recorded risk-factor variables.
- Visualize associations between these variables and the target.
- Train a Logistic Regression classifier.
- Evaluate classification performance on a held-out test set.
- Interpret coefficients and odds ratios.
- Review encoded categories and reference categories.

## Dataset

The notebook loads a CSV file named:

```text
lungcancer.csv
```

Place this file in the same directory as the notebook.

The notebook works with the following target column:

- `LUNG_CANCER` — recorded lung cancer label (`YES` or `NO`).

The code also analyzes variables including:

- `AGE`
- `GENDER`
- `SMOKING`
- `CHEST PAIN`
- Other binary symptom and risk-factor columns in the dataset

The notebook's initial text contains outdated references to student depression. The implemented analysis is about lung cancer, and this README documents the actual code and target.

## Exploratory Data Analysis (EDA)

The notebook includes:

- Dataset dimensions and preview
- Data types and missing-value counts
- Duplicate-row count
- Target-label counts and percentages
- Lung cancer label distribution
- Age distribution with mean and median
- Age distribution by diagnosis and gender
- Correlation heatmap for age, binary risk factors/symptoms, and target
- Prevalence of recorded symptoms and risk factors by target label
- Proportion of recorded lung cancer labels across age groups and smoking status
- Age distribution by chest pain and diagnosis

These visualizations describe patterns in the dataset. They do not show that a symptom or behavior causes lung cancer.

## Target Encoding

The target is explicitly mapped as:

| Original value | Encoded value | Description |
|---|---:|---|
| `NO` | 0 | The dataset records no lung cancer |
| `YES` | 1 | The dataset records lung cancer |

The positive class is `YES` (code `1`).

## Data Preparation

The notebook:

1. Loads the CSV file with Pandas.
2. Removes leading or trailing whitespace from column names.
3. Checks the target labels against the expected values (`NO`, `YES`).
4. Separates the target from the predictor variables.
5. Identifies numerical and categorical features.
6. Splits the data into training and testing sets using an 80/20 split, `random_state=42`, and stratification.
7. Imputes missing numerical values using the median.
8. Standardizes numerical features using `StandardScaler`.
9. Imputes missing categorical values using the most frequent category.
10. Applies One-Hot Encoding to categorical predictors.

The preprocessing steps are included in a Scikit-learn Pipeline and fitted on the training data to reduce data leakage.

## Machine Learning Model

The classification algorithm is **Logistic Regression** from Scikit-learn.

The model uses:

- `max_iter=2000`
- `class_weight="balanced"`
- `random_state=42`

Balanced class weighting adjusts the training loss to account for class frequencies. It may influence the model's decision boundary and probability estimates.

## Model Evaluation

The notebook reports:

| Metric | Purpose |
|---|---|
| Accuracy | Proportion of correct predictions |
| Balanced accuracy | Average recall across the target classes |
| Precision (`YES`) | Among predicted `YES` cases, the proportion that are actually `YES` |
| Recall (`YES`) | Among actual `YES` cases, the proportion identified by the model |
| F1-score (`YES`) | Harmonic mean of precision and recall |
| ROC-AUC | Ability to rank positive cases above negative cases |
| Average precision | Summary of precision-recall performance |

It also displays:

- Classification report
- Confusion matrix
- ROC curve
- Precision-Recall curve

The test set is held out from model fitting and is used to estimate performance on unseen data.

## Coefficients and Odds Ratios

The notebook extracts Logistic Regression coefficients for the transformed features.

- **Positive coefficient:** associated with higher model-estimated odds of the `YES` outcome, holding other encoded features constant.
- **Negative coefficient:** associated with lower model-estimated odds of the `YES` outcome, holding other encoded features constant.
- **Odds ratio:** calculated as `exp(coefficient)`.
- **Relative coefficient magnitude:** absolute coefficient divided by the sum of absolute coefficients, expressed as a percentage.

Numerical features are standardized, so their coefficients represent a one-standard-deviation change. One-Hot Encoded categories are compared with their dropped reference category.

The notebook also creates a table documenting the original categories, encoded columns, and reference categories.

These are model-based associations, not causal effects or medical risk estimates.

## Project Structure

```text
LungCancerAnalysis/
├── main.ipynb
├── lungcancer.csv
└── README.md
```

## Requirements

The notebook uses:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Install the dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Clone or download the repository.
2. Place `lungcancer.csv` beside the notebook.
3. Install the required libraries.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook and run the cells from top to bottom.

## Limitations and Responsible Use

- The dataset may be small, biased, or not representative of broader populations.
- The meaning and quality of each recorded variable depend on the dataset's source and documentation.
- The analysis is observational and cannot establish causation.
- Logistic Regression models a linear relationship between predictors and log-odds unless additional transformations or interactions are included.
- Class weighting can affect predicted probabilities; calibration may be needed for probability-focused use.
- A model trained on this dataset is not clinically validated and must not be used to diagnose, screen, or make decisions about individuals.

## Conclusion

This project demonstrates a complete classification workflow using Logistic Regression to explore a lung cancer dataset: exploratory analysis, preprocessing, training, evaluation, and coefficient interpretation.

The notebook can help illustrate which recorded variables are associated with the model's predictions in this sample. Any findings should be interpreted cautiously and should not be generalized into medical conclusions.

---

**Author:** Miguel Estrada  
GitHub: [miguelestradam3](https://github.com/miguelestradam3)
