# Customer Conversion Prediction

A machine learning case study on lead prioritisation in the education sector, completed as part of the Data Science and Machine Learning: Making Data-Driven Decisions programme by MIT IDSS, in collaboration with Great Learning.

## Business objective

Education providers receive enquiries from prospective customers through different channels. The objective of this project was to explore how supervised machine learning could help a sales team identify leads likely to convert to paying customers and prioritise follow-up.

## Analytical approach

I approached the problem as a binary classification task using Python and scikit-learn.

1. Explored the data and assessed its quality, distributions, and relationships between variables.
2. Prepared categorical and numerical predictors and separated the target variable from the predictors.
3. Trained Decision Tree and Random Forest classifiers using a train-test split.
4. Used grid search and cross-validation to tune model hyperparameters, with recall as the tuning objective.
5. Compared models using accuracy, precision, recall, F1-score, and confusion matrices.
6. Examined feature importance and considered how model predictions could inform sales decisions.

```mermaid
flowchart TD
    A[Exploratory data analysis] --> B[Data preparation]
    B --> C[Train-test split]
    C --> D[Decision Tree]
    C --> E[Random Forest]
    D --> F[Hyperparameter tuning and cross-validation]
    E --> F
    F --> G[Model evaluation]
    G --> H[Feature importance and business interpretation]
```

## Business considerations

Recall is important in lead prioritisation because a false negative represents a potential customer who might be overlooked. Precision is also important because contacting low-probability leads consumes sales resources. Model selection should consider both measures and the cost of each type of error.

Feature importance can guide further investigation of customer behaviour, but it does not establish causality. Before operational use, a model should be validated on new leads, and the decision threshold should be aligned with the sales team's capacity and objectives.

## Tools and techniques

- Python and Jupyter Notebook
- pandas and NumPy
- Matplotlib and seaborn
- scikit-learn
- Exploratory data analysis and data visualisation
- Decision Tree and Random Forest classification
- Hyperparameter tuning, cross-validation, and classification metrics

## Academic acknowledgement and scope

This is an academic portfolio case study, not a commercial deployment. It summarises my analytical approach in my own words. The original course materials, datasets, notebooks, source code, assessment content, and dataset-derived results are not included.

[View my Great Learning e-portfolio](https://eportfolio.mygreatlearning.com/emmanuel-kwame-okyere)
