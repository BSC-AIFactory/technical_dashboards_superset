# Apache Superset instalation

This guide explains how to install Apache Superset, connect it to a DuckDB database, and create dashboards for LLM observability data.

## Prerequisites

- Python 3.11 or later
- `pip`
- The `agora-traces.csv` dataset (optional). You can convert it using the [LLM logs analysis and DuckDB setup](./notebooks/llm_logs_analysis_and_duckdb_setup.ipynb) notebook, or use the pre-generated database located in the [data directory](./data/llm_observability.duckdb).
- A DuckDB database containing:
  - A `main.llm_logs` table
  - A `main.llm_logs_by_tag` view

## About DuckDB

DuckDB is an open-source, in-process analytical database management system (OLAP) designed for fast, complex SQL queries on structured data. It is often described as "SQLite for analytics" because it runs inside a host application—such as a Python script, Jupyter notebook, or business intelligence tool—without requiring a separate server, network configuration, or external database administration.

DuckDB uses a vectorized, columnar storage and execution engine that processes data in batches rather than row by row. This makes it particularly effective for aggregations, joins, and window functions across millions of records. It integrates natively with Python data science libraries such as Pandas, Polars, and PyArrow, and can query local or remote files—including Parquet, CSV, and JSON—using standard SQL. Persistent DuckDB databases are stored in a single portable file.

## 1. Install Superset

Create a virtual environment and install the project dependencies:

```bash
python3 -m venv superset_env
source superset_env/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
```

## 2. Configure and Initialize Superset

Set the required environment variables. Replace the secret key with a unique, securely generated value:

```bash
export FLASK_APP=superset
export SUPERSET_SECRET_KEY="replace-with-a-long-random-secret"
```

Initialize the metadata database and create a local administrator account:

```bash
superset db upgrade
superset fab create-admin \
  --username admin \
  --firstname Admin \
  --lastname User \
  --email vtai@aifactory.dev \
  --password admin
superset init
```

> **Development only:** `admin/admin` is a convenient default for local development. Change the password and keep the secret key confidential for any shared or production environment.

Start the development server:

```bash
superset run -p 8088 --with-threads --reload --debugger
```

An alternative installation approach is to use [Docker](https://www.docker.com/) containers. Although this documentation does not cover the steps required for this installation method, it is a recommended option.

Open <http://localhost:8088> and sign in with:

- **Username:** `admin`
- **Password:** `admin`

![](./img/01_login.png)

Stop the server with `Ctrl+C` when you finish.