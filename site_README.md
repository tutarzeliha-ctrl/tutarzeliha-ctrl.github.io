# Zeliha Tutar – Portfolio Website

Personal portfolio site for analytics and data engineering projects.

Live site: https://tutarzeliha-ctrl.github.io

## Pages

- `index.html`: home page with the three flagship projects
- `projects.html`: all projects; every card links to a public GitHub repository
- `projects/`: one detail page per project (what it does, what is in the repo, limitations)
- `about.html`: background and experience
- `contact.html`: contact details
- `css/style.css`: custom styles on top of Bootstrap 5
- `assets/`: CV (PDF)

## Flagship projects

- [realtime-cdc-lakehouse](https://github.com/tutarzeliha-ctrl/realtime-cdc-lakehouse): PostgreSQL → Debezium → Kafka → DuckDB/Parquet → dbt → Airflow, running locally in Docker; since v2.1 the same topic also feeds ClickHouse, reconciled with PostgreSQL.
- [ecom-elt-platform](https://github.com/tutarzeliha-ctrl/ecom-elt-platform): Terraform → BigQuery → dbt → GitHub Actions on Google Cloud, with a MetricFlow metric layer and model serving, and the same least-privilege setup on Azure with keyless CI.
- [ask-the-metrics](https://github.com/tutarzeliha-ctrl/ask-the-metrics): answers business questions from the dbt metric layer, with a 102-question eval set and a holdout never used for tuning.

## Notes

The projects are portfolio work, built locally or on free tiers and mostly on synthetic or public sample data. Numbers appear on the site only where they were measured.

Hosted with GitHub Pages from the `main` branch.
