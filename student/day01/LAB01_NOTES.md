# Day 1 — Lab 01 evidence notes

**Author:** Ziyad Alhumad · **Lab 01 · Land and inspect raw feeds** · LO1, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 01 — Land and inspect raw feeds |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu), based on `almiyead-rgb/masar-ai-data-engineering-ksu` at `e5d3d69` |
| Notebook | [`day01/STUDENT.ipynb`](../../day01/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Run date, environment, workspace | _Pending my Colab run (from `runtime_preflight.json` and the workspace folder name)._ |

## What ran

Plan for the run: the setup cell, source inspection (manifest hash check and profiling), Bronze ingestion of `trips`, `drivers` and `gps_events` as batch `base_001`, a trips redelivery as `replay_002`, then `verify_bronze` and `record_bronze_success`. Any cell that fails or is skipped will be listed here after the run.

## Evidence and interpretation

**Grain.** One Bronze trips row is one *receipt* of a trip in one delivery, not one business trip. The business key is `trip_id`.

**What I expect to see** (from the course contract, to be checked against my run):

| Check | Expected | My observed value |
|---|---|---|
| Bronze trip receipts after replay | 144 | _pending_ |
| Distinct `trip_id` | 72 | _pending_ |
| Drivers / GPS events | 6 / 216 | _pending_ |
| City labels changed by trim + title-case | 10 | _pending_ |

**What this proves:** the files matched the manifest, every delivery was written as a real Delta commit with its metadata, and a redelivery adds receipts without changing the number of business trips.

**What it does not prove:** that the trip values are correct, that the city labels are clean (Bronze keeps them as they arrived), or any exactly-once guarantee beyond this single-writer lab.

**Quality notes:**
- *Observed issue:* city labels with extra spaces and lower-case letters. They stay unchanged in Bronze and get normalized in Silver.
- *Risk:* the same file delivered again would double trip counts if anyone counted Bronze rows directly.
- *Risk:* a late file could contain trips for days that were already reported.
- *Risk:* GPS events are stored as `raw_json`, so a malformed event would only surface when it is parsed later.

## Rerun and recovery

Re-running the notebook from the top creates a new workspace under `outputs/` and leaves earlier attempts alone. Calling ingestion again with the same batch ID is rejected. When comparing runs, counts and hashes must match, while `_ingested_at` and workspace names are expected to differ. _Pending: any rerun I do and what changed._

## Decision and next step

Keep Bronze append-only and deduplicate only in Silver, by `trip_id`. Next: reuse this successful workspace for the Lab 02 scan comparison.
