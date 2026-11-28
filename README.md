# Cartography of Demand
### Mapping the patterns behind retail sales

An end-to-end retail analytics project exploring historical sales patterns in Walmart's M5 dataset using SQL, DuckDB, Python and Power BI.

## Project Overview

Retailers need to understand what sells, where it sells, and when demand changes.

This project analyses historical retail sales to investigate product performance, category contribution, store-level differences, price-volume relationships and calendar-related sales patterns.

**Primary business question:**

How can historical sales data help retailers make better decisions about product performance, store operations and inventory planning?

> This project focuses on historical retail analytics. It is not a forecasting implementation, despite using the M5 Forecasting dataset.

## Dataset

**Source:** [Walmart M5 Forecasting - Accuracy (Kaggle)](https://www.kaggle.com/competitions/m5-forecasting-accuracy)

Source files:
- `sales_train_validation.csv`
- `calendar.csv`
- `sell_prices.csv`

Raw datasets are not included in this repository. Download them directly from Kaggle after accepting the competition rules.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| SQL | Data transformation and business analysis |
| DuckDB | Local analytical database |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Power BI | Interactive business dashboards |

## Business Questions

1. How do sales and estimated revenue change over time?
2. Which product categories contribute the most revenue?
3. How does performance vary across stores?
4. How are selling prices associated with sales volume?
5. How concentrated is revenue among the highest-revenue products?
6. Which products have relatively stable or variable weekly demand?
7. How do sales patterns differ across weekdays, events and SNAP indicator days?
8. How complete is the selling-price coverage?

## Data Modelling

The project uses a dimensional modelling approach.

### Fact tables

| Table | Grain |
|---|---|
| `fact_daily_store` | One store per date |
| `fact_weekly_item` | One item per store per week |
| `fact_weekly_store_category` | One store-category combination per week |

### Dimension tables

- `dim_date`
- `dim_week`
- `dim_store`
- `dim_category`
- `dim_product`

## Analytical Methodology

- Data inspection and quality assessment
- SQL-based transformations and aggregations
- Revenue estimation using units sold and matched selling prices
- Weekly, monthly and weekday analysis
- Store and category comparisons
- Price-volume analysis
- Pareto revenue concentration analysis
- Weekly demand variability using coefficient of variation
- Event and SNAP indicator comparisons
- Data validation and reconciliation

## Repository Structure

```text
cartography-of-demand/
│
├── data/
│   ├── raw/
│   ├── warehouse/
│   └── exports/
│
├── notebooks/
│   └── 01_cartography_of_demand.ipynb
│
├── sql/
├── src/
├── powerbi/
├── reports/
│
├── .gitignore
├── requirements.txt
└── README.md
```

Raw data, local databases and generated exports are excluded from Git version control.

## Getting Started

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd cartography-of-demand
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

After accepting the Kaggle competition rules and configuring Kaggle authentication:

```bash
kaggle competitions download -c m5-forecasting-accuracy -p data/raw --unzip
```

### 4. Run the analysis

Open the project notebook using Jupyter or VS Code.

Run the notebook from the project root so its relative paths resolve correctly.

## Important Analytical Limitations

- Estimated revenue depends on available matched selling prices.
- Historical sales do not directly measure unmet customer demand.
- Event and SNAP comparisons are descriptive, not causal.
- Price-volume relationships do not independently establish price elasticity.
- Demand variability is based on historical observations and does not guarantee future behaviour.

## Project Status

- [x] Data exploration and understanding
- [x] SQL transformations and analytical tables
- [x] Business question analysis
- [x] Data validation
- [ ] Power BI dashboard
- [ ] Final findings and recommendations
- [ ] Project documentation and publication

## Objective

The goal is to transform historical retail data into reliable, interpretable business insights that can support better analytical and operational decisions.