# Credit Card Fraud Monitoring (Alteryx + Tableau)

End-to-end BI project on ~1.85M credit card transactions: data preparation and feature engineering in Alteryx Designer, feeding an interactive fraud monitoring dashboard in Tableau.

**[Live dashboard on Tableau Public](https://public.tableau.com/views/credit-card-fraud-bi/Dashboard)**

![Fraud dashboard](Screenshots/dashboard.png)

## Overview

The goal was a complete BI workflow that a non-technical reviewer could use to see where card fraud concentrates. The dataset is public and simulated, so no real customer data is involved.

This dashboard later became the starting point for [fraud-detection-service](https://github.com/eepycloud/fraud-detection-service), a deployed LightGBM model on the same data.

## Data

[Credit Card Transactions Fraud Detection](https://www.kaggle.com/datasets/kartik2112/fraud-detection) (Sparkov simulated data): `fraudTrain.csv` and `fraudTest.csv`, ~1.85M rows combined.

The raw CSVs are too large for the repo. Download them and place them in a local `Datasets/` folder.

## Data preparation (Alteryx)

- Combined both files and set correct data types (card number treated as an identifier, not a number)
- Parsed `trans_date_trans_time` and `dob` into datetime fields
- Engineered `customer_age`, `trans_hour`, `trans_month`, and `amt_band` (Under 50, 50–200, 200–1000, 1000+)
- Calculated the distance between cardholder and merchant locations
- Exported a clean dataset (`ccf_clean.csv`) as the dashboard source

![Alteryx workflow](Screenshots/alteryx_flow.png)

## Dashboard (Tableau)

| View | Shows |
|---|---|
| KPIs | Overall fraud rate, total transactions |
| By category | Which merchant categories carry the most fraud |
| By hour | When in the day fraud happens |
| By amount band | How fraud rate changes with transaction size |
| By distance | Cardholder-to-merchant distance vs. fraud |
| By state | Geographic map of fraud rate |

## Files

| File | Description |
|---|---|
| `credit-card-fraud.yxmd` | Alteryx workflow |
| `credit-card-fraud.twb` | Tableau workbook (live version linked above) |
| `Screenshots/` | Dashboard and workflow images |

## Tech

Alteryx Designer · Tableau
