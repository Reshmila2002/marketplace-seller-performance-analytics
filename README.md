# Customer Churn Analysis & Customer Intelligence

An end-to-end data analytics project exploring customer churn, subscription behaviour, revenue at risk, and customer-support signals for an OTT-style subscription business. The project combines SQL-based data extraction with Python data cleaning, feature engineering, exploratory analysis, and visualisation to turn customer data into practical retention recommendations.

> **Project type:** Data Analytics / Exploratory Data Analysis (EDA)  
> **Primary tools:** Python, SQL, SQLite, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Objectives](#objectives)
- [Dataset and Data Model](#dataset-and-data-model)
- [Tools and Technologies](#tools-and-technologies)
- [Workflow](#workflow)
- [Key Performance Indicators](#key-performance-indicators)
- [Key Findings](#key-findings)
- [Business Recommendations](#business-recommendations)
- [Repository Contents](#repository-contents)
- [Getting Started](#getting-started)
- [Expected Outputs](#expected-outputs)
- [Limitations and Notes](#limitations-and-notes)
- [Acknowledgements](#acknowledgements)

## Overview

Customer churn occurs when customers stop using a product or service. Understanding who churns, when they leave, and which behaviours are associated with cancellation helps a business prioritise retention activities and protect recurring revenue.

This project analyses customer demographics, subscription information, cancellation records, churn-risk scores, and customer-support interactions. The notebook uses Python and SQLite to combine related tables, prepare the data, calculate business KPIs, and explore churn patterns through charts and summary tables.

The project is intended as a portfolio demonstration of practical data analytics skills. The findings and metrics listed below are those reported in the accompanying project report and should be interpreted in the context of its dataset.

## Business Problem

Subscription businesses depend on customer retention and recurring revenue. A high churn rate can reduce monthly revenue and customer lifetime value (CLTV).

The analysis focuses on three business questions:

- **Who is leaving?** Identify churned customers and customer groups with higher churn rates.
- **What patterns are visible?** Compare churn by contract type, subscription plan, location, cancellation month, and support activity.
- **Where should retention efforts focus?** Quantify reported revenue impact and identify customer segments that may deserve further investigation.

## Objectives

- Retrieve and combine customer, subscription, and support data.
- Clean column names, data types, inconsistent category values, and missing values.
- Create analytical features such as a churn flag, customer tenure, and churn-risk segment.
- Calculate churn and retention metrics, average revenue per user (ARPU), tenure, complaint activity, and revenue at risk.
- Explore relationships between churn, contract type, plan type, location, and support escalations.
- Communicate findings through visualisations and actionable business recommendations.

## Dataset and Data Model

The source materials describe a SQLite database named `customer_churn`, containing three related tables joined using `customerid`.

| Table | Example fields | Purpose |
|---|---|---|
| `db_customer` | `customerid`, `name`, `country`, `state`, `gender`, `dob` | Customer profile and demographic information |
| `db_subscription` | `customerid`, `subscription_start_date`, `renewal_date`, `subscription_type`, `plan_type`, `contract_type`, `cancellation_date`, `monthly_charges`, `cltv`, `churn_score` | Subscription status, plan details, billing, and churn indicators |
| `db_support` | `customerid`, `complaint_date`, `Escalations`, `csat_score`, `comment` | Customer-support activity and satisfaction information |

The notebook also includes an optional setup step that creates a local SQLite database from an Excel workbook named `customer_churn_data_raw.xlsx`, with each worksheet imported as a table.

**Data requirement:** The notebook does not contain the original source dataset itself. You will need the supplied SQLite database or the Excel workbook to run the analysis from the beginning.

## Tools and Technologies

- **Python** — analysis and data-processing logic
- **Jupyter Notebook** — interactive analysis workflow
- **SQLite / `sqlite3`** — relational database access and SQL queries
- **Pandas** — data loading, cleaning, joining, grouping, and pivot tables
- **NumPy** — conditional feature creation and numerical operations
- **Matplotlib** — charts and time-series visualisation
- **Seaborn** — heatmaps and multivariable visualisations

## Workflow

1. **Database connection and extraction**
   - Connect to the SQLite database.
   - Inspect table names and columns.
   - Load each table into a Pandas DataFrame using SQL queries.

2. **Data cleaning**
   - Rename `name` to `customer_name`.
   - Remove unused customer columns such as `interests` and `pincode`.
   - Convert date fields to datetime types.
   - Standardise gender category labels.
   - Fill missing country values using the state-to-country mapping available in the data.
   - Remove support-table duplicates at the customer level after calculating complaint counts.

3. **Feature engineering and data integration**
   - Create `churn_flag`, where a non-null cancellation date indicates churn.
   - Calculate customer tenure in days using the cancellation date, or the current date for customers without a cancellation date.
   - Create `churn_risk` categories from `churn_score`: **Low** (below 50), **Medium** (50 to below 70), and **High** (70 or above).
   - Join customer, subscription, and support information using `customerid`.
   - Export the integrated dataset to `exported_churn_data.csv`.

4. **Exploratory data analysis**
   - Calculate overall churn and retention rates.
   - Compare churn across plan and contract types.
   - Explore cancellation trends over time and differences by state.
   - Calculate revenue and customer-support metrics.
   - Use grouping and pivot tables to summarise results.

5. **Visualisation**
   - Monthly cancellation trend line chart
   - Churn rate by plan type
   - Churn rate by state
   - Correlation heatmaps
   - Pair plots and category comparisons by plan, gender, and churn-risk segment

## Key Performance Indicators

| KPI | Description |
|---|---|
| Churn rate | Percentage of customers marked as churned |
| Retention rate | Percentage of customers not marked as churned |
| Churn by plan / contract | Churn rate within each subscription segment |
| ARPU | Average monthly charges per customer, as calculated in the notebook |
| Average tenure | Average number of days between subscription start and cancellation, or the current date for active customers |
| Revenue at risk | Sum of monthly charges for customers marked as churned in the notebook |
| Escalation rate | Percentage of support records with an escalation indicator of `Y` |
| Average complaints per customer | Complaint count divided by the number of unique customers |
| Escalation–churn correlation | Correlation between the encoded escalation indicator and churn flag |
| Churn-risk segment | Low, medium, or high category derived from the existing churn score |

**Metric interpretation:** In this notebook, “revenue at risk” is calculated by summing monthly charges for churned customers. This is the implementation used in the code and may differ from a forward-looking estimate of revenue at risk among customers who are still active but likely to churn.

## Key Findings

The accompanying PDF report records the following results:

- **Overall churn rate:** 28.6%
- **Retention rate:** 71.4%
- **Monthly-contract churn:** 55.6%
- **Annual-contract churn:** 8.3%
- **Average customer tenure:** 1,451 days
- **ARPU:** 18.8, reported in the source report as Rs 18.8
- **Total revenue:** 395, as reported in the source report
- **Revenue loss attributed to churn:** approximately 74; the portfolio summary specifies 73.94 in monthly recurring revenue (MRR) leakage
- **CLTV lost:** 2,047
- **Reported revenue loss:** 18%
- **Reported concentration:** the report identifies September 2024 as the month with the most churn and Karnataka as the most affected state. It also notes that many churned customers were on the Basic plan.

The report describes monthly-contract churn as approximately 6.7 times the annual-contract rate. These figures are reported results from the accompanying material, not independently validated claims of causation.

## Business Recommendations

Based on the patterns highlighted in the report, the following actions are suggested for further investigation:

1. **Investigate monthly-contract churn.** Review renewal behaviour, pricing sensitivity, and whether suitable annual-plan options could improve retention.
2. **Examine the September 2024 spike.** Check for pricing changes, technical incidents, content changes, or an increase in customer complaints during that period.
3. **Investigate regional differences.** Review customer experience and support records for Karnataka before drawing conclusions about the cause of higher churn.
4. **Prioritise high-risk customers.** Combine churn-risk scores with customer lifetime value and support history to decide which customers should receive retention outreach first.
5. **Review support escalations.** Investigate whether customers with escalated complaints also show higher churn, while treating correlation as an association rather than proof of causation.
6. **Track retention KPIs over time.** Monitor churn rate, contract-level churn, revenue impact, and complaint trends after retention actions are introduced.

These recommendations are hypotheses for business follow-up. The analysis alone does not establish that a specific pricing, support, or competitor action caused churn.

## Repository Contents

Suggested repository layout:

```text
customer-churn-analysis/
├── churn_analysis.ipynb
├── Data Analytics Project -Churn Analysis Report.pdf
├── customer_churn.db                 # or customer_churn_data_raw.xlsx
├── exported_churn_data.csv           # generated by the notebook
└── README.md
```

The notebook and report are the project materials provided. The database, Excel workbook, and CSV are required or generated data files and should be included only if available and appropriate to share. Do not commit confidential customer data or credentials.

## Getting Started

### 1. Clone or download the repository

```bash
git clone <your-repository-url>
cd customer-churn-analysis
```

Replace `<your-repository-url>` with the URL of your repository.

### 2. Install Python dependencies

It is recommended to use a virtual environment.

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the libraries used in the notebook:

```bash
pip install numpy pandas matplotlib seaborn jupyter openpyxl
```

`sqlite3` is part of Python's standard library, so it normally does not need a separate installation.

### 3. Add the source data

Place `customer_churn.db` in the working directory, or provide `customer_churn_data_raw.xlsx` if you want to use the notebook's optional database-creation section.

If using the Excel workbook, check that its worksheet names and columns match the tables and fields expected by the notebook.

### 4. Run the notebook

```bash
jupyter notebook churn_analysis.ipynb
```

Run the cells in order. Confirm that the database or Excel file is in the expected working directory before running the data-import cells.

### 5. Review the outputs

The notebook generates the merged dataset as `exported_churn_data.csv` and displays KPI summaries, pivot tables, and visualisations inline.

## Expected Outputs

- Cleaned customer, subscription, and support data
- A merged churn-analysis DataFrame
- `exported_churn_data.csv`
- Churn and retention KPI summaries
- Segment-level churn comparisons
- Monthly churn trend and other exploratory charts
- Correlation and multivariable visualisations
- Data-backed recommendations for customer-retention analysis

## Limitations and Notes

- The analysis is descriptive and exploratory; it does not train or validate a predictive machine-learning model.
- The reported churn results depend on the supplied dataset and its definitions.
- The notebook's `churn_flag` treats a non-null `cancellation_date` as churn.
- Correlation between escalations and churn does not establish causation.
- The support data is reduced to one row per customer for merging after complaint counts are calculated. This preserves a complaint-count feature but may not represent every support interaction in later analyses.
- The report and notebook may use different conventions for units or revenue calculations. Verify the source data and formulas before using the figures in a business decision or public presentation.
- The notebook contains exploratory and practice SQL examples in addition to the main churn workflow.

## Acknowledgements

This project was developed by following the learning resource **“Churn Analysis and Customer Intelligence” by Rishabh Mishra**. The notebook and accompanying PDF provide the workflow, metric definitions, and reported findings used in this analysis.

- YouTube: https://www.youtube.com/@RishabhMishraOfficial
- LinkedIn: https://www.linkedin.com/in/rishabhnmishra/
- Instagram: https://www.instagram.com/rishabhnmishra/

---

*If you use this project in a portfolio, clearly identify the dataset and learning resource, and describe your own contributions accurately.*
