# dbt Analytics Engineering Patterns

Sanitised analytics engineering patterns for building governed, analytics-ready data products.

## What this shows

- **dbt project structure** — staging, intermediate, and marts layers with clear responsibilities
- **Dimensional modeling** — Kimball star schema design for dimensions and facts
- **Slowly Changing Dimensions** — SCD Type 2 patterns for tracking history
- **dbt tests** — `not_null`, `unique`, and `relationships` tests on keys and grain
- **Reconciliation checks** — row-count and totals checks between source, staging, and marts
- **Airflow orchestration notes** — scheduling, dependencies, and retries for dbt runs

## Stack

dbt · BigQuery · Airflow · SQL · Python

---

Sanitised examples inspired by production patterns — no proprietary data.
