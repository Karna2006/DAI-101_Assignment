# DAI-101 Assignments: Data Analysis & ML

Coursework for the **DAI-101** course: two end-to-end analyses in Python, each covering exploratory analysis, visualisation and modelling.

## 1. Stroke Prediction: EDA & Feature Engineering

**Notebook:** [`DAI-101_Assignment_1.ipynb`](DAI-101_Assignment_1.ipynb)
**Data:** [Kaggle Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset). Patient records with age, BMI, average glucose level, hypertension, heart disease, smoking status, work type and residence type.

- Classified columns as numerical, categorical or mixed
- Univariate and bivariate analysis of each feature against the stroke outcome
- Feature engineering: new features and re-encoding of existing ones
- Outlier detection and removal
- Insights on which risk factors separate stroke and non-stroke patients

## 2. Restaurant Tips: Regression Modelling

**Notebook:** [`Ayush_Kumar(23118018)_Assignment_2.ipynb`](<Ayush_Kumar(23118018)_Assignment_2.ipynb>)
**Data:** the classic restaurant *tips* dataset (bill amount, tip, sex, smoker, day, time, party size).

- EDA and visualisation (Seaborn and Plotly): weekend vs weekday traffic, lunch vs dinner, bill–tip relationship
- Correlation analysis to choose features (total bill and party size)
- Compared **7 regression models**: Linear, Ridge, Lasso, Decision Tree, Random Forest, SVR and KNN, using R², MSE and MAE
- Linearity check with the Rainbow test (`statsmodels`) and residual plots
- Business recommendations for restaurant management based on the findings

## Tech

Python · pandas · NumPy · Matplotlib · Seaborn · Plotly · scikit-learn · statsmodels

## Running

```bash
git clone https://github.com/Karna2006/DAI-101_Assignment.git
cd DAI-101_Assignment
pip install pandas numpy matplotlib seaborn plotly scikit-learn statsmodels jupyter
jupyter notebook
```

Download the datasets and update the `pd.read_csv(...)` path in each notebook. The paths currently point to a local Downloads folder.
