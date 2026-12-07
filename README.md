
# Beyond the Paycheck: Is Money Enough to Retain Employees?

Scientific Data Visualization project by Gulnaz Bolatova and Fariza Serikkhan

## Overview

We analyse the [Employee Attrition and HR Analytics 2026](https://www.kaggle.com/datasets/uditjain13/employee-attrition-and-hr-analytics-2026) dataset, which contains 5,000 employees and 29 variables. The overall attrition proportion is 17.9%

The aim is to understand whether employee attrition is more strongly associated with salary or with working conditions and employee well-being

## Research Questions

1. How does financial compensation differ between employees who leave and those who stay?
2. How does attrition vary across working conditions and employee well-being?
3. Can we identify employee profiles with different attrition proportions?
4. Is higher income associated with lower attrition among employees with high burnout?
5. Which factors are most strongly associated with attrition?

## Methodology

- Data cleaning and exploratory data analysis
- Statistical tests and effect sizes
- PCA and K-means clustering
- Cluster stability analysis
- Logistic regression

## Main Results

- **Salary:** median monthly income is 6,262 for employees who left and 6,617 for those who stayed
- **Burnout:** attrition increases from 4.6% in the low-burnout group to 43.1% in the high-burnout group
- **Employee profiles:** two profiles were identified, with attrition proportions of 30.6% and 8.2%
- **Income and burnout:** attrition remains above 40% across all income groups among employees with high burnout
- **Logistic regression:** burnout, engagement and manager support show stronger associations with attrition than monthly income in the selected model

## Limitations

The representativeness of the dataset is unknown. Cluster separation is relatively weak, and the results describe associations rather than causal relationships

## Repository Contents

- `data/` - Original dataset
- `figures/` - 17 visualizations
- `results/` - Statistical analysis results
- `employee_attrition_analysis.ipynb` - Analysis notebook

## How to Run

Open `employee_attrition_analysis.ipynb` in Google Colab and run all cells from top to bottom. The dataset is downloaded directly from Kaggle using KaggleHub
