# ISE291 Course Project – Salary Data Analysis

## Project Overview
This project was developed as part of the ISE291 course. It analyzes salary and compensation data to understand the factors associated with annual salaries and evaluate the performance of different salary prediction models.

## Project Objectives
- Understand the factors associated with annual salaries.
- Identify patterns and relationships through exploratory data analysis.
- Develop and evaluate salary prediction models.
- Compare the performance of different regression techniques.

## Dataset
The project uses the **Ask a Manager Salary Survey 2021** dataset, which includes information about annual salaries, additional compensation, professional experience, education, industry, geographical location, and demographic characteristics.

## Methodology
- Data understanding, cleaning, and preparation.
- Currency standardization to USD.
- Exploratory data analysis and visualization.
- Feature selection and categorical variable encoding.
- Splitting the dataset into 80% training and 20% testing sets.
- Building three regression models: Multiple Linear Regression, Ridge Regression, and Lasso Regression.
- Evaluating model performance using R², MAE, MSE, and RMSE.

## Key Findings
- Professional experience and education showed positive associations with annual salary.
- Multiple Linear Regression and Ridge Regression achieved a testing R² of 0.3205, while Lasso Regression achieved approximately 0.3204.
- All three models demonstrated similar predictive performance, explaining approximately 32% of the variation in annual salaries.
- The models tended to overestimate lower salaries and underestimate higher salaries, indicating limitations in their predictive capabilities.
- More advanced modeling techniques may improve future prediction performance.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Contents
- **Project ISE291 Ruba.ipynb:** Project implementation, analysis, visualizations, and results.
- **Ask a Manager Salary Survey 2021:** Original dataset used in the project.
- **README.md:** Project objectives, methodology, and key findings.
