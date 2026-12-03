# Day 2 — Lab 03 evidence notes

**Author:** Ziyad Alhumad · **Lab 03 · Stage, validate and merge trusted Silver (+ dbt)** · LO3, LO4, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 03a (stage and validate), 03b (merge late data) and dbt |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day02/STUDENT.ipynb`](../../day02/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | My Day 1 Bronze workspace `day01_bronze_t822q39h`, restored from `day01_handoff.zip` if the Colab session is new |
| Run date, environment, dbt workspace | _Pending my Colab run._ |

## What ran

Plan for the run: setup and Day 1 restore, **03a** `run_staging_lab` (stg_trips, stg_drivers, stg_gps), **03b** `run_incremental_lab` with my PySpark check on Silver, then the dbt runner for the `base`, `rerun`, `late` and `late_replay` phases, and the save step. Any failed or skipped cell will be listed here.

## Evidence and interpretation

**Grain.** Staging still has one row per *receipt* (144 trips), because typing is not deduplication. Silver has one row per business trip, keyed by `trip_id`. GPS events are never joined into the fare total, because each trip has three events and the fare would be counted three times.

**Expected vs observed** (Bronze receipts / Silver trips / total SAR):

| Scenario | Expected | My observed value |
|---|---|---|
| Staging counts (trips / drivers / GPS) | 144 / 6 / 216 | _pending_ |
| Base | 144 / 72 / 1,794.60 | _pending_ |
| Transform rerun | 144 / 72 / 1,794.60 | _pending_ |
| Late batch `late_003` | 147 / 75 / 1,875.60 | _pending_ |
| Retry same batch | 147 / 75 / 1,875.60 | _pending_ |
| New delivery `late_replay_004` | 150 / 75 / 1,875.60 | _pending_ |
| dbt phases (base, rerun, late, late_replay) | 72, 72, 75, 75 | _pending_ |
| Trips by local date (June 1 / 2 / 3) | 27 / 24 / 24 | _pending_ |

**What this proves:** the MERGE on `trip_id` adds only new business trips, and replays or retries change Bronze but not Silver. dbt reaches the same counts and totals from the same Bronze snapshots.

**What it does not prove:** that fare values are already the approved ones (the correction comes on Day 3), or that the three-day ingestion lookback in dbt would catch data that arrives later than that.

## Rerun and recovery

Late trips belong to June 1 even though they arrive on June 4, so the pipeline filters on ingestion time, not trip date. A filter like `trip_date_local = current_date()` would miss them. The dbt runner works on isolated copies of Bronze and does not touch the Silver table that continues to Day 3. _Pending: any rerun I do and what changed._

## Decision and next step

Use `trip_id` as the Silver merge key and keep Bronze append-only. Next: Day 3, apply the approved fare correction once, using Delta history.
