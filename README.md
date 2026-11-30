# Chouaib Mouid

**Data Engineering · Python · SQL · Resource-conscious architecture**

Turning raw data into reliable information for better decisions.

I build data pipelines with explicit contracts, traceable inputs and tested failure
handling. My approach is practical: understand the workload, measure resource use,
and choose the simplest architecture that meets the need.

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

FinOps means reducing unnecessary work and qualifying the trade-offs, rather than
assuming a newer tool will be cheaper. The project documents synthetic memory
guards and storage experiments, including cases where a proposed change was not
retained. These are local measurements, not cloud-bill savings.

**Current status:** public sports-data display, automated collection and remote
publication are suspended pending source-use permission clarification. The
repository documents the restrictions and the implemented permission gates.

## Technical notes and experiments

- [Progressive Bronze processing: PDF batches and memory boundaries](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/bronze_progressive_processing.md)
- [JSON preparation: removing full Python document copies](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/bronze_json_memory.md)
- [Parquet and Vortex: protocol, measurements and limitations](https://github.com/chouaibmouidis-py/Moto_Sport_BMW_Pipeline/blob/main/docs/parquet_vortex_benchmark.md)

## Connect

[Data engineering and architecture reflections on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
