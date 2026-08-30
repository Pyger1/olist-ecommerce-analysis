# Brazilian E-Commerce Analysis (Olist)

[Русская версия](README.ru.md)

Author: Vadim Kazakov

## About the project

This is an end to end analysis of the Olist Brazilian E-Commerce dataset, about 100k real orders placed between 2016 and 2018. The data comes in nine separate CSV tables, so most of the work is loading it with the right types, cleaning the review text, and joining the tables without breaking the numbers. On top of that base I look at customer segmentation, cohort retention, delivery times against the promised date, order timing, and daily revenue with its anomalies. The notebook closes with a small classification task in scikit-learn that predicts whether an order will arrive late, using only the information known at the moment the order is placed.

## Main findings

- Revenue grew steadily through 2017. The biggest single day was Black Friday, 24 November 2017, at about 152,700 BRL, against a normal day closer to 30,000.
- A late delivery is expensive. The average review score is about 4.3 when the order arrives on time and about 2.4 when it is late.
- High freight cost also lines up with worse reviews. Cheap freight lines up with 5 star reviews more than any other score.
- About 8% of delivered orders arrived after the promised date. The slowest states are in the north of Brazil, far from the main distribution centers.
- Logistics, not the product, looks like the main lever for customer satisfaction in this dataset.

## A few charts

Daily revenue, review score against SLA, and freight cost against review score, in one view:

![Dashboard with daily revenue, review score by SLA and freight cost by review score](images/dashboard.png)

Retention by cohort month. The drop after month 0 is steep, this is a marketplace people buy from once:

![Cohort retention heatmap](images/cohort-retention.png)

The five slowest states by median delivery time, all of them in the north:

![Delivery time by state](images/delivery-time-by-state.png)

## What the analysis covers

1. Imports
2. Load orders with the right types
3. Save memory with category
4. Load the rest of the tables
5. NumPy warm-up: loops vs vectors
6. Clean the review text
7. Build one core table, and catch a merge trap
8. RFM segmentation
9. Category sales by state
10. Cohort retention
11. Delivery time and SLA
12. When people order: weekday and hour
13. Daily revenue: baseline and anomalies
14. Lag features without leaking the future
15. One dashboard, three views
16. Predicting delivery delay with sklearn

## Tech stack

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

## Data

The raw CSV files are not in this repository. Download them from Kaggle:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Unzip the archive and put the CSV files in the same folder as the notebook. The notebook reads these six files:

- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_products_dataset.csv`
- `olist_customers_dataset.csv`
- `product_category_name_translation.csv`

## How to run

```bash
git clone <this repository>
cd <repository folder>

python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# put the Kaggle CSV files here, next to the notebook
jupyter notebook olist_ecommerce_analysis.ipynb
```

Then run the cells from top to bottom. Section 16 trains a random forest on about 110k rows, so it takes a minute or two.
