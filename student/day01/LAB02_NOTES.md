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
| Run date, environment, workspace | _Pending my Colab run._ |

## What ran

Plan for the run: the cost-model cell, then `benchmark(spark, SOURCE, WORK, repetitions=4)` and the saved `explain(mode="formatted")` plans for both variants. Any skipped step will be listed here.

## Evidence and interpretation

**Cost model.** Both options use the same storage and four cores; only the billed compute hours differ. The results are hypothetical teaching units, not SAR. _Pending my values from `cost_model_result.json`: always-on total, scheduled total, break-even hours and the counterexample._

**Scan.** Same 72 trips from CSV and from Delta version 0, with an equal-result check before any timing counts. _Pending my values from `benchmark.json`: median, minimum and maximum per variant, and whether the equal-result check passed._

**What this proves:** both formats return the same answer on the same data, and how long that took on this machine in this session.

**What it does not prove:** which format is faster in general, cloud cost, or production scalability. See [`BENCHMARKS.md`](../BENCHMARKS.md) for the measurement contract and limits.

## Rerun and recovery

Timings will differ between runs; the row count and fare total must not. _Pending: the variation I see between repeats._

## Decision and next step

Scheduled compute is the better fit while daily work stays well under the break-even hours, and the measured scans do not change the lakehouse choice in [`DECISIONS.md`](../DECISIONS.md). Next: Day 2, Silver and dbt.
