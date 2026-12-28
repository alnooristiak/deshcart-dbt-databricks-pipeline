# 🛒 DeshCart — End-to-End dbt + Databricks Lakehouse Pipeline

[![Databricks](https://img.shields.io/badge/Databricks-Unity%20Catalog%20%7C%20SQL%20Warehouse-FF3621?style=flat&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![dbt](https://img.shields.io/badge/dbt-Core%201.11+-FF694B?style=flat&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions%20%7C%20DABs-2088FF?style=flat&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**DeshCart** is a production-style, end-to-end **Data Engineering** project modeled around a **Bangladeshi grocery e-commerce platform** (inspired by Chal-Dal style synthetic data). It transforms raw transactional data (`customers`, `orders`, `order_items`, `products`) into a governed, analytics-ready **Medallion Architecture** inside **Databricks Unity Catalog** using **dbt**, orchestrated via **Databricks Asset Bundles (DABs)**, and deployed automatically through **GitHub Actions CI/CD**.

---

## 🏗️ Animated Architecture Diagram

![DeshCart dbt Databricks Animated Architecture](img_resorces/architecture_animated.svg)

---

## ⭐ Star Schema & Data Modeling

![DeshCart Star Schema](docs/star_schema.png)

### Business Problem & Solution

E-commerce teams often struggle with fragmented raw data when trying to answer core business questions:

- _Which Bangladeshi grocery products and categories generate the highest revenue and unit volume?_
- _Who are our repeat customers, and how do we preserve their historical profile changes (email/address)?_
- _What is the monthly average order value (AOV) and order status trend?_

**Solution:** This pipeline establishes a single source of truth using two distinct analytical grains (**Order Grain** vs. **Line-Item Grain**), **Slowly Changing Dimension Type 2 (SCD2)** historical tracking, **incremental Delta loads**, automated **dbt schema tests**, and **Databricks AI/BI dashboards**.

---

## 🧱 Medallion Architecture

| Layer      | Schema             | Materialization           | Models / Assets                                                                                                                       | Purpose                                                                           |
| :--------- | :----------------- | :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| **Bronze** | `workspace.bronze` | Delta Tables (`dbt seed`) | `raw_customers`, `raw_orders`, `raw_order_items`, `raw_products`                                                                      | Raw ingestion of synthetic BD grocery CSV data with explicit column type casting  |
| **Silver** | `workspace.silver` | Views                     | `stg_orders`, `stg_order_items`, `stg_products`, `int_orders_enriched`, `int_order_items_with_product`                                | Cleaning, trimming, renaming, type casting, and multi-table enrichment joins      |
| **Gold**   | `workspace.gold`   | Tables / Snapshots        | `scd_customers` (**SCD Type 2**), `dim_products` (Surrogate Key), `fct_orders` (**Incremental**), `fct_order_items` (**Incremental**) | Business-ready Star Schema for SQL analytics, Databricks Genie, and BI dashboards |

### Key Engineering Highlights

- **SCD Type 2 (`scd_customers`):** Implemented via `dbt snapshot` (`check` strategy) with `dbt_valid_from` and `dbt_valid_to` columns to track historical customer attribute changes without losing prior records.
- **Incremental Fact Tables (`fct_orders`, `fct_order_items`):** Optimized Delta merge strategy using `unique_key` and `is_incremental()` filters to process only new/updated records.
- **Custom Schema Routing Macro:** Overrode dbt's default `generate_schema_name` macro to ensure clean schema names (`bronze`, `silver`, `gold`) without auto-prefixed clutter.
- **Data Quality & Testing:** Automated schema tests (`unique`, `not_null`, `relationships`, `accepted_values`) configured in `_staging_models.yml`, `_intermediate_models.yml`, and `_marts_core.yml`.
- **Analytics Notebook:** Includes `docs/analysis_notebook.ipynb` for answering key business questions with SQL.
- **CI/CD & Infrastructure as Code:** Automated validation and deployment of the Databricks Asset Bundle (`dev` and `prod` targets) on every push via GitHub Actions.

---

## 📸 Project Screenshots & Pipeline Results

### 1. GitHub Actions CI/CD Deployment (Databricks Asset Bundle)

Automated validation and deployment of the `deshcart_dbt_job` bundle to the `prod` target upon pushing to `main`.
![GitHub Actions CI/CD](img_resorces/01_github_actions_cicd.png)

### 2. Databricks Serverless Job Execution

Successful end-to-end orchestration of `deshcart_dbt_pipeline` running `dbt deps`, `seed`, `snapshot`, `run`, and `test` on a Serverless SQL Warehouse.
![Databricks Job Run](img_resorces/02_databricks_job_run.png)

### 3. Unity Catalog — Medallion Architecture

Governed schema separation across `bronze`, `silver`, and `gold` layers inside Databricks Unity Catalog.
![Unity Catalog Medallion](img_resorces/03_unity_catalog_medallion.png)

### 4. Gold Layer SQL Analytics (BD Grocery Dataset)

Revenue and units-sold query against `gold.fct_order_items` showcasing Bangladeshi grocery items (`Rupchanda Soybean Oil`, `Tang`, `Dano Milk Powder`, `Miniket Rice`, `Aarong Dairy`).
![Gold SQL Analytics](img_resorces/04_gold_sql_analytics.png)

### 5. Databricks AI/BI Dashboard

Interactive executive dashboard tracking order volume by status (`delivered`, `shipped`, `processing`, `cancelled`) and daily order date trends.
![Databricks Dashboard](img_resorces/05_databricks_dashboard.png)

### 6. dbt Documentation & Catalog

Auto-generated dbt documentation site covering raw seeds, staging/intermediate views, gold marts, and SCD Type 2 snapshots.
![dbt Docs Catalog](img_resorces/06_dbt_docs_catalog.png)

---

## 📂 Repository Structure

```text
deshcart-dbt-databricks-pipeline/
├── .github/workflows/
│   ├── deploy-bundle-dev.yml       # CI/CD deployment for dev target
│   └── deploy-bundle-prod.yml      # CI/CD deployment for prod target
├── docs/
│   ├── analysis_notebook.ipynb     # SQL business analysis notebook
│   └── star_schema.png             # Dimensional modeling diagram
├── img_resorces/
│   ├── architecture_animated.svg   # Animated end-to-end architecture diagram
│   ├── 01_github_actions_cicd.png
│   ├── 02_databricks_job_run.png
│   ├── 03_unity_catalog_medallion.png
│   ├── 04_gold_sql_analytics.png
│   ├── 05_databricks_dashboard.png
│   └── 06_dbt_docs_catalog.png
├── macros/
│   └── generate_schema_name.sql    # Clean schema naming macro
├── models/
│   ├── staging/
│   │   ├── _staging_models.yml
│   │   ├── stg_order_items.sql
│   │   ├── stg_orders.sql
│   │   └── stg_products.sql
│   ├── intermediate/
│   │   ├── _intermediate_models.yml
│   │   ├── int_order_items_with_product.sql
│   │   └── int_orders_enriched.sql
│   └── marts/core/
│       ├── _exposures.yml
│       ├── _marts_core.yml
│       ├── dim_products.sql
│       ├── fct_order_items.sql
│       └── fct_orders.sql
├── resources/
│   └── dbt_deshcart_job.yml        # Databricks Asset Bundle job definition
├── seeds/
│   ├── raw_customers.csv
│   ├── raw_order_items.csv
│   ├── raw_orders.csv
│   └── raw_products.csv
├── snapshots/
│   └── scd_customers.sql           # SCD Type 2 customer snapshot
├── .gitignore
├── databricks.yml                  # Databricks Asset Bundle root config
├── dbt_project.yml                 # dbt project configuration
├── package-lock.yml
├── packages.yml                    # dbt_utils package dependency
├── profiles.yml.example            # Example dbt-databricks connection profile
└── requirements.txt                # Python dependencies (dbt-core, dbt-databricks)
```

---

## 🚀 How to Run Locally

1. **Clone the repository & set up virtual environment:**

```bash
git clone [https://github.com/alnooristiak/deshcart-dbt-databricks-pipeline.git](https://github.com/alnooristiak/deshcart-dbt-databricks-pipeline.git)
cd deshcart-dbt-databricks-pipeline

python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
```

2. **Configure Databricks Connection:**
   Copy `profiles.yml.example` to `profiles.yml` (never commit `profiles.yml` with real tokens) and fill in your Databricks SQL Warehouse host, HTTP path, catalog (`workspace`), and personal access token.

3. **Run the Pipeline:**

```bash
dbt debug           # Verify Databricks connectivity
dbt deps            # Install dbt_utils package
dbt seed            # Load synthetic BD grocery CSVs into bronze
dbt snapshot        # Build/update scd_customers (SCD Type 2)
dbt run             # Build silver views & gold incremental tables
dbt test            # Execute schema data quality tests
dbt docs generate   # Generate lineage & catalog artifacts
dbt docs serve      # Preview interactive documentation locally
```

---

## ⚙️ CI/CD Setup (GitHub Actions + DABs)

To enable automated deployments in your own fork, configure the following **GitHub Repository Secrets** (`Settings → Secrets and variables → Actions`):

| Secret Name        | Value                                                                         |
| :----------------- | :---------------------------------------------------------------------------- |
| `DATABRICKS_HOST`  | Your Databricks workspace URL (e.g., `https://dbc-xxxx.cloud.databricks.com`) |
| `DATABRICKS_TOKEN` | Your Databricks Personal Access Token (`dapi...`)                             |

---

## 👤 Author

**Al Noor Istiak Mahmud**  
Data Engineering • Cloud • Databricks • dbt

- **GitHub:** [@alnooristiak](https://github.com/alnooristiak)
