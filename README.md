# German Credit Risk Analysis

## Overview
This project explores the German Credit dataset to understand how applicant characteristics differ between safer and riskier credit groups. The analysis focuses on descriptive statistics and visualizations rather than predictive modeling, with the goal of identifying patterns that may help explain credit risk.[web:63][web:68][file:240]

## Dataset
The dataset contains 1,000 loan applicants, 20 predictor variables, and one target variable indicating whether an applicant is considered a good or bad credit risk.[web:63][web:68][file:240] In this project, the target variable is used as `credit_risk`, and a readable label column (`Riskier` / `Safer`) is added to make charts and interpretations easier to understand.[file:240]

Some variables, such as `credit_amount`, `duration_months`, and `age`, behave like numeric measurements, while others are coded categorical variables such as `purpose`, `account balance`, and employment status.[web:150][web:169][file:240]

## Questions
This project explores three main questions:

- How do credit amount, age, and loan duration differ between safer and riskier applicants?[file:240]
- How are loan purposes distributed across the two risk groups?[file:240]
- What relationships can be observed among the main numeric variables through a correlation heatmap?[file:240]

## Tools
The analysis was completed in Python using:

- pandas for data loading and transformation.[file:240]
- matplotlib and seaborn for visualization.[file:240]
- scipy for statistical utilities imported in the notebook.[file:240]
- Jupyter Notebook for interactive analysis and documentation.[file:240]

## Workflow
The notebook follows a simple exploratory data analysis workflow:

1. Load the semicolon-delimited CSV file correctly using pandas.[file:240]
2. Inspect the dataset shape, column names, data types, and missing values.[file:240]
3. Rename selected columns for readability, such as `credit_amount`, `duration_months`, and `age`.[file:240]
4. Create a readable `risk_label` column to compare applicant groups more clearly.[file:240]
5. Summarize and visualize the differences between risk groups using boxplots, grouped bar charts, and a correlation heatmap.[file:240]

## Key Findings
- Riskier applicants tend to request larger loan amounts than Safer applicants.[file:240]
- Riskier applicants also tend to have longer loan durations.[file:240]
- Safer applicants are slightly older on average than Riskier applicants.[file:240]
- Loan purpose distributions differ across the two groups, suggesting that purpose may be useful for understanding credit risk.[file:240]
- Among the selected numeric variables, the relationship between credit amount and duration appears stronger than most of the other numeric relationships in the dataset.[file:240]

## Visualizations
The notebook includes three main visual analysis components:

- **Boxplots** comparing `credit_amount`, `age`, and `duration_months` across risk groups.[file:240]
- A **grouped bar chart** comparing loan purpose counts by risk group after mapping purpose codes to readable labels based on dataset documentation.[web:150][file:240]
- A **correlation heatmap** showing the direction and strength of relationships among selected numeric variables.[file:240]

## Project Structure
```text
bank-loan-analysis/
├── data/
│   └── bank_loan_data.csv
├── notebooks/
│   └── loan_analysis.ipynb
├── images/
│   ├── risk_group_boxplots.png
│   ├── purpose_bar_chart.png
│   └── correlation_heatmap.png
├── README.md
└── requirements.txt
```

## How to Run
1. Clone the repository or download the project folder.
2. Install the required libraries from `requirements.txt`.
3. Open the project in Jupyter Notebook.
4. Run the cells in `loan_analysis.ipynb` from top to bottom.[file:240]

Example installation:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Notes
This project is an exploratory analysis, not a production credit scoring model. Correlations shown in the notebook describe relationships between variables but do not establish causation.[file:240]

Some columns in this dataset are coded categories rather than true continuous variables, so they should be interpreted carefully when used in statistical summaries or visualizations.[web:150][web:169][file:240]

## Credits
Dataset source: German Credit Risk dataset on Kaggle and related German Credit documentation.[web:63][web:68][web:150]

A commonly cited source for the original dataset is: Hofmann, H. (1994). *Statlog (German Credit Data)*, UCI Machine Learning Repository.[web:70]
