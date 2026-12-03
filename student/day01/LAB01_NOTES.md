# Day 1 — Lab 01 evidence notes

**Author:** Ziyad Alhumad · **Lab 01 · Land and inspect raw feeds** · LO1, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 01 — Land and inspect raw feeds |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu), based on `almiyead-rgb/masar-ai-data-engineering-ksu` at `e5d3d69` |
| Notebook | [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU (runtime 2026.07), Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3 (all direct package pins matched in [`runtime_preflight.json`](../results/day01/runtime_preflight.json)) |
| Workspace / run | `outputs/day01_bronze_t822q39h`, run ID `2da1f1258fea4221b0765345ffef6466` |

## What ran

I ran [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb) top to bottom in Colab: all 8 code cells executed with no errors. That covered setup, source inspection (manifest hash check and profiling), Bronze ingestion of `trips`, `drivers` and `gps_events` as batch `base_001`, a trips redelivery as `replay_002`, then `verify_bronze` and `record_bronze_success`. Nothing was skipped.

## Evidence and interpretation

**Grain.** One Bronze trips row is one *receipt* of a trip in one delivery, not one business trip. The business key is `trip_id`.

**Expected vs observed** (from [`bronze.json`](../results/day01/day01_bronze_t822q39h/reports/bronze.json) and [`source_inspection.json`](../results/day01/day01_bronze_t822q39h/reports/source_inspection.json)):

| Check | Expected | My observed value |
|---|---|---|
| Bronze trip receipts after replay | 144 | **144** (`base_001` = 72, `replay_002` = 72) |
| Distinct `trip_id` | 72 | **72** (key-check cell printed `Distinct values: 72`) |
| Drivers / GPS events | 6 / 216 | **6 / 216** |
| City labels changed by trim + title-case | 10 | **10** (` riyadh ` ×4, ` jeddah ` ×3, ` dammam ` ×3) |

All seven Bronze checks passed, including `payloads_and_source_hashes_preserved` and `initial_snapshot_retained`. Both trip deliveries have the same payload digest (`7257378…66ba`), which confirms the replay was the identical file. The trips table has two Delta commits (versions 0 and 1); drivers and GPS events have one each. Source profiling found no duplicate keys, no trips without a driver, no events without a trip and no invalid coordinates, and every trip has three GPS events.

**What this proves:** the files matched the manifest, every delivery was written as a real Delta commit with its metadata, and a redelivery adds receipts without changing the number of business trips.

**What it does not prove:** that the trip values are correct, that the city labels are clean (Bronze keeps them as they arrived), or any exactly-once guarantee beyond this single-writer lab.

**Quality notes:**
- *Observed issue:* 10 of 72 trip rows have city labels with extra spaces and lower case (e.g. ` riyadh `). After trim + title-case, each city has exactly 24 trips. They stay unchanged in Bronze and get normalized in Silver.
- *Risk:* the same file delivered again would double trip counts if anyone counted Bronze rows directly.
- *Risk:* a late file could contain trips for days that were already reported.
- *Risk:* GPS events are stored as `raw_json`, so a malformed event would only surface when it is parsed later.

## Rerun and recovery

Re-running the notebook from the top creates a new workspace under `outputs/` and leaves earlier attempts alone. Calling ingestion again with the same batch ID is rejected. When comparing runs, counts and hashes must match, while `_ingested_at` and workspace names are expected to differ. I did one complete run; the successful workspace is recorded in [`day01_bronze_success.json`](../results/day01/day01_bronze_success.json) so Lab 02 and Day 2 reuse it. The full workspace is in `day01_handoff.zip` on my Drive.

## Decision and next step

Keep Bronze append-only and deduplicate only in Silver, by `trip_id`. Next: reuse this successful workspace for the Lab 02 scan comparison.
