# Day 5 — Lab 07 evidence notes

**Author:** Ziyad Alhumad · **Lab 07 · Build Gold, BI and AI products with a safe release** · LO6, LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 07 — Eight contracted Delta products, failed candidate and recovery |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb) |
| Inputs | My Day 4 approved snapshot (75 trips, SAR 1,880.60) and distinct events (217), restored from `day04_handoff.zip` |
| Run date, environment, release IDs | _Pending my Colab run._ |

## What ran

Plan for the run: setup and Day 4 restore, then the **07** cell, which builds a good release, tries a deliberately failing candidate, keeps the last good release selected, and rebuilds and compares. Any failed or skipped cell will be listed here.

## Evidence and interpretation

**Product grains** (from [the table contracts](../../day05/DATA_PRODUCTS.md)):

| Product | One row is | Expected rows |
|---|---|---|
| `gold.zone_hourly_demand` | one city zone and UTC trip-start hour | 75 groups, summing to 75 trips |
| `gold.driver_daily` | one driver and local date | 18 |
| `bi.dim_zone` | one zone | 3 |
| `bi.dim_driver` | one driver | 6 |
| `bi.dim_date` | one local date | 3 |
| `bi.fact_trips` | one trip | 75 |
| `ai.zone_hourly_features` | one zone + cutoff + prediction hour | 3 |
| `ai.zone_hourly_labels` | one zone + prediction hour | 3, all `UNOBSERVED` |

| Check | Expected | My observed value |
|---|---|---|
| Good release: products built | 8 | _pending_ |
| Failing candidate | rejected, last good release stays selected | _pending_ |
| Rebuild matches the first release's business content | yes | _pending_ |
| Recovery checks passed | 4 of 4 | _pending_ |
| Selected input versions | Day 4 approved trips and distinct events | _pending_ |

**What this proves:** consumers only ever see a release that passed its checks, and a failed build does not replace the last good one.

**What it does not prove:** a deployed service, access control on the products, or that the AI features would make a good model.

## Rerun and recovery

The release pointer only moves to a candidate after it passes. A rebuild from the same inputs should give the same business content even though IDs and timestamps differ. _Pending: release IDs and recovery details from `reports/day05_recovery.json`._

## Decision and next step

Serve BI and AI from the selected release only. Next: Lab 08, export and check the served tables.
