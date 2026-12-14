# Chouaib Mouid

**Founder and creator of [LeanTrace](https://leantrace.org/)** · From source data to published datasets

I build LeanTrace, a Python data engineering framework that preserves original
inputs, applies explicit quality rules and publishes traceable datasets for
SQL analysis and reporting tools.

## LeanTrace

**Raw → Silver → Gold → Destination**

| Stage | What it does |
| --- | --- |
| **Raw** | Preserves received data and records its SHA-256 fingerprint |
| **Silver** | Standardizes records, applies configured rules and retains rejected rows with their reasons |
| **Gold** | Publishes SQL transformations over accepted Silver data |
| **Destination** | Transfers verified Gold snapshots to a configured local or cloud database for BI access |

The workspace brings together source schedules, versioned conversion plans and
business rules, published runs, Gold SQL and destination transfer monitoring.
Gold publication stays independent of transfers and BI readers.

[Website](https://leantrace.org/) ·
[Product demo](https://leantrace.org/demo.html) ·
[Current walkthrough](https://youtu.be/MURyA4HrJh8) ·
[Engineering paper](https://leantrace.org/engineering.html)

## Measured workflow qualification

The December 13–14 AWS qualification exercised the complete workflow on real
public data over approximately 36 hours:

- **15 public sources configured; 22 Gold business tables published.**
- **More than 3.3 million accepted NYC Taxi records** in the detailed Gold table.
- **41,533 stored files verified, with zero integrity errors**, including the
  Raw → Silver → Gold provenance links.
- Automatic service recovery after two memory stops, with the application
  available again in **12 and 13 seconds**; processing and transfers resumed.

A separate **66-hour ingestion trial** verified collection from three public
APIs alongside a simulated Kafka flow. The
[engineering paper](https://leantrace.org/engineering.html) presents both
workloads, their execution windows, results and verification.

The framework now uses controlled Gold reads and transfer budgets tied to the
workload profile. Transfers wait for capacity and return their reservation after
success or failure.

## Run the public sandbox

The [LeanTrace sandbox](https://github.com/chouaibmouidis-py/leantrace-sandbox)
is a standalone exercise using synthetic machine measurements. Inspect the
original bytes, accepted and rejected records, Gold summaries and integrity
metadata on your own machine.

```sh
git clone https://github.com/chouaibmouidis-py/leantrace-sandbox.git
cd leantrace-sandbox
uv run --locked python sandbox.py
```

Expected result: **3 accepted measurements, 1 rejected measurement and 2 machine
summaries**. The repository includes the commands to run its verification suite.
The LeanTrace framework source remains private.

## Deploy LeanTrace

I help organizations implement LeanTrace around their data sources, quality rules
and reporting needs: source configuration, workflow setup, local or cloud
destinations and access to published datasets.

[Contact me on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
or [through LeanTrace](https://leantrace.org/contact.html) to discuss implementing
LeanTrace for your workflow.

## Engineering principles

- Preserve source information and make transformations explainable.
- Start behavioral fixes with reproducing regression tests.
- Validate outputs before publication and preserve previous results on failure.
- Share resources explicitly and avoid redundant reads and unnecessary infrastructure.
- Document measured results and connect each dataset to its source.

[LeanTrace](https://leantrace.org/) ·
[Public sandbox](https://github.com/chouaibmouidis-py/leantrace-sandbox) ·
[LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
