# E-Commerce Sales Analysis (Olist, Brazil)

SQL + Python analysis of a public Brazilian e-commerce dataset, built in Google Colab.

## Goal
Find out where revenue comes from (products, places, time) so a business could decide where to focus.

## Data
Olist Brazilian E-Commerce Public Dataset (Kaggle): https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
About 99,000 orders and 112,000 order items, 2016-2018. The data files are not included here, so please download them from Kaggle.

## Tools
Python (pandas, matplotlib), SQL (SQLite, using JOINs, CTEs and window functions), Google Colab.

## Method
- Loaded 5 tables (orders, order items, products, customers, category translations) and checked blanks and duplicates.
- Converted date text to real dates; labelled products without a category as "unknown"; added English category names.
- Loaded everything into SQL and answered each question with a query, then charted the results in Python.
- Revenue = item price (without freight) of delivered orders only (97% of orders), in Brazilian reais (R$).

## Key findings
1. Top 10 product categories make up 62.4% of revenue. Revenue is spread out: the largest, health_beauty, is only 9.3%.
2. Top 5 states make up 73.9% of revenue, and Sao Paulo alone is 38.3%.
3. Monthly revenue grew about 8x from January 2017 (R$112k) to January 2018 (R$925k), then levelled off at roughly R$830k-980k a month through August 2018.
4. 24 November 2017 (Black Friday) had 1,147 orders, about 4.7x an average November day and about 16% of that month's orders.

## Limitations
- Late 2016 months have very few orders, so the trend analysis uses 2017-2018.
- Revenue counts delivered orders only and excludes freight.

## Next steps
- Delivery speed and late deliveries.
- Repeat customers (orders and unique customers are almost equal, so most customers bought once).

## How to run
Download the dataset from Kaggle, upload the CSV files to Colab, then click Runtime > Run all.
