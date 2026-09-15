[credit-card-fraud-README.md](https://github.com/user-attachments/files/32240291/credit-card-fraud-README.md)
# Credit Card Fraud Monitoring (Alteryx + Tableau)

End to end business intelligence project on ~1.85M credit card transactions: data preparation and feature engineering in Alteryx Designer, feeding an interactive fraud monitoring dashboard in Tableau.

## Live dashboard
Interactive version on Tableau Public: https://public.tableau.com/views/credit-card-fraud-bi/Dashboard

## Overview
The goal was to build a complete BI workflow that a non technical reviewer could use to spot where card fraud concentrates. I chose a public, simulated dataset so no real customer data is involved.

## Data
Public "Credit Card Transactions Fraud Detection" dataset (Sparkov simulated data), files `fraudTrain.csv` and `fraudTest.csv`, ~1.85M rows combined.
Source: https://www.kaggle.com/datasets/kartik2112/fraud-detection
> The raw CSVs are not stored in this repo because of their size. Download them from the link above and place them in a local `Datasets/` folder.

## Data preparation (Alteryx)
- Combined `fraudTrain.csv` and `fraudTest.csv` into one dataset and set correct data types (card number treated as an identifier, not a number).
- Parsed `trans_date_trans_time` and `dob` into proper datetime fields.
- Engineered features: `customer_age` (years between date of birth and transaction), `trans_hour`, `trans_month`, and `amt_band` (Under 50, 50 to 200, 200 to 1000, 1000+).
- Calculated the geographic distance between each cardholder location (`lat`, `long`) and the merchant location (`merch_lat`, `merch_long`).
- Exported a clean dataset (`ccf_clean.csv`) as the source for the dashboard.

## Dashboard (Tableau)
Views built around the `is_fraud` flag:
- KPIs: Overall Fraud Rate, Total Transactions
- Fraud by Category
- Fraud by Hour of day
- Fraud by Amount Band
- Fraud by Distance (cardholder to merchant)
- Fraud by State (map)

## Screenshots
![Alteryx workflow](Screenshots/alteryx_flow.png)
![Fraud dashboard](Screenshots/dashboard.png)

## Tech stack
Alteryx Designer, Tableau

## Files
- `task 1.yxmd` Alteryx workflow
- `task 1.twb` Tableau workbook (see the Tableau Public link above for the live, interactive version)
- `Screenshots/` dashboard and workflow images
