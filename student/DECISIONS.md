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

## Day 2 · Silver key and late-data merge

### Decision

Silver keeps **one row per `trip_id`**, and new deliveries are applied with a key-based Delta `MERGE` (insert keys that are missing, leave identical existing rows unchanged). Late data is selected by **ingestion time** (`_ingested_at`), not by trip date.

**Alternative considered.** Rebuild Silver by deduplicating all of Bronze on every run (`DISTINCT` on all columns), or filter new work by `trip_date_local = current_date()`.

### Reason and evidence

- A full `DISTINCT` treats two receipts with different metadata as different rows, and it would not know which version of a corrected fare to keep. A business key makes the rule explicit.
- Late trips in this dataset happened on June 1 but arrived on June 4, so a trip-date filter would skip them. The ingestion clock finds them.
- A redelivery (`late_replay_004`) should add Bronze receipts but no Silver trips. My measured counts are in [`day02/LAB03_NOTES.md`](day02/LAB03_NOTES.md).

### Consequences

- The merge depends on `trip_id` being unambiguous. Conflicting values for the same trip at the same source revision must stop the run instead of being merged silently.
- dbt uses a three-day ingestion lookback. Data that arrives later than that needs the full-history reprocessing switch.
- Corrections that change an existing trip are not handled by this Day 2 rule; that is Day 3.

## Day 3 · Applying corrections

### Decision

A fare correction is applied as a **newer source revision** of the same trip: the merge replaces a Silver row only when the incoming `source_revision` is higher. A repeat or older revision changes nothing, and a conflicting value at the same revision is rejected.

**Alternative considered.** Add the fare difference (+SAR 5.00) as an adjustment, or overwrite the row with whatever arrived last.

### Reason and evidence

- Adding differences is not idempotent: a repeated delivery would add SAR 5.00 again.
- "Last arrival wins" lets a late, older file undo an approved correction.
- Delta keeps the previous version, so the pre-correction value is still readable with `versionAsOf` for audit. My measured results are in [`day03/LAB04_NOTES.md`](day03/LAB04_NOTES.md).

### Consequences

- The pipeline depends on the source sending a trustworthy revision number. A missing or reused revision has to be treated as an error.
- Schema changes are allowed per write (`mergeSchema=true`), never for the whole session, so an unexpected column still fails by default.
- Delta history is only as long as retention allows. VACUUM with a short retention would remove the files needed for time travel and RESTORE.

