# Continuous Reactor Telemetry & SPC Dashboard

📥 **[Download Dashboard File (.pbix)](https://github.com/Teruaki-Mukaiyama/reactor-telemetry-spc-dashboard/releases/download/v1.0/Chemical_Reactor_Telemetry_SPC_Dashboard.pbix)**

## Overview
A 3-page Power BI dashboard designed to monitor chemical reactor telemetry, benchmark yield against operating targets, and analyze equipment failures.

## Dataset & PostgreSQL Setup

* **Data Source:** [Download Raw CSV Dataset Here](https://www.kaggle.com/datasets/rohit8527kmr7518/chemical-process-monitoring-time-series-dataset)
* **PostgreSQL Workflow:**
  * Created the main table with `TIMESTAMP`, `DOUBLE PRECISION`, and `INT` data types.
  * Loaded the raw CSV records into PostgreSQL.
  * Created a single view to format and pull the columns directly into Power BI.

## Dashboard Views
* **Part 01 (Executive Summary):** Fleet-wide KPI scorecards (Yield, Faults, Temp) and monthly performance vs. the 85% target.
* **Part 02 (Process Variance):** 3σ temperature control chart, coolant flow vs. temp scatter plot, and fault distribution breakdown.
* **Part 03 (Audit Trail):** Incident event log filtered for out-of-spec events with buttons to filter fault codes 1 to 4.

## Previews
![Cover](Title%20Page.png)
![Part 1](Part%2001%20-%20Executive%20Summary.png)
![Part 2](Part%2002%20-%20Process%20Variance.png)
![Part 3](Part%2003%20-%20Audit%20Trail.png)
