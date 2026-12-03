# Architecture decision log

**Author:** Ziyad Alhumad · **Repository:** [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) · [Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Day 1 · Storage and processing pattern

### Decision

I will build Masar as a **small lakehouse**: raw files land in Delta Lake tables on file storage, Spark does the processing, and the tables are layered Bronze → Silver → Gold.

**Context.** Masar receives three raw feeds: trips (CSV), drivers (CSV) and GPS events (NDJSON). Two kinds of consumers need them: daily city reports (BI) and model features (AI). The same trips file can arrive more than once, some trips arrive late, and fares can be corrected after the fact. The pipeline has to answer:

- How many real trips happened per city and day, regardless of how many times a file was delivered?
- Which fare is the approved one after a correction?
- Which file, batch and rule produced a reported number?

**Alternative considered.** Load the CSV files straight into warehouse tables and report from SQL views. That is simpler to start with, but it does not naturally keep every raw delivery, it handles the semi-structured GPS events less directly, and it gives less control over replaying or auditing what arrived.

### Reason and evidence

| Need | Why it points to a lakehouse |
|---|---|
| Keep every delivery, including duplicates (LO1) | Bronze appends each delivery with `_batch_id`, `_ingested_at`, `_source_file` and `_source_sha256`, so a redelivery is visible instead of silently merged. |
| Mixed formats (CSV + NDJSON) | Spark reads both formats into the same table format, and GPS events are kept as `raw_json` until they are parsed. |
| Corrections and history | Delta keeps a transaction log and table versions, so an earlier snapshot can be read back and a correction can be applied once. |
| One copy of the data for BI and AI | Gold tables for reports and feature rows can both be built from the same trusted Silver tables. |
| Cost (LO2) | Storage stays constant while compute can be scheduled instead of always on; Lab 02 compares the two with stated assumptions. |

Measured evidence from my Day 1 run (Bronze counts, cost-model result and scan timings) is recorded in [`day01/LAB01_NOTES.md`](day01/LAB01_NOTES.md), [`day01/LAB02_NOTES.md`](day01/LAB02_NOTES.md) and [`BENCHMARKS.md`](BENCHMARKS.md).

### Consequences

- **Complexity:** more moving parts than a single warehouse (Spark session, Delta log, layer contracts). Acceptable here because the course needs every layer to be visible.
- **Cost:** the cost model uses hypothetical teaching units, not SAR or a provider quote. Scheduled compute is only cheaper while daily work hours stay below the break-even point.
- **Reliability:** Delta gives a transaction per table, not one transaction across all three tables, and the Colab runtime is temporary, so the handoff archive must be saved to Drive every day.
- **Privacy:** the dataset is synthetic. With real data, the raw Bronze layer would need access controls and a retention rule because it keeps every delivery.
- **What would change the decision:** if the only consumer were a fixed SQL report, with no raw history, no event data and no AI features, a plain warehouse would be the simpler choice.
