# Day 5 — Lab 07 evidence notes

**Author:** Ziyad Alhumad · **Lab 07 · Build Gold, BI and AI products with a safe release** · LO6, LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 07 — Eight contracted Delta products, failed candidate and recovery |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb) |
| Inputs | My Day 4 approved snapshot (75 trips, SAR 1,880.60) and distinct events (217), restored from `day04_handoff.zip` |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3 |
| Releases | first good `aaa4771c467c424d8b1555581a404656`, failed candidate `32059654fcb949838d722cedd54b7303`, rebuild `ab6e874d57e64567823853d67faa3682` (selected) |

## What ran

I ran [`day05/STUDENT.ipynb`](../../day05/STUDENT.ipynb) top to bottom in Colab: all 6 code cells executed with no errors. The **07** cell built a good release, ran a deliberately failing candidate, kept the good release selected, then rebuilt and compared. Nothing was skipped.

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
| Good release: products built | 8 | **8** |
| Failing candidate | rejected, last good release stays selected | **`InjectedFailure` after table 1** (only `gold.zone_hourly_demand` written); no release committed, previous pointer preserved |
| Rebuild matches the first release's business content | yes | **yes** (`content_equal`), with a new release ID |
| Recovery checks passed | 4 of 4 | **4 of 4** |
| Selected input versions | Day 4 approved trips and distinct events | events `gps_events_day04/fa2df882…` v0 (217 rows), plus the Day 4 approved trip snapshot, pinned by the stream and quality report hashes |

Sources: [`day05_recovery.json`](../results/day05/day01_bronze_t822q39h/reports/day05_recovery.json), [`day05_failures/32059654fcb949838d722cedd54b7303.json`](../results/day05/day01_bronze_t822q39h/reports/day05_failures/32059654fcb949838d722cedd54b7303.json) and the two release manifests under [`mini_lakehouse/serving_releases/`](../results/day05/day01_bronze_t822q39h/mini_lakehouse/serving_releases/). Observed row counts per product: 75, 18, 3, 6, 3, 75, 3 and 3, the same as the table above. Both releases use the fixed cutoff `as_of_utc = 2026-06-04T03:05:00Z`.

**What this proves:** consumers only ever see a release that passed its checks, and a failed build does not replace the last good one.

**What it does not prove:** a deployed service, access control on the products, or that the AI features would make a good model.

## Rerun and recovery

The release pointer only moves to a candidate after it passes. A rebuild from the same inputs should give the same business content even though IDs and timestamps differ. In my run the failed candidate stopped after writing one table and never produced a release manifest, so the pointer stayed on the first release until the rebuild passed. The report notes its own limit: the rebuild ran in the same Spark session, so it is not an independent fresh-environment validation.

## Decision and next step

Serve BI and AI from the selected release only. Next: Lab 08, export and check the served tables.
