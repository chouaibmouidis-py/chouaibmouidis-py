# Chouaib Mouid

**Data Engineering Consultant · Reliable pipelines · Resource-efficient architecture**

Turning raw data into reliable information for better decisions.

I build data pipelines with explicit contracts, traceable inputs and tested failure
handling. My approach is practical: understand the workload, measure resource use,
and choose the simplest architecture that meets the need.

## Available for remote consulting and project work

I help businesses investigate unreliable pipelines, measure resource use and
design data processing that fits their workload.

| Service | What you receive |
| --- | --- |
| **Pipeline audit** | Review of Python/SQL processing, memory use, I/O and failure handling; a written diagnosis with measurements and prioritized recommendations. |
| **Focused proof of concept** | An experiment on a representative sample of your data, with agreed acceptance criteria, measured results and documented limitations. |
| **Architecture and custom pipelines** | A scoped design and implementation, with tested ingestion and transformation, publication checks, documentation and handover. |

Each engagement starts with your data, access constraints and operational needs.
Scope, deliverables, acceptance criteria, schedule and pricing are agreed before
the work begins. Cost-reduction recommendations are grounded in measured workload
and billing evidence.

**Have a pipeline to investigate or a data project to build?**
[Contact me on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
with a short description of your sources, the problem and the outcome you need.

## Engineering principles

- Preserve source information and make transformations explainable.
- Write regression tests before fixing behavioral defects.
- Validate candidate outputs before publishing them; preserve existing results on failure.
- Avoid redundant reads, full-payload copies and unnecessary infrastructure.
- Measure performance and resource use before claiming savings.

## Featured project: BMW Motorsport Pipeline

[Explore the code and documentation →](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline)

A Python/SQL pipeline for official motorsport reports, using Bronze, Silver and
Gold layers. It combines JSON, CSV and PDF extraction, SHA-256 provenance,
progressive processing and checked Parquet publication.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?logo=apacheparquet&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)

Resource efficiency starts with measured trade-offs. In one synthetic batching
experiment, increasing input from **100 to 5,000 records (50×)** changed the traced
Python allocation peak from **270,743 to 274,676 bytes**, with batches of 64.
This measures application batching, excluding PDF parsing, native engine memory
and total process RAM. It is not a measurement of energy or cloud-bill savings.
See the [protocol and limitations](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/bronze_progressive_processing.md).

**Current status:** public sports-data display, automated collection and remote
publication are suspended pending source-use permission clarification. The
repository documents the restrictions and the implemented permission gates.

## Technical notes and experiments

- [Progressive Bronze processing: PDF batches and memory boundaries](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/bronze_progressive_processing.md)
- [JSON preparation: removing full Python document copies](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/bronze_json_memory.md)
- [Parquet and Vortex: protocol, measurements and limitations](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/parquet_vortex_benchmark.md)

## Connect

[Data engineering and architecture reflections on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
