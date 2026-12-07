# Marketplace Seller Performance Analytics

A data analytics project that examines seller performance, merchandise value, and delivery reliability in the Brazilian e-commerce marketplace using SQL, Python, and Power BI.

The project transforms marketplace order and seller data into seller-level performance measures, identifies high-value sellers with elevated late-delivery rates, and presents the results through interactive Power BI dashboards.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Project Workflow](#project-workflow)
- [Seller Performance Dashboard](#seller-performance-dashboard)
- [Seller Delivery Risk Analysis](#seller-delivery-risk-analysis)
- [Key Results](#key-results)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Running the Python and SQL Workflow](#running-the-python-and-sql-workflow)
- [Using the Power BI Dashboard](#using-the-power-bi-dashboard)
- [Data Definitions and Methodology](#data-definitions-and-methodology)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

---

## Project Overview

E-commerce marketplaces depend on sellers to fulfil customer orders reliably. Differences in seller sales volume, location, and delivery performance can affect the overall customer experience.

This project analyses seller-level activity in the Brazilian E-Commerce Public Dataset by Olist. It combines SQL-based data analysis, Python data processing and validation, and Power BI visualisation to explore:

- Seller distribution and merchandise value across Brazilian states.
- Seller order volume and delivery performance.
- On-time and late seller-order associations.
- Merchandise value associated with late deliveries.
- High-value sellers that meet defined delivery-risk screening criteria.

The main deliverable is a two-page Power BI report:

1. **Seller Performance Overview** – a marketplace-wide view of seller activity, merchandise value, and delivery performance.
2. **Seller Delivery Risk Analysis** – a focused view of sellers selected for further operational review.

The repository also contains exploratory notebooks, SQL analyses, and a Logistic Regression delivery-analysis notebook. The primary focus of this README is the seller performance and delivery-risk dashboard.

## Business Questions

The analysis was designed to answer the following questions:

1. How many sellers are represented in the delivered-order analysis?
2. Which seller states contribute the highest merchandise value?
3. How is merchandise value distributed across seller states?
4. Which sellers have the highest order volumes and merchandise values?
5. What proportion of seller-order associations were delivered late?
6. Which sellers combine meaningful sales activity with a higher late-delivery rate?
7. How much merchandise value is associated with late deliveries among the selected priority sellers?
8. Which sellers should be prioritised for further operational investigation?

## Dataset

### Source

The project uses the **Brazilian E-Commerce Public Dataset by Olist**, a public dataset containing anonymised marketplace transactions and related customer, order, product, payment, review, seller, and geolocation information.

- Dataset: [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Data period: 2016–2018, as covered by the source dataset.

### Source files used

The `data/raw/` directory is organised around the original Olist CSV files:

| File | Description |
|---|---|
| `olist_customers_dataset.csv` | Customer records and customer location identifiers |
| `olist_geolocation_dataset.csv` | Brazilian postcode and geolocation information |
| `olist_orders_dataset.csv` | Order status and order timestamps |
| `olist_order_items_dataset.csv` | Items, seller IDs, prices, and freight values within orders |
| `olist_order_payments_dataset.csv` | Order payment information |
| `olist_order_reviews_dataset.csv` | Customer review records |
| `olist_products_dataset.csv` | Product attributes and category identifiers |
| `olist_sellers_dataset.csv` | Seller identifiers and seller locations |
| `product_category_name_translation.csv` | Product category name translations |

The main seller performance analysis uses the **orders**, **order items**, and **sellers** tables. The other source tables are retained for broader marketplace analysis.

### Data preparation

The Python import workflow loads the CSV files into a local SQLite database. SQL queries then join seller, order-item, and order information to calculate seller-level metrics.

The seller delivery analysis is restricted to delivered orders with valid purchase, actual delivery, and estimated delivery timestamps. This makes it possible to compare actual delivery dates with estimated delivery dates.

> **Data access note:** The repository's `.gitignore` excludes `data/raw/` and `data/processed/`. If those files are not present after cloning the repository, download the source dataset from Kaggle and place the CSV files in `data/raw/` using the filenames listed above. Processed files and the SQLite database can be regenerated using the workflow below.

## Tools and Technologies

| Tool / Technology | Use in this project |
|---|---|
| **Python** | Data import, processing, exporting, and validation |
| **Pandas** | Reading CSV files, querying results into DataFrames, and exporting analytical datasets |
| **SQLite** | Local relational database for the Olist tables |
| **SQL** | Joins, aggregations, CTEs, seller metrics, and risk screening |
| **Power BI Desktop** | Interactive seller performance and delivery-risk dashboards |
| **DAX** | Dashboard measures and calculated risk classifications |
| **Jupyter Notebook** | Data exploration and delivery modelling |
| **Scikit-learn** | Logistic Regression workflow in the delivery-analysis notebook |
| **Matplotlib / Seaborn** | Notebook-based visual exploration |

## Project Workflow

The project follows this sequence:

1. **Collect the source data** – organise the Olist CSV files in `data/raw/`.
2. **Create the local database** – create `marketplace.db` in `data/processed/`.
3. **Import the data** – load the CSV files into SQLite tables.
4. **Explore and query the data** – use SQL to investigate marketplace and seller performance.
5. **Calculate seller metrics** – aggregate order, merchandise, and delivery information at seller level.
6. **Screen delivery risk** – select sellers meeting the documented order-volume, merchandise-value, and late-delivery criteria.
7. **Export dashboard datasets** – create CSV files for Power BI.
8. **Validate the outputs** – check seller counts, duplicate IDs, missing values, order totals, and key calculations.
9. **Build the dashboards** – use the exported data and DAX measures in Power BI.

## Seller Performance Dashboard

The first Power BI page, **Seller Performance Overview**, provides a marketplace-wide view of sellers with eligible delivered orders.

It includes:

- KPI cards for active sellers, total merchandise value, seller-order associations, and weighted late-delivery rate.
- Merchandise value by seller state.
- Merchandise value share by seller state.
- Seller merchandise value compared with late-delivery rate.
- Total merchandise value by seller.
- Weighted late-delivery rate by seller state.
- Seller-order volume by state.
- A seller performance summary table.
- A seller-state slicer for interactive filtering.

The page is intended to help users compare seller activity and delivery performance across states and sellers.

## Seller Delivery Risk Analysis

The second Power BI page, **Seller Delivery Risk Analysis**, focuses on a selected group of sellers that meet all three screening conditions:

- At least **30 delivered orders**.
- At least **R$20,000** in merchandise value.
- A seller late-delivery rate of at least **10%**.

These are analytical screening rules used in this project. They are not official Olist risk labels and do not prove that a seller caused a delivery problem.

The page includes:

- Priority seller count.
- Delayed merchandise value associated with priority sellers.
- Weighted late-delivery rate for priority sellers.
- Late seller-order associations.
- Top high-risk sellers by delayed merchandise value.
- Seller risk screening distribution.
- Priority sellers by state.
- A detailed seller-level table.
- Delivery outcome distribution for priority sellers.

The purpose is to support further investigation and prioritisation. It is not an automated seller penalty or a definitive assessment of seller fault.

## Key Results

The figures below are calculated from the processed seller datasets included in the project archive.

### Seller performance overview

| Metric | Result |
|---|---:|
| Sellers in the dashboard dataset | 2,970 |
| Seller-order associations | 97,811 |
| Merchandise value | R$13,220,248.93 |
| Late seller-order associations | 7,844 |
| On-time seller-order associations | 89,967 |
| Weighted late-delivery rate | 8.02% |
| Seller states represented | 22 |

### Priority seller group

| Metric | Result |
|---|---:|
| Priority sellers | 42 |
| Seller-order associations | 16,093 |
| Late seller-order associations | 1,891 |
| Weighted late-delivery rate | 11.75% |
| Merchandise value | R$2,454,494.43 |
| Delayed merchandise value | R$304,864.64 |

**Interpretation:** The 42 priority sellers were selected using the three screening conditions described above. Within this group, 1,891 of 16,093 seller-order associations were late, giving a weighted late-delivery rate of 11.75%.

The delayed merchandise value is the value of item prices associated with late seller-order associations under the project's calculation. It should not be interpreted as confirmed financial loss, compensation, or money owed.

## Repository Structure

```text
marketplace-seller-performance-analytics/
│
├── data/
│   ├── raw/
│   │   ├── olist_customers_dataset.csv
│   │   ├── olist_geolocation_dataset.csv
│   │   ├── olist_orders_dataset.csv
│   │   ├── olist_order_items_dataset.csv
│   │   ├── olist_order_payments_dataset.csv
│   │   ├── olist_order_reviews_dataset.csv
│   │   ├── olist_products_dataset.csv
│   │   ├── olist_sellers_dataset.csv
│   │   └── product_category_name_translation.csv
│   │
│   └── processed/
│       ├── marketplace.db
│       ├── seller_dashboard_data.csv
│       ├── seller_risk_analysis.csv
│       └── delivery_model_data.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 01_data_exploration_backup.ipynb
│   ├── 02_delivery_logistic_regression.ipynb
│   └── 03_customer_retention_analysis.ipynb
│
├── powerbi/
│   ├── Marketplace_Seller_Dashboard.pbix
│   ├── Marketplace_Seller_Dashboard.pdf
│   └── Marketplace_Seller_Dashboard_Enhanced.pbix
│
├── reports/
│   ├── Marketplace_Business_Insights_Report.pdf
│   ├── customer_retention_heatmap.png
│   └── customer_retention_kpis.csv
│
├── sql/
│   ├── 01_basic_queries.sql
│   ├── 02_business_analysis.sql
│   ├── 03_monthly_growth.sql
│   ├── 04_growth_insights.sql
│   ├── 05_cancellation_analysis.sql
│   ├── 06_customer_location.sql
│   ├── 07_customer_market_share.sql
│   ├── 08_verify_market_share.sql
│   ├── 09_repeat_customers.sql
│   ├── 10_purchase_frequency.sql
│   ├── 11_customer_cohort_retention.sql
│   ├── 12_seller_revenue.sql
│   ├── 13_seller_concentration.sql
│   ├── 14_seller_state_performance.sql
│   ├── 15_seller_state_share.sql
│   ├── 16_seller_delivery_performance.sql
│   ├── 17_seller_risk_analysis.sql
│   ├── 18_seller_risk_prioritization.sql
│   └── 19_seller_dashboard_data.sql
│
├── src/
│   ├── setup_database.py
│   ├── import_data.py
│   ├── run_sql.py
│   ├── export_seller_dashboard.py
│   ├── export_seller_risk.py
│   ├── seller_risk_summary.py
│   ├── verify_database.py
│   ├── verify_monthly_orders.py
│   ├── verify_seller_dashboard.py
│   ├── verify_seller_share.py
│   └── verify_monthly_orders.py
│
├── .gitignore
└── README.md
```

The `data/` files shown above are generated or downloaded data assets. They may not be present in a fresh Git clone because the repository's `.gitignore` excludes the raw and processed data directories.

## Getting Started

### Prerequisites

Install the following:

- Python 3.10 or later (the project does not specify a pinned Python version).
- Git, if cloning the repository.
- Power BI Desktop to open and interact with the `.pbix` dashboard files.
- A Kaggle account or another permitted way to download the Olist dataset if the raw CSV files are not included.

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd marketplace-seller-performance-analytics
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the actual URL of your GitHub repository.

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

### 3. Install Python packages

```bash
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter ipykernel
```

SQLite is accessed through Python's standard-library `sqlite3` module, so a separate `pip install sqlite3` is not required.

### 4. Prepare the data folders

Ensure these folders exist:

```text
data/raw/
data/processed/
```

If necessary, create them from the project root in PowerShell:

```powershell
New-Item -ItemType Directory -Force data\raw, data\processed
```

Download the Olist dataset and place the nine CSV files listed in the [Dataset](#dataset) section inside `data/raw/`.

## Running the Python and SQL Workflow

### Important: check the project path in the Python scripts

Several scripts in `src/` currently define the project directory using this Windows-specific path:

```python
project_folder = Path(
    r"C:\DataAnalytics\Marketplace-Intelligence"
)
```

Before running those scripts on another computer, change that path to the actual location of your cloned project. For example:

```python
project_folder = Path(
    r"D:\DataAnalytics\marketplace-seller-performance-analytics"
)
```

Use the same correct project location in the relevant scripts. The scripts use this path to locate `data/`, `sql/`, and output files.

### 1. Create the SQLite database

From the project root:

```bash
python src/setup_database.py
```

This creates `data/processed/marketplace.db`.

### 2. Import the raw CSV files

```bash
python src/import_data.py
```

The import script loads the source CSV files into SQLite tables. The table names used by the script are:

- `customers`
- `orders`
- `order_items`
- `order_payments`
- `order_reviews`
- `products`
- `sellers`
- `geolocation`
- `category_translation`

### 3. Verify the database

```bash
python src/verify_database.py
```

This lists the database tables and reports the row count for each table.

### 4. Export the seller dashboard dataset

```bash
python src/export_seller_dashboard.py
```

This executes `sql/19_seller_dashboard_data.sql` and exports the seller-level result to:

```text
data/processed/seller_dashboard_data.csv
```

### 5. Export the seller risk dataset

```bash
python src/export_seller_risk.py
```

This executes `sql/18_seller_risk_prioritization.sql` and exports the selected sellers to:

```text
data/processed/seller_risk_analysis.csv
```

### 6. Verify the seller dashboard data

```bash
python src/verify_seller_dashboard.py
```

The verification script checks seller counts, duplicate seller IDs, missing values, late-order counts, order-total consistency, and summary KPIs.

Additional verification scripts are available:

```bash
python src/verify_seller_share.py
python src/verify_monthly_orders.py
python src/seller_risk_summary.py
```

### Running SQL files

The SQL analyses are stored in the `sql/` directory and can be opened and executed using a SQLite-compatible database tool, such as DB Browser for SQLite.

The `src/run_sql.py` script currently points specifically to `18_seller_risk_prioritization.sql`; it is not a general command-line SQL runner. Update its `sql_file` variable if you want it to execute a different SQL file.

## Using the Power BI Dashboard

1. Open Power BI Desktop.
2. Open `powerbi/Marketplace_Seller_Dashboard_Enhanced.pbix` (or the other supplied `.pbix` file).
3. If Power BI reports that a data source cannot be found, update the file path for the relevant CSV source to the location of `data/processed/seller_dashboard_data.csv` or the relevant processed dataset.
4. Select **Apply changes** or refresh the data when prompted.
5. Navigate between **Seller Performance Overview** and **Seller Delivery Risk Analysis** using the page tabs or the report's navigation buttons.
6. Use the seller-state slicer and visual interactions to explore the data.

A PDF export is also available at `powerbi/Marketplace_Seller_Dashboard.pdf` for viewing the report without opening Power BI Desktop.

## Data Definitions and Methodology

### Seller-order association

An order may contain items from more than one seller. For seller-level analysis, the project associates an order with each seller that supplied items in that order.

Therefore, the total of seller-order associations is not necessarily the same as the number of unique marketplace orders. The same marketplace order can contribute to more than one seller's order count.

### Delivered orders included in the dashboard

The seller dashboard SQL uses delivered orders with non-null purchase, actual delivery, and estimated delivery timestamps. Orders that do not meet these conditions are excluded from the delivery calculations.

### Late delivery

A seller-order association is classified as late when:

```text
Actual delivery date > Estimated delivery date
```

The comparison is performed using SQLite date calculations.

### Late-delivery rate

For each seller:

```text
Late Delivery Rate (%) =
    Late Seller-Order Associations
    / Total Seller-Order Associations
    × 100
```

The overall weighted late-delivery rate is calculated from the total late seller-order associations divided by the total seller-order associations, rather than by taking a simple average of seller percentages.

### Merchandise value

The dashboard's merchandise value is calculated from the `price` field in `order_items`. Freight value is stored and analysed separately.

### Delayed merchandise value

The seller risk query sums item prices associated with late seller-order associations. This is an exposure indicator used for prioritisation; it is not a confirmed monetary loss.

### Priority seller screening

A seller is included in the priority group when all of the following are true:

```text
Total Orders >= 30
Merchandise Value >= R$20,000
Late Delivery Rate >= 10%
```

The thresholds are project-defined analytical assumptions. They can be changed in `sql/18_seller_risk_prioritization.sql` if a different screening policy is required.

### Logistic Regression notebook

`notebooks/02_delivery_logistic_regression.ipynb` contains a separate delivery-analysis workflow using Logistic Regression. It uses the prepared file `data/processed/delivery_model_data.csv` and examines delivery outcomes using features including delivery route, customer state, and purchase month. The notebook includes chronological training/testing and validation comparisons, including a class-balanced model.

The notebook is an analytical experiment, not a deployed prediction service. The prepared modelling CSV is expected to exist before running the notebook, and the notebook currently contains a machine-specific project path that must be updated.

## Limitations

- The analysis uses historical data from the Olist dataset and does not represent current marketplace operations.
- Only eligible delivered orders with the required timestamps are included in the seller delivery calculations.
- Seller-order associations are used for seller-level analysis; they should not be confused with unique marketplace orders.
- The priority seller thresholds are analytical choices made for this project, not official Olist classifications.
- A late delivery does not, by itself, establish that the seller was responsible. Other parts of the fulfilment process may contribute to delays.
- Delayed merchandise value is not equivalent to confirmed financial loss.
- The Logistic Regression notebook is exploratory and should not be treated as a production-ready delivery prediction system.
- Some Python scripts use a fixed local Windows project path and require updating before they can run on another machine.
- Power BI data-source paths may need to be refreshed or changed when the project is opened on another computer.

## Future Improvements

Potential next steps include:

- Replace machine-specific file paths with project-relative paths.
- Add a `requirements.txt` file with tested dependency versions.
- Add automated tests for SQL outputs and data-quality checks.
- Improve the delivery-risk model with additional features and more complete model evaluation.
- Add dashboard screenshots to the repository for easier preview on GitHub.
- Document the Power BI DAX measures in a separate technical note.
- Add a reproducible setup script that prepares the database and dashboard datasets in one run.

## Acknowledgements

- **Dataset:** Olist – [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
- **Tools:** Python, SQLite, SQL, Pandas, Scikit-learn, and Microsoft Power BI.

The dataset is used for educational and analytical purposes. Please refer to the original dataset page for its terms and conditions.

## Author

**Reshmila Erandi**

Undergraduate Data Analytics Portfolio Project

- GitHub: [Reshmila2002](https://github.com/Reshmila2002)
- LinkedIn: [Reshmila Erandi](https://linkedin.com/in/reshmilaerandi/)

---

*This project is intended for learning, portfolio demonstration, and exploratory business analysis.*
