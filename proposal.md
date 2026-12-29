# Research Proposal

## Research question

How accurately can linear regression predict red wine quality scores from physicochemical measurements?

## Dataset

Use the red wine subset of [UCI Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality). It contains 1,599 observations. The target is `quality` and the remaining 11 columns are candidate predictors. See `data/README.md` for attribution.

## Planned method

Split the data into training and test sets with a fixed random seed. Fit a linear regression model on the training set and evaluate test predictions using mean absolute error and R-squared.

## Two-source literature scan

1. Cortez et al. (2009), [Modeling wine preferences by data mining from physicochemical properties](https://doi.org/10.1016/j.dss.2009.05.016). The authors compared regression approaches on Portuguese wine data. Their support vector machine performed better than multiple regression and neural networks in their study. This motivates using linear regression as an interpretable starting point.
2. Yavas et al. (2025), [Exploring Predictive Modeling for Food Quality Enhancement: A Case Study on Wine](https://doi.org/10.3390/bdcc9030055). The researchers explored polynomial ridge regression and feature combinations. Their work suggests that nonlinear relationships may matter. Our simpler model will provide a baseline for understanding prediction errors.

## Scope and limitations

Quality scores are sensory assessments, and the data come from one Portuguese wine region. Results may not generalize to other wines. We will report errors on held-out data and inspect residuals. No model results are claimed yet.
