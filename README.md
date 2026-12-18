# Olist E-Commerce Analytics

A Brazilian e-commerce case study linking order activity, delivery performance and customer-review risk.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## What it covers

- Summarize order value, freight and category performance.
- Compare delivery times and reviews to identify friction.
- Explore whether order and delivery features are useful for low-review risk classification.

**Models compared:** Logistic regression, random forest and gradient boosting.

## Power BI report pages

- Sales Overview Dashboard
- Delivery & Reviews
- Machine Learning Risk Way

## Notebook analysis previews

The images below are exported analysis plots, not screenshots of Power BI.

![Notebook analysis output 1](images/notebook-analysis-01.png)

![Notebook analysis output 2](images/notebook-analysis-02.png)

## Repository contents

- [Analysis notebook](analysis/analysis.ipynb): Python data preparation, exploration, modelling and visualization. Saved notebook outputs were cleared from the source file.
- [Power BI report definitions](powerbi-report-source/definition): page and visual layouts exported from the original report. These are for inspection; the semantic model and data must be supplied separately to recreate a working report.

## Data and reproducibility

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The original data is not redistributed.

No row-level datasets, cached Power BI model, saved credentials or local connection files are included. To rerun the notebook, supply the source data it expects and adjust data paths for your environment.
