# Day 5 — Lab 08 evidence notes

**Author:** Ziyad Alhumad · **Lab 08 · Serve, export and explain AI/BI outputs** · LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 08 — Read the selected release, export eight tables, Spark SQL summary and AI feature/label checks |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb) |
| Input | The release selected by my Lab 07 run |
| Run date, environment, release | _Pending my Colab run._ |

## What ran

Plan for the run: the **08** cell, which verifies the recorded table versions of the selected release, exports its eight tables to CSV, runs the Spark SQL summary and prints AI feature/label examples, then the final save cell. Any failed or skipped cell will be listed here.

## Evidence and interpretation

| Check | Expected | My observed value |
|---|---|---|
| Validated products / CSV exports | 8 / 8 | _pending_ |
| Reconciled trips / fares | 75 / SAR 1,880.60 | _pending_ |
| Distinct GPS events in the fact table | 217 | _pending_ |
| AI feature / label rows | 3 / 3 | _pending_ |
| Label status | all `UNOBSERVED`, null target | _pending_ |
| Serving checks passed | 16 of 16 | _pending_ |

**Why 75 fact rows and 3 feature rows is not data loss:** `bi.fact_trips` has one row per trip, while `ai.zone_hourly_features` has one row per zone at a fixed cutoff. The trips are summarized into the features (trips completed in the previous 24 hours), not dropped.

**Why the labels are empty:** the labels describe a future hour that this dataset never observes. Storing them as `UNOBSERVED` with a null target keeps them from being read as "zero trips", and keeping labels in their own table prevents future information from leaking into the features.

**Events are counted before joining:** GPS events are counted per trip first and then joined to the trip, so a trip's fare is never repeated once per event.

**What this proves:** every served table reconciles to the same 75 approved trips and SAR 1,880.60, and features use only data available at the cutoff.

**What it does not prove:** model accuracy (no model is trained), BI dashboard behaviour, or production freshness.

## Rerun and recovery

The exports are read from the selected release by recorded version, so rerunning the cell gives the same business content. _Pending: anything I observe on rerun._

## Decision and next step

Hand the eight CSV exports and the release manifest to BI/AI consumers, and keep labels separate until their hour is observed. Next: final project README and submission.
