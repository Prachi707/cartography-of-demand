# Cartography of Demand

**Retail sales analysis using the Walmart M5 dataset, Python, SQL, DuckDB and Power BI.**

Cartography of Demand analyses historical retail sales across products, categories, stores and time. It transforms the source data into validated analytical tables and investigates revenue contribution, sales patterns, product concentration and sales variability.

## 1. Business Context

Retail sales data can reveal which products and categories contribute most to revenue, how performance varies between stores, and how recorded sales change over time.

This project uses the Walmart M5 dataset to answer five questions:

1. Which product categories and stores contribute the most estimated revenue?
2. How does weekly and monthly sales performance change over time?
3. How are selling prices associated with recorded sales volume?
4. How concentrated is estimated revenue across the product catalogue?
5. How do recorded sales differ across weekdays, event days and SNAP-indicator days?

The analysis is descriptive and diagnostic. It does not implement demand forecasting or establish causal relationships.

## 2. Dataset

**Source:** [Walmart M5 Forecasting Accuracy Competition - Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy)

The project uses three source files:

| File | Description |
|---|---|
| `sales_train_validation.csv` | Historical daily unit sales by item and store |
| `calendar.csv` | Dates, retail weeks, events and SNAP indicators |
| `sell_prices.csv` | Selling prices by item, store and retail week |

The dataset covers 10 stores across California, Texas and Wisconsin, with 3,049 products across three categories.

Raw competition data is not stored in this repository. It must be downloaded from Kaggle after accepting the competition rules.

## 3. Key Findings

The following findings are based on the project's analytical outputs. Complete-week comparisons exclude the final partial retail week.

| Analysis | Finding |
|---|---|
| Category contribution | Foods accounts for 58.03% of estimated revenue, approximately $108.73M. |
| Geographic contribution | California accounts for 44.88% of estimated revenue, approximately $84.09M. |
| Weekly revenue trend | Estimated revenue increased from $464,215.68 in week 11101 to $908,189.61 in week 11612, approximately 1.96 times the initial value. |
| Product concentration | 1,264 of 3,049 products account for the first 80% of estimated revenue. |
| SNAP comparison | Average units per store-day are higher on SNAP-active days in all three states. This is an observed association, not evidence of causation. |

**Revenue definition:** Estimated revenue is calculated as recorded units sold multiplied by the matched selling price. It is not official accounting revenue, profit or margin.

## 4. Power BI Dashboard

The Power BI report uses analytical datasets exported from DuckDB in Parquet format. It supports exploration of sales performance across the available reporting dimensions.

**Report files:**

- [Interactive Power BI report](powerbi/Cartography_of_Demand.pbix)
- [Static PDF report](powerbi/Cartography_of_Demand.pdf)

The PBIX file is the interactive report. The PDF is a static representation.

## 5. Architecture and Methodology

### Workflow

```text
Walmart M5 CSV Files
        |
        v
Python and DuckDB Ingestion
        |
        v
SQL Transformations
        |
        v
Data Quality Validation
        |
        v
Fact and Dimension Tables
        |
        v
Parquet Exports
        |
        v
Power BI Dashboard
```

### Data ingestion and transformation

The source CSV files are loaded into a local DuckDB database.

The original sales table is stored in wide format, with daily sales represented across columns. SQL transformations reshape the sales data into long format and enrich it with calendar and selling-price information.

Estimated revenue is calculated using recorded unit sales and matched selling prices.

### Dimensional model

The project creates three analytical fact tables.

| Fact table | Grain | Analytical use |
|---|---|---|
| `fact_daily_store` | Store × Date | Daily store-level performance |
| `fact_weekly_item` | Item × Store × Week | Product-level weekly analysis |
| `fact_weekly_store_category` | Store × Category × Week | Weekly category and store analysis |

The model includes five dimensions:

- `dim_date`
- `dim_week`
- `dim_store`
- `dim_product`
- `dim_category`

### Data quality checks

The notebook includes validation checks for:

- Missing values in source and analytical data.
- Duplicate candidate keys and fact-table grain.
- Calendar and selling-price join cardinality.
- Missing selling-price coverage.
- Unmatched foreign keys between fact and dimension tables.
- Source-to-aggregate reconciliation.
- Consistency of aggregated sales and estimated revenue.

### Reporting-period decision

The final observed retail week, `11613`, contains only two observed days. It is excluded from complete-week comparisons to avoid comparing a two-day observation with full seven-day weeks.

The exclusion is applied at the reporting layer. The source data is not modified. The notebook identifies complete weeks using observed date coverage. The Power BI weekly trend excludes the final partial week through a report-level filter.

The decision is documented in [`data_quality_decisions.md`](docs/qa_evidence/data_quality_decisions.md).

## 6. Repository Structure

```text
cartography-of-demand/
│
├── docs/
│   ├── Cartography_Demand_QA_Tracker_v2.xlsx
│   └── qa_evidence/
│       └── data_quality_decisions.md
│
├── notebooks/
│   └── 01_cartography_of_demand.ipynb
│
├── powerbi/
│   ├── Cartography_of_Demand.pbix
│   └── Cartography_of_Demand.pdf
│
├── .gitignore
├── requirements.txt
└── README.md
```

Raw CSV files, the local DuckDB database, generated Parquet exports and credentials are excluded from version control.

## 7. Reproducibility and Setup

### Prerequisites

- Python
- Git
- Kaggle account with access to the M5 competition
- Jupyter Notebook or VS Code
- Power BI Desktop to open the PBIX report

### Step 1: Clone the repository

```bash
git clone https://github.com/Prachi707/cartography-of-demand.git
cd cartography-of-demand
```

### Step 2: Create and activate a virtual environment

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

Dependencies include DuckDB, Pandas, NumPy, Matplotlib, Seaborn and Kaggle.

### Step 4: Configure Kaggle access

Configure Kaggle authentication using the [Kaggle API documentation](https://github.com/Kaggle/kaggle-api).

Accept the M5 competition rules before downloading the files.

### Step 5: Download the source data

Create the expected data directory:

```bash
mkdir data
mkdir data\raw
```

Download and extract the competition data:

```bash
kaggle competitions download -c m5-forecasting-accuracy -p data/raw --unzip
```

The notebook requires these files inside `data/raw/`:

```text
data/
└── raw/
    ├── sales_train_validation.csv
    ├── calendar.csv
    └── sell_prices.csv
```

### Step 6: Run the notebook

Open:

```text
notebooks/01_cartography_of_demand.ipynb
```

Run the notebook from a fresh kernel. Its path configuration supports execution from the project root or the `notebooks` directory.

The notebook creates the local DuckDB database, performs transformations and validation checks, and generates the analytical exports.

### Step 7: Open the Power BI report

Open:

```text
powerbi/Cartography_of_Demand.pbix
```

The report uses the Parquet exports generated by the notebook. Regenerate those exports before refreshing Power BI if the source data or transformation logic changes.

## 8. Limitations

- **Geographical scope:** The dataset contains 10 stores across three states. Findings cannot be generalized to the entire Walmart store network.
- **Historical period:** The observations cover 2011–2016 and do not describe current retail performance.
- **Revenue estimation:** Estimated revenue uses recorded units sold and matched selling prices. It does not represent official financial revenue or profit.
- **Inventory availability:** The dataset does not contain sufficient inventory information to identify stockouts or distinguish zero demand from product unavailability.
- **Customer information:** Customer-level transactions and demographics are unavailable.
- **Profitability:** Product costs and margins are unavailable, so profitability cannot be calculated.
- **Inflation:** Revenue values are nominal and have not been adjusted for inflation.
- **Incomplete final week:** Week `11613` contains only two observed days and is excluded from complete-week comparisons.
- **Causal interpretation:** Event-day and SNAP-indicator comparisons are descriptive. They do not establish that these conditions cause changes in sales.
- **Forecasting:** The project analyses historical sales patterns. It does not train or evaluate a forecasting model.

## Project Resources

| Resource | File |
|---|---|
| Analysis notebook | `notebooks/01_cartography_of_demand.ipynb` |
| Interactive dashboard | `powerbi/Cartography_of_Demand.pbix` |
| Static dashboard report | `powerbi/Cartography_of_Demand.pdf` |
| QA tracker | `docs/Cartography_Demand_QA_Tracker_v2.xlsx` |
| Data quality decisions | `docs/qa_evidence/data_quality_decisions.md` |
