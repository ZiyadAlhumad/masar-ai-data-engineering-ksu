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
| Run date | 2026-12-03 (dbt run 02:53–02:56 UTC) |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8, dbt-spark 1.9.1 |
| dbt workspace | `dbt_validation_xdp52eur` (isolated copy of the Bronze snapshots) |

## What ran

I ran [`day02/STUDENT.ipynb`](../../day02/STUDENT.ipynb) top to bottom in Colab: all 7 code cells executed with no errors. That covered setup and the Day 1 restore (status `RESTORED_IN_SEPARATE_WORKSPACE`), **03a** `run_staging_lab`, **03b** `run_incremental_lab` with my PySpark check, the dbt runner (17 dbt commands: stage, gate, freshness and build for each of the four phases, plus documentation), and the save step. Nothing was skipped.

## Evidence and interpretation

**Grain.** Staging still has one row per *receipt* (144 trips), because typing is not deduplication. Silver has one row per business trip, keyed by `trip_id`. GPS events are never joined into the fare total, because each trip has three events and the fare would be counted three times.

**Expected vs observed** (Bronze receipts / Silver trips / total SAR):

| Scenario | Expected | My observed value |
|---|---|---|
| Staging counts (trips / drivers / GPS) | 144 / 6 / 216 | **144 / 6 / 216** |
| Base | 144 / 72 / 1,794.60 | **144 / 72**, Silver v0 |
| Transform rerun | 144 / 72 / 1,794.60 | **144 / 72**, Silver v0, same business digest as base |
| Late batch `late_003` | 147 / 75 / 1,875.60 | **147 / 75**, Silver v1 |
| Retry same batch | 147 / 75 / 1,875.60 | **147 / 75**, Silver v1, unchanged digest |
| New delivery `late_replay_004` | 150 / 75 / 1,875.60 | **150 / 75 / 1,875.60**, Silver v1, unchanged digest |
| dbt phases (base, rerun, late, late_replay) | 72, 72, 75, 75 | **72, 72, 75, 75** · SAR 1,794.60, 1,794.60, 1,875.60, 1,875.60 · status `PASSED_DBT_NATIVE` |
| Trips by local date (June 1 / 2 / 3) | 27 / 24 / 24 | **27 / 24 / 24** |
| My PySpark check (03b) | 75 / 1,875.60 | **`{'trips': 75, 'total_fare': Decimal('1875.60')}`** |

Sources: [`day02_staging_latest.json`](../results/day02/day01_bronze_t822q39h/reports/day02_staging_latest.json), [`day02_silver.json`](../results/day02/day01_bronze_t822q39h/reports/day02_silver.json), [`day02_expected_vs_actual.json`](../results/day02/day01_bronze_t822q39h/reports/day02_expected_vs_actual.json) and [`dbt_attempt.json`](../results/day02/dbt_validation_xdp52eur/reports/dbt_attempt.json).

All five staging checks and all five Silver checks passed, including `all_scenarios_match_independent_oracle` and `replay_preserves_business_content`. The retry and the redelivery did not create a new Silver version: the table stayed at version 1 with the same business digest (`0d16e27…c6e0`), so only the late batch changed Silver. The dbt base phase produced the same business digest (`436a9e8…423e`) as the Spark Silver base, so both routes agree row for row, not just on totals. The three late trips (`SYN_LATE001`–`003`, SAR 25 + 27 + 29 = 81.00) are all dated June 1.

**What this proves:** the MERGE on `trip_id` adds only new business trips, and replays or retries change Bronze but not Silver. dbt reaches the same counts and totals from the same Bronze snapshots.

**What it does not prove:** that fare values are already the approved ones (the correction comes on Day 3), or that the three-day ingestion lookback in dbt would catch data that arrives later than that.

## Rerun and recovery

Late trips belong to June 1 even though they arrive on June 4, so the pipeline filters on ingestion time, not trip date. A filter like `trip_date_local = current_date()` would miss them. The dbt runner works on isolated copies of Bronze and does not touch the Silver table that continues to Day 3. The transform rerun and same-batch retry are built into 03b and both left Silver unchanged. dbt's own Delta table reached version 13 over the four phases, which shows that each phase committed, but its row content only changed at the `late` phase. I did one full run; the cumulative state is in `day02_handoff.zip` on my Drive.

## Decision and next step

Use `trip_id` as the Silver merge key and keep Bronze append-only. Next: Day 3, apply the approved fare correction once, using Delta history.
