# My Masar Mini-Lakehouse project

**Author:** Ziyad Alhumad · **Repository:** [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) · **Status:** all five days run and saved (2026-12-03).

## Course credit

> Developed as part of Modern Data Engineering for AI Systems (SDA-DSC-214), using course materials by Meaad Al-Marri. SDAIA Academy: https://github.com/SDAIAAcademy. #SDAIAAcademy

My implementation is the five daily notebooks in this repository, run end to end in Google Colab on the fixed synthetic dataset, plus my own decision, benchmark, governance and lab notes under `student/`.

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

Masar is a fictional transport company whose trip data arrives as files and events. The same trips file can be delivered twice, three trips arrive days late, one fare is corrected after the fact, GPS messages are replayed, and some rows are simply invalid. If each report counts raw rows, two reports can show different trip counts and revenue for the same day.

This project produces one trusted answer: **75 trips, SAR 1,880.60 and 217 distinct GPS events**, traceable back to the file, batch and rule that produced it. It serves that answer as eight contracted products: two Gold aggregates, a BI star schema (three dimensions and a trip fact) and an AI feature table with a separate label table.

## Architecture

| Layer | What it holds | Tools |
|---|---|---|
| Bronze | Every delivery as it arrived, with `_batch_id`, `_ingested_at`, `_source_file` and `_source_sha256` (150 trip receipts in the end) | Spark, Delta |
| Silver | One row per `trip_id`, typed and linked to drivers; late data merged by key, corrections applied by `source_revision` | Spark, Delta MERGE, dbt (same result checked independently) |
| Events | Kafka messages to a raw Delta table, then one row per `event_id` | Kafka, Spark Structured Streaming, Delta |
| Quality gate | Candidates validated before approval; bad rows quarantined with reasons | Great Expectations + row policy |
| Gold / BI / AI | Eight products in a release that is only selected after it passes its checks | Spark, Delta, Spark SQL |

- **Spark** does all processing; **Delta** gives each table transactions, history, constraints and time travel.
- **dbt** rebuilds Silver from isolated copies of Bronze and must match the Spark result.
- **Kafka** runs as a local broker inside Colab; checkpoints make restarts safe.
- **Great Expectations** checks assertions; the application decides quarantine and approval.
- Computation runs in a temporary Google Colab runtime. The recovery copy is the daily `dayNN_handoff.zip` on my Google Drive; small reports and CSV exports are in this repository.

Design decisions and trade-offs are in [DECISIONS.md](DECISIONS.md).

## How to run

Run the notebooks in order, one day at a time:

1. [Day 1](../day01/STUDENT.ipynb) — source inspection, Bronze, cost model and scan benchmark
2. [Day 2](../day02/STUDENT.ipynb) — staging, Silver merge, late data and dbt
3. [Day 3](../day03/STUDENT.ipynb) — correction, time travel, constraints, schema change, OPTIMIZE, RESTORE
4. [Day 4](../day04/STUDENT.ipynb) — Kafka streaming and the quality gate
5. [Day 5](../day05/STUDENT.ipynb) — Gold/BI/AI release, recovery and serving

**Code version:** course template `almiyead-rgb/masar-ai-data-engineering-ksu` at `e5d3d69`, dataset `MASAR_SMALL_V1` (manifest SHA-256 `20a7e45b…68e3`). **Environment:** Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8, dbt-spark 1.9.1, Great Expectations 1.7.0, recorded in [runtime_preflight.json](results/day01/runtime_preflight.json).

**Continuing in a new session:** open the next day's notebook, run its setup cell and restore the previous day's `dayNN_handoff.zip` from Drive when asked. Do not rerun an earlier day over state that a later day has already changed.

## My observed results

| Stage | My observed result | Evidence path |
|---|---|---|
| Bronze | 144 receipts (2 deliveries × 72), 72 unique trips, 6 drivers, 216 GPS events; CSV scan median 0.220 s vs Delta 1.522 s on 72 rows | [bronze.json](results/day01/day01_bronze_t822q39h/reports/bronze.json), [benchmark.json](results/day01/day01_bronze_t822q39h/reports/benchmark.json) |
| Silver and dbt | 75 trips, SAR 1,875.60, 150 Bronze receipts; replay added no trips; dbt phases 72, 72, 75, 75 with the same business digest as Spark | [day02_silver.json](results/day02/day01_bronze_t822q39h/reports/day02_silver.json), [dbt_attempt.json](results/day02/dbt_validation_xdp52eur/reports/dbt_attempt.json) |
| Delta correction | `SYN_T0001` 18.00 → 23.00 once; 75 trips, SAR 1,880.60; replay, stale and conflict cases handled; OPTIMIZE 4 → 1 files | [day03_transactions.json](results/day03/day01_bronze_t822q39h/reports/day03_transactions.json), [day03_maintenance_latest.json](results/day03/day01_bronze_t822q39h/reports/day03_maintenance_latest.json) |
| Streaming and quality | 219 messages → 217 distinct events; 82-row candidate rejected, 7 quarantined, 75-row recheck approved | [day04_stream_latest.json](results/day04/day01_bronze_t822q39h/reports/day04_stream_latest.json), [day04_quality_latest.json](results/day04/day01_bronze_t822q39h/reports/day04_quality_latest.json) |
| AI/BI and final release | 8 products / 8 CSV exports; 75 trips, SAR 1,880.60 (Dammam 670.40, Jeddah 625.20, Riyadh 585.00); 3 feature rows, 3 `UNOBSERVED` labels; failed candidate did not replace the good release | [day05_serving_latest.json](results/day05/day01_bronze_t822q39h/reports/day05_serving_latest.json), [day05_recovery.json](results/day05/day01_bronze_t822q39h/reports/day05_recovery.json) |

Lab notes: [Lab 01](day01/LAB01_NOTES.md) · [Lab 02](day01/LAB02_NOTES.md) · [Lab 03](day02/LAB03_NOTES.md) · [Lab 04](day03/LAB04_NOTES.md) · [Lab 05](day04/LAB05_NOTES.md) · [Lab 06](day04/LAB06_NOTES.md) · [Lab 07](day05/LAB07_NOTES.md) · [Lab 08](day05/LAB08_NOTES.md) · [Benchmarks](BENCHMARKS.md)

## Five daily reflections

1. [Day 1](day01/REFLECTION.md) — 144 receipts but 72 business trips, and why Bronze keeps every delivery
2. [Day 2](day02/REFLECTION.md) — why a replayed late file leaves Silver at 75 trips
3. [Day 3](day03/REFLECTION.md) — why a repeated correction stays at SAR 23.00, not 28.00
4. [Day 4](day04/REFLECTION.md) — what must happen before 75 rows from a failed 82-row candidate can be approved
5. [Day 5](day05/REFLECTION.md) — why 75 fact rows and 3 feature rows is not data loss

## Governance and limitations

The dataset is synthetic and used only for learning. Roles, lineage, access per layer, retention and erasure are in [GOVERNANCE.md](GOVERNANCE.md).

- **Executed controls:** file hash checks, Delta constraints, revision-based merges, quality gate with quarantine, release gating, a loopback-only Kafka broker and separate run paths.
- **Design proposals only:** authentication, TLS, multi-user permissions and row-level access. None of these are enforced here.
- **Limits:** 75 trips on one Colab machine says nothing about production scale or speed. No model is trained, so there is no accuracy result, and the three labels are unobserved future values, not zeros. Day 5 recovery was rebuilt in the same Spark session, not in an independent fresh environment.
- **Unfinished steps:** none. All five days ran with every stage check passing.

## Final version

Repository URL: https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu

Branch: main, unless you used another agreed branch.

Commit SHA: the full SHA of the latest commit on `main` at submission time (sent in the private submission message, since a file cannot contain its own commit's SHA).
