# Day 3 — Lab 04 evidence notes

**Author:** Ziyad Alhumad · **Lab 04 · Correct, inspect and recover with Delta** · LO4, LO5, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 04a (transactions and correction) and 04b (schema change, OPTIMIZE, RESTORE, VACUUM dry run) |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day03/STUDENT.ipynb`](../../day03/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | My Day 2 Silver in workspace `day01_bronze_t822q39h` (75 trips, SAR 1,875.60), restored from `day02_handoff.zip` if the session is new |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3 |
| Runs | transactions `cfbb8902be42420ba192de5e985ce7f5`, maintenance `86e02924342343818c2793b86d2aaa02` |

## What ran

I ran [`day03/STUDENT.ipynb`](../../day03/STUDENT.ipynb) top to bottom in Colab: all 6 code cells executed with no errors. That covered setup and the Day 2 restore (status `RESTORED_IN_SEPARATE_WORKSPACE`), **04a** `run_transactions_lab` with my check (printed `Corrected trip: SYN_T0001 fare SAR: 23.00`), **04b** `run_maintenance_lab` and the save step. Nothing was skipped. The two expected errors (a constraint violation and a schema mismatch) were caught by the lab and recorded as evidence; they did not stop the notebook.

## Evidence and interpretation

**Grain.** Silver stays at one row per `trip_id`. A correction replaces the fare of an existing trip; it never adds a row.

| Check | Expected | My observed value |
|---|---|---|
| `SYN_T0001` fare before / after correction | 18.00 / 23.00 | **18.00 / 23.00** |
| Silver trips / total after correction | 75 / 1,880.60 | **75 / 1,880.60** (Silver v1 → v2) |
| Same correction replayed | unchanged (23.00, 75, 1,880.60) | **unchanged**: v3, same business digest as v2 |
| Older revision (18.00) replayed | ignored | **ignored**: v4, same business digest as v2 |
| Same revision, conflicting fare (24.00) | rejected before MERGE | **rejected**, target unchanged |
| `versionAsOf` read of pre-correction version | 18.00 | **version 1 read back** and matched the pre-correction rows exactly |
| Constraint probe with negative fare `SYN_BAD002` | whole append rejected, table unchanged | **rejected** by `fare_nonnegative` (`DELTA_VIOLATE_CONSTRAINT_WITH_VALUES`); copy stayed at v2, 75 rows |
| Schema change: first append / `mergeSchema` append | rejected / accepted | **rejected** (schema mismatch) / **accepted** |
| Surcharge copy: trips / null surcharges / SAR 2.00 surcharges | 75 / 74 / 1 | **75 / 74 / 1** |
| Recovery copy row path | 75 → 74 → 75 | **75 (v0) → 74 (v1) → 75 (v2)** |
| VACUUM dry run: files deleted | 0 | **0** (168 h retention, no candidates) |

Sources: [`day03_transactions.json`](../results/day03/day01_bronze_t822q39h/reports/day03_transactions.json) and [`day03_maintenance_latest.json`](../results/day03/day01_bronze_t822q39h/reports/day03_maintenance_latest.json). All six transaction checks and all seven maintenance checks passed. The correction changed the Silver business digest from `0d16e27…c6e0` (Day 2) to `1321d37…4383`, and it stayed the same through the replay, the stale delivery, the restored recovery copy and the final trusted Silver (v4).

**What this proves:** the merge rule applies an approved revision exactly once, Delta history can show the earlier value without changing the current table, and constraints stop a bad write as a whole.

**What it does not prove:** that revision 2 is the right business value (that is an approval decision outside the table), or that OPTIMIZE makes queries faster on a dataset this small.

## Rerun and recovery

RESTORE adds a new commit that brings back old content; it does not move the version number backwards. The maintenance steps run on separate copies, so the continuing Silver table is never deleted from. In my run the recovery copy went v0 (75) → v1 after DELETE (74) → v2 after RESTORE (75), with the same business digest as v0. The continuing Silver table ended at version 4 with 75 trips and SAR 1,880.60. OPTIMIZE on the compaction copy went from 4 files (28,486 bytes) to 1 file (12,739 bytes) with values unchanged; see [`BENCHMARKS.md`](../BENCHMARKS.md).

## Decision and next step

Keep corrections as revision-based merges on `trip_id` + `source_revision`, keep table constraints on the fare, and allow schema changes only per write. Next: Day 4, streaming GPS events and quality checks.
