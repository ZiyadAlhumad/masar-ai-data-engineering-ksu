# Day 5 — Lab 08 evidence notes

**Author:** Ziyad Alhumad · **Lab 08 · Serve, export and explain AI/BI outputs** · LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 08 — Read the selected release, export eight tables, Spark SQL summary and AI feature/label checks |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb) |
| Input | The release selected by my Lab 07 run |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3 |
| Release / serving run | `ab6e874d57e64567823853d67faa3682` / `2dd792e72ddb43f59d6d8d009763c64a` |

## What ran

The **08** cell verified the selected release, exported its eight tables to CSV, ran the Spark SQL summary and printed the AI feature/label examples. The final save cell then ran. No errors, nothing skipped.

## Evidence and interpretation

| Check | Expected | My observed value |
|---|---|---|
| Validated products / CSV exports | 8 / 8 | **8 / 8** |
| Reconciled trips / fares | 75 / SAR 1,880.60 | **75 / SAR 1,880.60** |
| Distinct GPS events in the fact table | 217 | **217** |
| AI feature / label rows | 3 / 3 | **3 / 3** |
| Label status | all `UNOBSERVED`, null target | **all 3 `UNOBSERVED`**, null target and availability time |
| Serving checks passed | 16 of 16 | **16 of 16** |

Source: [`day05_serving_latest.json`](../results/day05/day01_bronze_t822q39h/reports/day05_serving_latest.json) and the CSV exports in [`reports/serving/2dd792e72ddb43f59d6d8d009763c64a/`](../results/day05/day01_bronze_t822q39h/reports/serving/2dd792e72ddb43f59d6d8d009763c64a/).

**BI summary from my run:**

| Zone | Trips | Fares (SAR) |
|---|---:|---:|
| Z_DAMMAM | 25 | 670.40 |
| Z_JEDDAH | 25 | 625.20 |
| Z_RIYADH | 25 | 585.00 |
| **Total** | **75** | **1,880.60** |

**AI feature example from my run:** `Z_DAMMAM` at cutoff `2026-06-04T03:05:00Z`, predicting the hour `04:00Z`, history window from `2026-06-03T03:05:00Z`: `completed_trips_24h = 8`, `avg_duration_seconds_24h = 1470.00`, `history_available = true`. All three zones had 8 completed trips in their window. The matching label row has `target_trip_count = None` and `label_status = UNOBSERVED`.

**Why 75 fact rows and 3 feature rows is not data loss:** `bi.fact_trips` has one row per trip, while `ai.zone_hourly_features` has one row per zone at a fixed cutoff. The trips are summarized into the features (trips completed in the previous 24 hours), not dropped.

**Why the labels are empty:** the labels describe a future hour that this dataset never observes. Storing them as `UNOBSERVED` with a null target keeps them from being read as "zero trips", and keeping labels in their own table prevents future information from leaking into the features.

**Events are counted before joining:** GPS events are counted per trip first and then joined to the trip, so a trip's fare is never repeated once per event.

**What this proves:** every served table reconciles to the same 75 approved trips and SAR 1,880.60, and features use only data available at the cutoff.

**What it does not prove:** model accuracy (no model is trained), BI dashboard behaviour, or production freshness.

## Rerun and recovery

The exports are read from the selected release by recorded version, so rerunning the cell gives the same business content. I ran the cell once. The CSV exports carry SHA-256 hashes in the serving report, so a later export can be compared file by file against release `ab6e874d57e64567823853d67faa3682`.

## Decision and next step

Hand the eight CSV exports and the release manifest to BI/AI consumers, and keep labels separate until their hour is observed. Next: final project README and submission.
