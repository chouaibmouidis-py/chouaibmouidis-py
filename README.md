# Chouaib Mouid

**Founder and creator of [LeanTrace](https://leantrace.org/)** · Traceable data workflows, from ingestion to SQL

I build LeanTrace, a Python data engineering framework that keeps the original
data, applies explicit rules and publishes results you can inspect.

## LeanTrace

Data lives in several places, reports disagree, and nobody can say where a
figure came from. LeanTrace connects reception, quality checks and publication
in one Raw → Silver → Gold workflow.

| Layer | What it does |
| --- | --- |
| **Raw** | Keeps the original and records its SHA-256 fingerprint |
| **Silver** | Applies configured checks and keeps rejected records for review |
| **Gold** | Publishes accepted data as datasets ready for SQL |

[Website](https://leantrace.org/) ·
[Demo](https://leantrace.org/demo.html) ·
[Engineering paper](https://leantrace.org/engineering.html) ·
[Product walkthrough](https://youtu.be/TbRIWUgPMa0)

**Try it:** the [public sandbox](https://github.com/chouaibmouidis-py/leantrace-sandbox)
reproduces Raw, Silver and Gold checks locally with one command.

The framework source is private. The hosted service is under development.

## Consulting

Alongside LeanTrace, I take on data engineering engagements: pipeline audits,
focused proofs of concept and scoped pipeline builds. Scope, deliverables,
schedule and pricing are agreed before the work begins.

[Contact me on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
with a short description of your sources, the problem and the outcome you need.

## Engineering principles

- Preserve source information and make transformations explainable.
- Write regression tests before fixing behavioral defects.
- Validate candidate outputs before publishing them; preserve existing results on failure.
- Avoid redundant reads, full-payload copies and unnecessary infrastructure.
- Measure performance and resource use before claiming savings.

## Studies and earlier work

| Project | What it shows |
| --- | --- |
| [DuckDB concurrency study](https://github.com/chouaibmouidis-py/duckdb-concurrency-study) | DuckDB, Quack and DuckLake/PostgreSQL under concurrent writers, on a 16.1M-event warehouse; local and cloud catalogs compared |
| [GH Archive Analytics](https://github.com/chouaibmouidis-py/Gh_Archive_Analytics) | dbt and DuckDB on 16.1M GitHub events, on local hardware |
| [BMW Motorsport Pipeline](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline) | Bronze, Silver and Gold layers over JSON, CSV and PDF race reports with SHA-256 provenance; demonstration suspended pending source permissions |
| [Job Postings Analytics](https://github.com/chouaibmouidis-py/DBT_project) | dbt on DuckDB and Databricks: dimensional model, incremental loading, SCD2 history |

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?logo=apacheparquet&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)

## Connect

[LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/) ·
[leantrace.org](https://leantrace.org/)
