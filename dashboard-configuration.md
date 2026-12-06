# Apache Superset Dashboard Setup

Open <http://localhost:8088> and sign in with:

- **Username:** `admin`
- **Password:** `admin`

![](./img/01_login.png)

Stop the server with `Ctrl+C` when you finish.

## 3. Connect DuckDB

1. In the Superset interface, open **Settings > Database Connections**.
2. Click **+ Database**.
3. Select **DuckDB**, or select **Other** if DuckDB is not listed.
4. Enter an absolute SQLAlchemy URI for the DuckDB file:

   ```text
   duckdb:////absolute/path/to/llm_observability.duckdb
   ```

   Keep the four forward slashes before the absolute path. For example, if the file is at `/path/to/data/llm_observability.duckdb`, use:

   ```text
   duckdb:////path/to/data/llm_observability.duckdb
   ```

5. Click **Test Connection** and confirm that the message `Connection looks good!` appears.
6. Click **Connect**.
7. Verify in **SQL > SQL Lab** that both the table and view can be queried:

![](./img/02_sqlLabs.png)

```sql
SELECT * FROM llm_logs;
```

```sql
SELECT * FROM llm_logs_by_tag;
```

## 4. Register Datasets

1. Open **Data > Datasets**.
2. Click **+ Dataset**.
3. Select the DuckDB connection and the `main` schema.
4. Register `llm_logs`.

![](./img/03_addDataSet.png)

5. Repeat the process and register `llm_logs_by_tag`. Both datasets should appear in your datasets list:

![](./img/04_addDataSet.png)

## 5. Create Charts

Open **Charts > + Chart** and create each of the following visualizations.

![](./img/05_addChart.png)

### 5.1. Area Chart: Daily Token Usage by Model


1. **Select Dataset and Chart Type**
   - Select the `llm_logs` dataset.
   - Search for and select **Area Chart** (or **Time-series Area Chart**).
2. **Configure X-Axis and Breakdown**
   - Drag `date` into the **X-Axis** field and set **Time Grain** to `Day`.
   - Drag `model_name` into **Dimensions** (or **Breakdown**) to color-code each model series.
3. **Configure Metric**
   - In **Metrics**, add `SUM(total_tokens)`.
4. **Customize & Save**
   - Open the **Customize** tab, enable **Stack** (or set **Stacked Style** to `Stack`), and enable **Show Markers** so data points appear along the lines.
   - Click **Update chart** and save it as `Daily Token Usage`.

![](./img/06_addChart.png)

### 5.2. Bar Chart: Performance by Model

1. **Select Dataset and Chart Type**
   - Select the `llm_logs` dataset.
   - Search for and select **Bar Chart**.
2. **Configure X-Axis**
   - Drag `model_name` into the **X-Axis** field.
   - Leave the **Dimensions** field completely empty.
3. **Configure Metrics**
   - Add the following two aggregated metrics and rename them by clicking the pencil icon or the metric title at the top of each editor:
     - `SUM(prompt_tokens)` → `Prompt Tokens`
     - `SUM(completion_tokens)` → `Completion Tokens`
4. **Customize & Save**
   - Open the **Customize** tab and ensure **Stacked Style** is set to `None` (side-by-side grouped bars).
   - Click **Update chart** and save it as `Performance by Model`.

![](./img/07_addChart.png)

### 5.3. Bubble Chart: Latency vs. Completion Tokens

1. **Select Dataset and Chart Type**
   - Select the `llm_logs` dataset and choose **Bubble Chart**.
2. **Configure Entity & Series**
   - **Entity (or Dimensions):** `id` *(required to render each individual request as its own point)*.
   - **Series (or Group by):** `model_name`.
3. **Configure Axes & Bubble Size**
   - **X Axis:** `SUM(completion_tokens)`
   - **Y Axis:** `SUM(duration_ms)`
   - **Bubble Size:** `SUM(prompt_tokens)`
4. **Filter Missing Values**
   - In **Filters**, add `IS NOT NULL` conditions for `completion_tokens`, `duration_ms`, and `prompt_tokens`.
5. **Customize & Save**
   - Open the **Customize** tab, set **Max Bubble Size** to `25` or `30`, label the axes (`Completion Tokens` and `Duration (ms)`), click **Update chart**, and save it as `Response Latency vs Completion Tokens`.

   ![](./img/07_0_addChart.png)


### 5.4. Stacked Bar Chart: Daily Token Usage by Tag and Model

1. **Select Dataset and Chart Type**
   - Go to **Charts > + Chart**, select the `llm_logs_by_tag` dataset, and choose **Bar Chart**.
2. **Configure X-Axis and Breakdown**
   - Drag `date` into **X-Axis** and set **Time Grain** to `Day`.
   - Drag `tag` (or `tag_list`) into **Dimensions** to color-code the bars by tag.
3. **Configure Metric**
   - In **Metrics**, add `SUM(total_tokens)` and rename it to `Total Tokens`.
4. **Customize & Save**
   - Open the **Customize** tab, set **Stacked Style** to `Stack`, and set **X Axis Label** to `Date` and **Y Axis Label** to `Total Tokens`.
   - Click **Update chart** and save it as `Daily Token Usage by Tag`.

   ![](./img/08_addChart.png)


## Bonus Chart: Model Results & Throughput Summary (SQL Query)

This **Table** chart aggregates overall results per model—including generation speed (`tokens/sec`)—while filtering out incomplete or zero-duration records using a `WHERE` clause.

1. **Run the Summary Query in SQL Lab**
   - Open **SQL > SQL Lab**, select your DuckDB connection (`llm_observability`) and `main` schema, and run:
     ```sql
     SELECT
         model_name,
         COUNT(*) AS total_requests,
         ROUND(AVG(duration_ms), 1) AS avg_latency_ms,
         ROUND(SUM(completion_tokens) / NULLIF(SUM(duration_ms) / 1000.0, 0), 1) AS output_tokens_per_sec,
         SUM(total_tokens) AS total_tokens
     FROM llm_logs
     WHERE duration_ms > 0
       AND completion_tokens IS NOT NULL
     GROUP BY model_name
     ORDER BY total_requests DESC;
     ```
2. **Save as a Virtual Dataset**
   - Click **Save > Save dataset**, name it `model_results_summary`, and click **Save & Explore**.
3. **Configure the Table Chart**
   - **Chart Type:** Select **Table** (under *Charts* / *Table*).
   - **Query Mode:** Select **Raw Records** (since the SQL query is already aggregated with `GROUP BY`).
   - **Columns:** Drag `model_name`, `total_requests`, `avg_latency_ms`, `output_tokens_per_sec`, and `total_tokens` into **Columns**.
4. **Customize & Save**
   - Open the **Customize** tab and enable **Show Cell Bars** to add visual horizontal progress bars inside the numeric columns.
   - Click **Update chart** and save it as `Model Results Summary`.

## 6. Assemble the Dashboard

1. Open **Dashboards > + Dashboard** and give your dashboard a title (for example, `LLM Observability Dashboard`).
2. Drag all four saved charts from the right-hand **Charts** panel onto the layout canvas.
3. Open the left **Filters** panel (**+ Add/Edit Filters**) and add a **Select** filter on `model_name` (label: `Model`) so users can switch or compare models interactively across charts.
4. Click **Save**.

The following image shows the dashboard with the five charts:

![](./img/09_results.png)

## Useful Notes

- Deactivate the virtual environment with:

  ```bash
  deactivate
  ```

- Reactivate it before running Superset again:

  ```bash
  source superset_env/bin/activate
  ```

- Update the Superset metadata database after upgrades:

  ```bash
  superset db upgrade
  ```