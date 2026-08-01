# FoodHub Data Analysis — NYC Restaurants

> Exploratory data analysis of ~1,900 online food-delivery orders in NYC for a food-aggregator business

**Domain:** EDA · Python Foundations  ·  **Language:** Python  ·  **License:** MIT

---

## Business context

The number of restaurants in New York is increasing daily, and students / busy professionals rely heavily on food-delivery apps. FoodHub is a food aggregator that connects customers, restaurants and delivery riders through a single mobile app. The Data Science team wants a fair picture of demand patterns across cuisines, restaurants, days of the week, and cost tiers to enhance the customer experience.

## Objective

Perform end-to-end exploratory data analysis on FoodHub order data: identify top-demand cuisines and restaurants, understand order-cost distribution, weekday vs. weekend behavior, and total delivery-time (food prep + delivery). Deliver actionable business recommendations.

## Approach & techniques

- Univariate & bivariate EDA (histograms, box plots, count plots, heatmaps)
- Grouped aggregations, ranking, and outlier analysis
- Business-rule filtering (e.g. restaurants qualifying for a promotional offer)
- Data-quality checks and missing-value handling

## Tech stack

`Python 3.10+` · `pandas` · `NumPy` · `matplotlib` · `seaborn`

## Repo layout

```
foodhub-eda-nyc/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── foodhub-eda.ipynb
└── data/
    └── README.md
```

## Run it locally

```bash
git clone https://github.com/Sudhanshu311/foodhub-eda-nyc.git
cd foodhub-eda-nyc
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/foodhub-eda.ipynb
```

## About

Part of my portfolio for the **McCombs School of Business — Post Graduate Program in Artificial Intelligence & Machine Learning** (May 2024 – Feb 2025).

See the full [aiml-portfolio index](https://github.com/Sudhanshu311/aiml-portfolio) for all projects, or [my resume](https://sudhanshu311.github.io/resume/) for context.

---

© 2026 Sudhanshu Bhatnagar · Licensed under [MIT](./LICENSE)