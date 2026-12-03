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
| Run date, environment | _Pending my Colab run._ |

## What ran

Plan for the run: setup and Day 2 restore, **04a** `run_transactions_lab` with my check on `SYN_T0001`, **04b** `run_maintenance_lab`, then the save step. Any failed or skipped cell will be listed here.

## Evidence and interpretation

**Grain.** Silver stays at one row per `trip_id`. A correction replaces the fare of an existing trip; it never adds a row.

| Check | Expected | My observed value |
|---|---|---|
| `SYN_T0001` fare before / after correction | 18.00 / 23.00 | _pending_ |
| Silver trips / total after correction | 75 / 1,880.60 | _pending_ |
| Same correction replayed | unchanged (23.00, 75, 1,880.60) | _pending_ |
| Older revision (18.00) replayed | ignored | _pending_ |
| Same revision, conflicting fare (24.00) | rejected before MERGE | _pending_ |
| `versionAsOf` read of pre-correction version | 18.00 | _pending_ |
| Constraint probe with negative fare `SYN_BAD002` | whole append rejected, table unchanged | _pending_ |
| Schema change: first append / `mergeSchema` append | rejected / accepted | _pending_ |
| Surcharge copy: trips / null surcharges / SAR 2.00 surcharges | 75 / 74 / 1 | _pending_ |
| Recovery copy row path | 75 → 74 → 75 | _pending_ |
| VACUUM dry run: files deleted | 0 | _pending_ |

**What this proves:** the merge rule applies an approved revision exactly once, Delta history can show the earlier value without changing the current table, and constraints stop a bad write as a whole.

**What it does not prove:** that revision 2 is the right business value (that is an approval decision outside the table), or that OPTIMIZE makes queries faster on a dataset this small.

## Rerun and recovery

RESTORE adds a new commit that brings back old content; it does not move the version number backwards. The maintenance steps run on separate copies, so the continuing Silver table is never deleted from. _Pending: version numbers and OPTIMIZE file counts from my run._

## Decision and next step

Keep corrections as revision-based merges on `trip_id` + `source_revision`, keep table constraints on the fare, and allow schema changes only per write. Next: Day 4, streaming GPS events and quality checks.
