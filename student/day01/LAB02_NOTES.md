# Day 1 — Lab 02 evidence notes

**Author:** Ziyad Alhumad · **Lab 02 · Cost assumptions and local scan evidence** · LO2, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 02 — Cost model and CSV vs Delta scan |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | My successful Lab 01 Bronze workspace (reused, not rebuilt) and `trips.csv` |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU (runtime 2026.07), Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, Spark `local` mode |
| Workspace | `outputs/day01_bronze_t822q39h` (Delta snapshot version 0) |

## What ran

The cost-model cell, then `benchmark(spark, SOURCE, WORK, repetitions=4)` with one warm-up per variant and the `explain(mode="formatted")` plans for both variants. All cells ran; nothing was skipped.

## Evidence and interpretation

**Cost model.** Both options use the same storage and four cores; only the billed compute hours differ. The results are hypothetical teaching units, not SAR. From [`cost_model_result.json`](../results/day01/day01_bronze_t822q39h/reports/cost_model_result.json), with 2 work hours/day: always-on **1,460 TU** vs scheduled **185 TU**, a difference of 1,275 TU (about 87% less). Break-even is **23.25** work hours/day; at **23.75** hours the scheduled option costs 30 TU *more* (1,490 vs 1,460) because of its fixed 30 TU extra charge and 0.25 h startup per day.

**Scan.** Same 72 trips from CSV and from Delta version 0, with an equal-result check before any timing counts. From [`benchmark.json`](../results/day01/day01_bronze_t822q39h/reports/benchmark.json): both variants returned 72 rows and a fare total of **SAR 1,794.60**, matching the independent Decimal check, and both payload hashes are identical. Median time: CSV **0.220 s** (0.174–0.280), Delta v0 **1.522 s** (1.405–1.564). On this tiny input Delta was about 7× slower, most likely from reading the transaction log and resolving the snapshot, which costs more than scanning 72 rows.

**What this proves:** both formats return the same answer on the same data, and how long that took on this machine in this session.

**What it does not prove:** which format is faster in general, cloud cost, or production scalability. See [`BENCHMARKS.md`](../BENCHMARKS.md) for the measurement contract and limits.

## Rerun and recovery

Timings will differ between runs; the row count and fare total must not. Within my four repeats the spread was 0.107 s for CSV and 0.159 s for Delta, so the gap between the two formats is much larger than the noise in this session.

## Decision and next step

Scheduled compute is the better fit while daily work stays well under 23.25 hours. The slower Delta scan is fixed overhead on 72 rows, not a reason to drop Delta: its value here is versioning and transactions, not raw scan speed. The lakehouse choice in [`DECISIONS.md`](../DECISIONS.md) stands. Next: Day 2, Silver and dbt.
