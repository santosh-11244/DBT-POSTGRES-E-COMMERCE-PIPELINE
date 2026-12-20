Welcome to your new dbt project!

### Using the starter project

Try running the following commands:
- dbt run
- dbt test


### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices


# E-Commerce End-to-End Data Engineering Pipeline (Docker + PostgreSQL + dbt)

A containerized data engineering pipeline built with **Docker**, **PostgreSQL 15**, and **dbt (Data Build Tool)**. It transforms raw, messy e-commerce sales data into a validated **Medallion Architecture** and **Star Schema** with incremental upserts, metadata-driven SQL generation, reusable Jinja macros, and SCD Type-2 history tracking.

---

# E-Commerce End-to-End Data Engineering Pipeline (Docker + PostgreSQL + dbt)

![dbt CI Pipeline](https://github.com)

A containerized data engineering pipeline built with **Docker**, **PostgreSQL 15**, and **dbt (Data Build Tool)**. It transforms raw, messy e-commerce sales data into a validated **Medallion Architecture** and **Star Schema** with incremental upserts (`MERGE`), metadata-driven SQL generation, reusable Jinja macros, SCD Type-2 history tracking, and automated CI/CD via GitHub Actions.

---

## Architecture Overview

```text
ecommerce_sales.csv (Seed)
        │
        ▼
┌───────────────────┐
│   BRONZE LAYER    │  bronze_ecomm (View: Raw ingestion)
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│   SILVER LAYER    │  silver_ecomm (Incremental Table: Deduplicated, cleaned, standardized)
└────┬────┬────┬────┘
     │    │    │
     │    │    └──────────────────────────────┐
     ▼    ▼                                   ▼
┌─────────────┐ ┌──────────────┐      ┌───────────────┐
│dim_customers│ │ dim_products │      │  gold_ecomm   │ (Aggregated Monthly KPI Mart)
└──────┬──────┘ └──────┬───────┘      └───────────────┘
       │               │
       ▼               ▼
┌─────────────┐ ┌──────────────┐
│snap_customer│ │snap_products │  (SCD Type-2 History Snapshots)
└─────────────┘ └──────────────┘
       │               │
       └───────┬───────┘
               ▼
       ┌───────────────┐
       │  fct_orders   │  (Incremental Fact Table via Metadata-Driven Jinja Loop)
       └───────────────┘
```

---

## Project Structure

```text
e_commerce/
├── .github/
│   └── workflows/
│       └── dbt_ci.yml                  # Automated GitHub Actions CI pipeline
├── .gitignore                          # Excludes profiles.yml, target/, logs/, .venv/
├── docker-compose.yml                  # Defines dbt_postgres and dbt containers
├── Dockerfile                          # Custom dbt-postgres image setup
└── dbt_project/
    ├── .dbt/
    │   └── profiles.yml                # PostgreSQL connection profile (host: postgres)
    └── dbt_ecomm/
        ├── dbt_project.yml             # dbt project configuration
        ├── seeds/
        │   └── ecommerce_sales.csv     # Raw e-commerce dataset (10,000 rows)
        ├── macros/
        │   └── ecomm_macros.sql        # Reusable Jinja macros (dates, revenue, incremental filter)
        ├── snapshots/
        │   ├── snap_customers.sql      # SCD Type-2 snapshot for customer attributes
        │   └── snap_products.sql       # SCD Type-2 snapshot for product prices
        └── models/
            ├── schema.yml              # Data quality & foreign-key relationship tests
            ├── bronze/
            │   └── bronze_ecomm.sql    # Raw view over seeded data
            ├── silver/
            │   └── silver_ecomm.sql    # Cleaned incremental upsert model
            └── gold/
                ├── dim_customers.sql   # Customer dimension table
                ├── dim_products.sql    # Product dimension table
                ├── fct_orders.sql      # Metadata-driven incremental fact table
                └── gold_ecomm.sql      # Monthly revenue & order KPI summary table
```

---

## Automated CI/CD (GitHub Actions)

Every push or pull request to `main` or `master` triggers the **dbt CI Pipeline** (`.github/workflows/dbt_ci.yml`), which:
1. Spins up a health-checked **PostgreSQL 15** service container.
2. Generates a temporary `profiles.yml` inside the isolated GitHub runner.
3. Executes `dbt debug` and `dbt build --full-refresh` to validate all seeds, incremental models, SCD Type-2 snapshots, and data quality tests automatically.

---

## Core Data Engineering Concepts Implemented

1. **Containerized ELT (Docker):** Isolates PostgreSQL and dbt inside reproducible Linux containers on a shared Docker network (`dbt_network`), eliminating local OS dependency conflicts.
2. **Medallion Architecture:**
   * **Bronze:** Raw, unaltered mirror of source data (`view`) for traceability.
   * **Silver:** Cleaned, deduplicated, type-cast, and validated records (`table`).
   * **Gold:** Business-ready Star Schema (`dim_*`, `fct_*`) and aggregated KPI marts.
3. **Incremental Load & Upsert (`MERGE`):** Uses `materialized='incremental'`, `unique_key='transaction_id'`, and `incremental_strategy='merge'` to **update** existing records and **insert** new ones without rebuilding entire historical tables.
4. **Reusable Jinja Macros:** Encapsulates repeated SQL logic (date regex normalization, revenue calculation, incremental watermark filtering) into parameterized functions under `macros/`.
5. **Metadata-Driven Pipelines:** Uses a Jinja dictionary (`configs`) and `{% for %}` loops to dynamically generate `SELECT` columns and `LEFT JOIN` clauses from metadata rather than hardcoding repetitive SQL.
6. **Star Schema Modeling:** Separates descriptive attributes into **Dimension tables** (`dim_customers`, `dim_products`) and transactional metrics into a central **Fact table** (`fct_orders`) for fast BI slicing.
7. **SCD Type-2 Snapshots:** Uses `strategy='check'` to automatically track historical attribute changes (like price or country updates) with `dbt_valid_from` and `dbt_valid_to` timestamps.
8. **Automated Data Quality Tests:** Enforces `unique`, `not_null`, `accepted_values`, and `relationships` (foreign-key referential integrity) checks in `schema.yml`.
9. **Continuous Integration (GitHub Actions):** Runs end-to-end builds against a live PostgreSQL container on every commit to prevent broken SQL from merging.

---

## Quick-Start PowerShell Commands (Docker Setup)

### Prerequisites
* **Docker Desktop** installed and running.

### 1. Daily Startup (Docker + PostgreSQL)
```powershell
# Launch Docker Desktop (if not already running)
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"

# Start only the PostgreSQL database container
docker compose up -d dbt_postgres

# Verify container is running
docker ps
```

### 2. Configure Local `dbt_project/.dbt/profiles.yml`
Ensure your local `profiles.yml` points to the internal Docker service name `postgres`:
```yaml
dbt_ecomm:
  target: dev
  outputs:
    dev:
      type: postgres
      host: postgres
      user: dbt_user
      password: <your_password>
      port: 5432
      dbname: e-comm
      schema: dev_schema
      threads: 4
```

### 3. Run dbt Pipeline (Seeds, Models, Snapshots & Tests)
```powershell
# Full rebuild (first-time setup or schema changes)
docker compose run --rm dbt build --full-refresh --project-dir dbt_ecomm

# Incremental build (processes only new/updated records)
docker compose run --rm dbt build --project-dir dbt_ecomm

# Run individual dbt commands
docker compose run --rm dbt run --project-dir dbt_ecomm
docker compose run --rm dbt snapshot --project-dir dbt_ecomm
docker compose run --rm dbt test --project-dir dbt_ecomm
```

### 4. Query PostgreSQL (`psql`)
```powershell
# Disable pager permanently so wide outputs never pause at ':'
docker exec dbt_postgres sh -c "echo '\pset pager off' > /root/.psqlrc"

# Quick one-line queries from PowerShell
docker exec -t dbt_postgres psql -U dbt_user -d e-comm -c "SELECT * FROM dev_schema.gold_ecomm LIMIT 10;"
docker exec -t dbt_postgres psql -U dbt_user -d e-comm -c "SELECT * FROM dev_schema.fct_orders LIMIT 10;"
docker exec -t dbt_postgres psql -U dbt_user -d e-comm -c "SELECT * FROM snapshots.snap_products LIMIT 10;"

# Interactive psql session (type \q to exit)
docker exec -it dbt_postgres psql -U dbt_user -d e-comm
```

### 5. View Interactive Lineage Graph & Docs
```powershell
# Generate docs & serve on http://localhost:8080 (Ctrl + C to stop)
docker compose run --rm dbt docs generate --project-dir dbt_ecomm
docker compose run --rm -p 8080:8080 dbt docs serve --project-dir dbt_ecomm --port 8080 --host 0.0.0.0
```

### 6. Push Updates to GitHub
```powershell
git status
git add .
git commit -m "Update dbt models, CI workflow, and README"
git push
```

---

## Complete SQL, Macro, Snapshot & Test Code

### 1. Reusable Macros (`macros/ecomm_macros.sql`)
```sql
{% macro calculate_total_amount(quantity_col, price_col) %}
    ROUND(({{ quantity_col }}::INTEGER * {{ price_col }}::NUMERIC(10, 2)), 2)
{% endmacro %}

{% macro clean_date_string(date_col) %}
    TO_DATE(
        REGEXP_REPLACE(TRIM({{ date_col }}::TEXT), '[^0-9]+', '-', 'g'),
        'YYYY-MM-DD'
    )
{% endmacro %}

{% macro incremental_date_filter(filter_col, target_col=none, lookback_days=0) %}
    {% set target_column = target_col if target_col is not none else filter_col.split('.')[-1] %}
    {% if is_incremental() %}
        WHERE {{ filter_col }} >= (
            SELECT COALESCE(MAX({{ target_column }}), '1900-01-01'::DATE) - INTERVAL '{{ lookback_days }} days'
            FROM {{ this }}
        )
    {% endif %}
{% endmacro %}
```

### 2. Bronze Layer (`models/bronze/bronze_ecomm.sql`)
```sql
{{ config(materialized='view') }}

SELECT *
FROM {{ ref('ecommerce_sales') }}
```

### 3. Silver Layer (`models/silver/silver_ecomm.sql`)
```sql
{{
    config(
        materialized='incremental',
        unique_key='transaction_id',
        incremental_strategy='merge'
    )
}}

WITH raw_data AS (
    SELECT *
    FROM {{ ref('bronze_ecomm') }}
),

deduplicated AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY transaction_id
               ORDER BY order_date
           ) AS row_num
    FROM raw_data
    WHERE transaction_id IS NOT NULL
),

cleaned AS (
    SELECT
        TRIM(transaction_id) AS transaction_id,
        {{ clean_date_string('order_date') }} AS order_date,
        COALESCE(NULLIF(TRIM(customer_id), ''), 'UNKNOWN') AS customer_id,
        COALESCE(NULLIF(TRIM(customer_name), ''), 'Unknown Customer') AS customer_name,
        UPPER(TRIM(country)) AS country,
        TRIM(product_id) AS product_id,
        INITCAP(TRIM(product_category)) AS product_category,
        quantity::INTEGER AS quantity,
        price::NUMERIC(10, 2) AS price,
        {{ calculate_total_amount('quantity', 'price') }} AS total_amount,
        TRIM(payment_method) AS payment_method,
        INITCAP(TRIM(order_status)) AS order_status
    FROM deduplicated
    WHERE row_num = 1
),

valid_records AS (
    SELECT *
    FROM cleaned
    WHERE quantity > 0
      AND price > 0
      AND order_date <= CURRENT_DATE
      AND country IN ('US', 'UK', 'CA', 'DE', 'FR', 'IN', 'AU')
)

SELECT *
FROM valid_records
{{ incremental_date_filter('order_date') }}
```

### 4. Gold Layer — Customer Dimension (`models/gold/dim_customers.sql`)
```sql
{{ config(materialized='table') }}

WITH silver_orders AS (
    SELECT *
    FROM {{ ref('silver_ecomm') }}
),

ranked_customers AS (
    SELECT
        customer_id,
        customer_name,
        country,
        order_date,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC
        ) AS rn
    FROM silver_orders
),

customer_dates AS (
    SELECT
        customer_id,
        MIN(order_date) AS first_order_date,
        MAX(order_date) AS last_order_date
    FROM silver_orders
    GROUP BY customer_id
)

SELECT
    r.customer_id,
    r.customer_name,
    r.country,
    d.first_order_date,
    d.last_order_date
FROM ranked_customers r
JOIN customer_dates d
    ON r.customer_id = d.customer_id
WHERE r.rn = 1
```

### 5. Gold Layer — Product Dimension (`models/gold/dim_products.sql`)
```sql
{{ config(materialized='table') }}

WITH silver_orders AS (
    SELECT *
    FROM {{ ref('silver_ecomm') }}
),

ranked_products AS (
    SELECT
        product_id,
        product_category,
        price AS unit_price,
        ROW_NUMBER() OVER (
            PARTITION BY product_id
            ORDER BY order_date DESC
        ) AS rn
    FROM silver_orders
)

SELECT
    product_id,
    product_category,
    unit_price
FROM ranked_products
WHERE rn = 1
```

### 6. Gold Layer — Metadata-Driven Fact Table (`models/gold/fct_orders.sql`)
```sql
{{
    config(
        materialized='incremental',
        unique_key='transaction_id',
        incremental_strategy='merge'
    )
}}

{% set configs = [
    {
        "table": ref('silver_ecomm'),
        "alias": "s",
        "columns": [
            "transaction_id",
            "order_date",
            "payment_method",
            "order_status",
            "quantity",
            "price AS unit_price_at_sale",
            "total_amount"
        ]
    },
    {
        "table": ref('dim_customers'),
        "alias": "c",
        "columns": [
            "customer_id",
            "customer_name",
            "country"
        ],
        "join_condition": "s.customer_id = c.customer_id"
    },
    {
        "table": ref('dim_products'),
        "alias": "p",
        "columns": [
            "product_id",
            "product_category"
        ],
        "join_condition": "s.product_id = p.product_id"
    }
] %}

SELECT
    {% for config in configs %}
        {% set outer_last = loop.last %}
        {% for col in config['columns'] %}
            {{ config['alias'] }}.{{ col }}{% if not (loop.last and outer_last) %},{% endif %}
        {% endfor %}
    {% endfor %}
FROM {{ configs[0]['table'] }} AS {{ configs[0]['alias'] }}
{% for config in configs[1:] %}
LEFT JOIN {{ config['table'] }} AS {{ config['alias'] }}
    ON {{ config['join_condition'] }}
{% endfor %}

{{ incremental_date_filter('s.order_date') }}
```

### 7. Gold Layer — Aggregated KPI Summary (`models/gold/gold_ecomm.sql`)
```sql
{{ config(materialized='table') }}

WITH silver_orders AS (
    SELECT *
    FROM {{ ref('silver_ecomm') }}
)

SELECT
    DATE_TRUNC('month', order_date)::DATE AS order_month,
    country,
    product_category,
    order_status,
    COUNT(DISTINCT transaction_id) AS total_orders,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(quantity) AS total_units_sold,
    ROUND(SUM(total_amount), 2) AS gross_revenue,
    ROUND(
        SUM(CASE WHEN order_status = 'Completed' THEN total_amount ELSE 0 END),
        2
    ) AS net_completed_revenue,
    ROUND(
        SUM(CASE WHEN order_status IN ('Cancelled', 'Returned') THEN total_amount ELSE 0 END),
        2
    ) AS lost_revenue,
    ROUND(AVG(total_amount), 2) AS avg_order_value
FROM silver_orders
GROUP BY
    DATE_TRUNC('month', order_date)::DATE,
    country,
    product_category,
    order_status
ORDER BY
    order_month DESC,
    gross_revenue DESC
```

### 8. SCD Type-2 Snapshots (`snapshots/snap_customers.sql` & `snapshots/snap_products.sql`)
```sql
-- snapshots/snap_customers.sql
{% snapshot snap_customers %}

{{
    config(
      target_schema='snapshots',
      unique_key='customer_id',
      strategy='check',
      check_cols=['customer_name', 'country'],
      invalidate_hard_deletes=True
    )
}}

SELECT
    customer_id,
    customer_name,
    country
FROM {{ ref('dim_customers') }}

{% endsnapshot %}
```

```sql
-- snapshots/snap_products.sql
{% snapshot snap_products %}

{{
    config(
      target_schema='snapshots',
      unique_key='product_id',
      strategy='check',
      check_cols=['product_category', 'unit_price'],
      invalidate_hard_deletes=True
    )
}}

SELECT
    product_id,
    product_category,
    unit_price
FROM {{ ref('dim_products') }}

{% endsnapshot %}
```

### 9. Data Quality & Relationship Tests (`models/schema.yml`)
```yaml
version: 2

models:
  - name: silver_ecomm
    description: "Cleaned, deduplicated e-commerce transactions"
    columns:
      - name: transaction_id
        tests:
          - unique
          - not_null
      - name: order_date
        tests:
          - not_null
      - name: customer_id
        tests:
          - not_null
      - name: country
        tests:
          - not_null
          - accepted_values:
              arguments:
                values: ['US', 'UK', 'CA', 'DE', 'FR', 'IN', 'AU']
      - name: order_status
        tests:
          - accepted_values:
              arguments:
                values: ['Completed', 'Pending', 'Cancelled', 'Returned']

  - name: gold_ecomm
    description: "Monthly e-commerce revenue and order KPIs"
    columns:
      - name: order_month
        tests:
          - not_null
      - name: gross_revenue
        tests:
          - not_null

  - name: dim_customers
    description: "Customer dimension table"
    columns:
      - name: customer_id
        tests:
          - unique
          - not_null

  - name: dim_products
    description: "Product dimension table"
    columns:
      - name: product_id
        tests:
          - unique
          - not_null

  - name: fct_orders
    description: "Fact table storing transaction-level order metrics and foreign keys"
    columns:
      - name: transaction_id
        tests:
          - unique
          - not_null
      - name: customer_id
        tests:
          - not_null
          - relationships:
              arguments:
                to: ref('dim_customers')
                field: customer_id
      - name: product_id
        tests:
          - not_null
          - relationships:
              arguments:
                to: ref('dim_products')
                field: product_id
```

### 10. GitHub Actions CI Workflow (`.github/workflows/dbt_ci.yml`)
```yaml
name: dbt CI Pipeline

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

jobs:
  dbt-build-and-test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: dbt_user
          POSTGRES_PASSWORD: ci_password
          POSTGRES_DB: e-comm
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dbt-postgres
        run: |
          python -m pip install --upgrade pip
          pip install dbt-postgres

      - name: Create CI profiles.yml
        run: |
          mkdir -p ~/.dbt
          cat <<EOF > ~/.dbt/profiles.yml
          dbt_ecomm:
            target: dev
            outputs:
              dev:
                type: postgres
                host: localhost
                user: dbt_user
                password: ci_password
                port: 5432
                dbname: e-comm
                schema: dev_schema
                threads: 4
          EOF

      - name: Run dbt build (seeds, models, snapshots, tests)
        working-directory: dbt_project/dbt_ecomm
        run: |
          dbt debug
          dbt build --full-refresh
```
