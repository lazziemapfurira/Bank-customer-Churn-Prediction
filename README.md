# Bank Customer Churn Analysis and Prediction

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-3776AB?logo=python&logoColor=white)
![ML](https://img.shields.io/badge/ML-Binary%20classification-red)

**Which retail-bank customers are likely to leave, and why?** Exploratory analysis and machine-learning models built on 10,000 customers of a bank operating in France, Germany and Spain, with retention recommendations.

## Key findings

The overall churn rate is **20.4%**. Five patterns stand out:

| Driver | Churn rate | Comparison |
|---|---|---|
| **Customers aged 51–60** | **56%** | 8% for customers aged 30 and under |
| **Customers in Germany** | **32%** | 16–17% in France and Spain |
| **Customers holding 3–4 products** | **83–100%** | 8% for customers with 2 products |
| **Inactive members** | **27%** | 14% for active members |
| **Female customers** | **25%** | 16.5% for male customers |

Customers with a balance churn more (24%) than those with a zero balance (14%). Holding a credit card makes almost no difference (20% either way).

## Model results

Five classifiers were compared on a 20% hold-out set (2,000 customers):

| Model | Accuracy |
|---|---|
| **Random Forest** | **85.8%** |
| Decision Tree | 85.1% |
| K-Nearest Neighbours | 83.4% |
| Logistic Regression | 80.4% |
| Support Vector Machine | 79.0% |

The Decision Tree's precision on churners was 0.78, but its recall was 0.42: it misses more than half of the customers who leave. For a retention campaign, recall matters more, so the next step is to tune the decision threshold or rebalance the classes.

## Recommendations
1. **Prioritise customers aged 40–60 for retention offers**, since this is where churn peaks.
2. **Investigate the German market:** churn there is double the rate in France and Spain.
3. **Review multi-product bundles:** almost every customer with 3 or 4 products leaves, which points to a problem with those products or how they are sold.
4. **Re-engage inactive members** with targeted contact before they close their accounts.
5. **Use the model to score customers monthly** and route the highest-risk customers to relationship managers.

## Approach
1. **Data understanding and cleaning:** types, outliers (z-scores and box plots) and credit-score bands
2. **Exploratory analysis:** univariate, bivariate and correlation analysis of churn drivers
3. **Feature preparation:** one-hot encoding of country and gender, and standard scaling
4. **Modelling:** Logistic Regression, SVM, KNN, Decision Tree and Random Forest, compared on accuracy, precision and recall

## Repository contents

| File | Description |
|---|---|
| [`01_exploratory_analysis.ipynb`](01_exploratory_analysis.ipynb) | Data cleaning and exploratory analysis |
| [`02_model_building.ipynb`](02_model_building.ipynb) | Feature preparation, model training and comparison |
| [`Bank_Customer_Churn_Analysis_and_Recommendations.pdf`](Bank_Customer_Churn_Analysis_and_Recommendations.pdf) | Written analysis and recommendations |
| `Bank Customer Churn Prediction.csv` | Dataset (10,000 customers, 12 fields) |

## Tech stack
Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn

## Author
**Lazarus Mapfurira**: Data Analyst, Harare · [GitHub](https://github.com/lazziemapfurira) · [LinkedIn](https://www.linkedin.com/in/lazarusmapfurira10/)
