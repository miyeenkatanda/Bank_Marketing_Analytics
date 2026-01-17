# Bank Marketing Analytics Project
## Project Overview

This project analyzes the Portuguese Bank Marketing dataset, which contains 41,188 observations collected from multiple direct marketing campaigns conducted by a Portuguese bank. The primary objective is to predict whether a customer subscribed to a term deposit (y: yes/no) using demographic characteristics, call history, and macroeconomic conditions.

The project builds on the work completed in Assignment 1 and extends the analysis using supervised, unsupervised, and hybrid machine learning techniques to address three core business problems.

### Business Problems
1. Business Problem 1 — Predicting Customer Subscription

#### Question:
Which customer, campaign, and economic factors influence whether a customer subscribes to a term deposit?

#### Value:
Supports targeted marketing by identifying customers with a higher likelihood of subscription, improving campaign efficiency and reducing costs.

2. Business Problem 2 — Engagement Timing & Customer Segmentation

#### Question:
Are there distinct customer segments based on engagement timing, contact methods, and campaign intensity?

#### Value:
Helps optimize when and how customers are contacted by identifying behavioral engagement patterns.

3. Business Problem 3 — Assessing Economic Sensitivity of Campaign Success

#### Question:
How do macroeconomic conditions such as interest rates, employment levels, and consumer sentiment affect marketing campaign outcomes?

#### Value:
Enables alignment of marketing strategies with favorable economic conditions and improves forecasting of campaign performance.

## Notebook Structure
### Notebook 1: Supervised & Economic Analysis

📘 Covers Business Problems 1 and 3 only

This notebook extends the analysis completed in Assignment 1 using the Portuguese Bank Marketing dataset. From Assignment 1, the following two business problems were selected for deeper analysis:

- Business Problem 1 — Predicting Customer Subscription 
- Business Problem 3 — Assessing Economic Sensitivity of Campaign Success

The notebook applies:
1. Data cleaning and exploratory data analysis (EDA)
2. Supervised learning techniques for subscription prediction 
3. Analysis of macroeconomic indicators and their impact on customer behavior

📌 Purpose:
To build strong predictive insights while evaluating how economic conditions influence campaign success.

### Notebook 2: Comprehensive Analytics (Supervised, Unsupervised & Hybrid)

📘 Covers all three business problems

This notebook provides a complete end-to-end analytics approach by addressing:

1. Business Problem 1: Subscription prediction (supervised learning)
2. Business Problem 2: Engagement segmentation (unsupervised learning)
3. Business Problem 3: Economic sensitivity analysis (hybrid modeling)

It combines clustering and predictive modeling to enhance interpretability and business relevance.

## Tools & Techniques

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Scikit-learn (Logistic Regression, Random Forest, K-Means)
- Pipelines and ColumnTransformers 
- Feature scaling and encoding

Classification and clustering evaluation metrics

## Key Takeaways

- Customer subscription behavior is driven by both individual characteristics and macroeconomic conditions
- Economic indicators such as interest rates and employment levels play a significant role in campaign success
- Combining supervised and unsupervised learning provides deeper business insights.
- Hybrid models improve both predictive performance and interpretability.