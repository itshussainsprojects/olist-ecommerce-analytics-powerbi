# Olist E-Commerce Analytics

A Brazilian e-commerce case study linking order activity, delivery performance and customer-review risk.

**Portfolio by [Hussain Ali](https://github.com/itshussainsprojects)**

## Project walkthrough

The project joins order, delivery, and review information to identify where fulfilment problems show up in customer feedback. It separates descriptive comparisons from review-risk prediction. The figure below is an original notebook output, not a Power BI screenshot.

![Notebook chart: delivery performance and average reviews](images/notebook-analysis-01.png)

## What it covers

- Summarize order value, freight and category performance.
- Compare delivery times and reviews to identify friction.
- Explore whether order and delivery features are useful for low-review risk classification.

**Models compared:** Logistic regression, random forest and gradient boosting.

## What the analysis found

**Problem.** Revenue alone cannot show whether delivery problems are associated with weaker customer reviews.

**Approach.** Join order and fulfilment tables, engineer delivery features, compare on-time and late orders, then evaluate three low-review classifiers on a stratified 80/20 split. Report views move from sales to fulfilment to model risk.

**Evidence.** In the stored analysis sample, **4,488 orders (8.0%)** were late. Late orders averaged **3.27/5**, versus **4.49/5** for on-time orders. Random Forest scored **0.673 ROC-AUC** for low-review classification. The first operational decision supported by this analysis is to investigate delivery delays; scores are associative and the classifier is exploratory.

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
