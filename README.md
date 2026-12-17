# Chouaib Mouid

**Founder & creator of [LeanTrace](https://leantrace.org/)**

I build and operate LeanTrace: a hosted data workflow platform that connects
business sources, applies explicit quality rules and publishes traceable datasets
for SQL and BI.

**Raw → Silver → Gold → Destination**

[Explore LeanTrace](https://leantrace.org/) ·
[Get started](https://leantrace.org/getting-started.html) ·
[Watch the product](https://leantrace.org/demo.html) ·
[Run the public sandbox](https://github.com/chouaibmouidis-py/leantrace-sandbox)

## From connected sources to business results

LeanTrace brings together CRM APIs, files, feeds, databases, object storage
and event streams within one operating workflow.

- Preserve received files and their **SHA-256 fingerprints**.
- Apply configured conversions, keys, relationships and business rules.
- Keep quarantined records with their rejection reasons.
- Build **facts and dimensions**, inspect the records and enable automatic Gold publication.
- Query published datasets and transfer them to the configured cloud destination
  or local Linux server for BI access.
- Inspect the distinct Gold file fingerprints behind a joined business result.

Source collection, Silver processing and Gold publication each follow their
saved schedules. Gold publication remains independent of destination transfers,
BI readers and email delivery.

LeanTrace hosts, operates and maintains the platform. Customer administrators
configure their workflows; consumers use the published data they are authorized
to access. The implementation remains private.

[Follow the illustrated user guide](https://leantrace.org/user-guide.html) ·
[Connect a CRM](https://leantrace.org/user-guide.html#connect-a-crm) ·
[Inspect provenance in BI](https://leantrace.org/user-guide.html#trace-joined-business-rows)

## Verified workflows

| Qualification | Verified result |
| --- | --- |
| **End-to-end workflow** | Approximately 36 hours, 15 configured sources, 22 Gold tables and 41,533 files verified with zero integrity errors. Processing and transfers resumed after two configured memory-budget stops; service recovered in 12 and 13 seconds. |
| **Collection endurance** | A separate 66-hour ingestion trial. |
| **Sales and logistics** | 4 facts, 9 dimensions and 23 relationships, automatic publication and BI results across more than 700,000 business records. Displayed groups matched independent destination queries. |
| **CRM** | Live API collection of 2,500 company, contact and opportunity records; scheduled Raw/Silver and Gold processing, three published tables and two relationships with zero orphan records. |

[Read the engineering paper](https://leantrace.org/engineering.html) ·
[Review the verified behavior](https://leantrace.org/verified-behavior.html)

## Try the public sandbox

Run the standalone measurement exercise, inspect its original input, accepted and
quarantined records, and verify the published summaries and Raw fingerprint.

```sh
git clone https://github.com/chouaibmouidis-py/leantrace-sandbox.git
cd leantrace-sandbox
uv run --locked python sandbox.py
```

**Expected result:** 3 accepted measurements, 1 quarantined measurement and
2 machine summaries. The repository includes its verification commands and
links to the complete platform journey.

## Put LeanTrace to work

LeanTrace serves organizations of any size, including large enterprises. Each deployment is defined by its sources, processing capacity, access requirements and contractual service commitments.

I work with organizations implementing LeanTrace around their sources, business
rules, reporting needs and access requirements.

[Discuss your workflow](https://leantrace.org/contact.html) ·
[Compare plans](https://leantrace.org/pricing.html) ·
[Connect on LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)

## How I build

Preserve source information. Start behavioral fixes with regression tests.
Verify published results and their provenance. Share resources explicitly,
reduce unnecessary work, and document measured behavior.
