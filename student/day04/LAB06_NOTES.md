# Day 4 — Lab 06 evidence notes

**Author:** Ziyad Alhumad · **Lab 06 · Validate, quarantine and approve** · LO6, LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 06 — Quality gate with Great Expectations, quarantine and revalidation |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day04/STUDENT.ipynb`](../../day04/STUDENT.ipynb) |
| Inputs | Corrected Day 3 Silver (75 trips, SAR 1,880.60) and `quality_cases.csv` (7 defective rows) |
| Rules | `MASAR_QUALITY_V1` ([quality policy](../../day04/QUALITY_POLICY.md)) |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3, Great Expectations 1.7.0 |
| Run ID | `00bc9c55a0834ecdb2ba968d8392871a` |

## What ran

The **06** cell ran after Lab 05 with no errors. It validated the three candidates with GX and the row policy, wrote the quarantine table and approved only the rechecked candidate.

## Evidence and interpretation

**Grain.** One candidate row is one trip. One bad row can break several GX expectations, so I count rows by *root reason*, not by the number of failed assertions.

| Candidate | Expected | My observed value |
|---|---|---|
| `trusted` | 75 rows, pass | **75 rows, GX success** |
| `mixed` | 82 rows, fail, 7 quarantined | **82 rows, GX failed, 7 quarantined, promotion blocked** |
| `rechecked` | new 75-row candidate, pass | **75 rows, GX success** |
| Silver after the lab | unchanged: 75 trips, SAR 1,880.60 | **unchanged** (`source_silver_untouched`), SAR 1,880.60 |
| Quality checks passed | 9 of 9 | **9 of 9** |

Source: [`day04_quality_latest.json`](../results/day04/day01_bronze_t822q39h/reports/day04_quality_latest.json) and [`mixed_policy.json`](../results/day04/day01_bronze_t822q39h/reports/day04_quality/00bc9c55a0834ecdb2ba968d8392871a/mixed_policy.json). The approved snapshot (`mini_lakehouse/silver/validated_day04/00bc9c55a0834ecdb2ba968d8392871a`) has the same business digest as corrected Silver (`1321d37…4383`). Two extra diagnostics also passed: city distribution 25 / 25 / 25, the same as baseline (distance 0.0, threshold 0.1), and scenario freshness (delivery 240 s old against a 300 s limit; newest event 33,540 s against 43,200 s).

**The seven quarantined rows and their root reason** (from `quality_cases.csv`):

| Row | Root reason |
|---|---|
| (blank `trip_id`) | `MISSING_TRIP_ID` |
| `SYN_BAD002` | `INVALID_FARE` (−5.00) |
| `SYN_BAD003` | `UNKNOWN_DRIVER` (`SYN_D999`) |
| `SYN_BAD004` | `INVALID_TIMESTAMP` (`not-a-timestamp`) |
| `SYN_BAD005` | `INVALID_DURATION` (ends before it starts) |
| `SYN_BAD006` | `INVALID_DISTANCE` (0.00 km) |
| `SYN_BAD007` | `INVALID_CITY` (`UnknownCity`) |

Confirmed: in my run each of the seven quarantined rows had exactly one reason code, matching the table above (one of each), and `native_reasons_match_reference` passed.

**What this proves:** a candidate with any invalid row is blocked as a whole, bad rows are kept with reasons instead of being dropped, and only a separately rechecked candidate is approved.

**What it does not prove:** quality at scale (GX validates a bounded snapshot of up to 500 rows here), or that these seven rules cover every possible defect.

## Rerun and recovery

The failed 82-row candidate and its validation result are kept for diagnosis. Trusted Silver is never overwritten by the gate. The failed 82-row candidate stays in `mini_lakehouse/staging/day04_quality/00bc9c55a0834ecdb2ba968d8392871a` and the seven rows in `mini_lakehouse/quarantine/day04/00bc9c55a0834ecdb2ba968d8392871a`. GX Data Docs exist for all three cases. I ran the cell once.

## Decision and next step

Approve only the rechecked 75-row snapshot for Day 5. Governance decisions are in [`GOVERNANCE.md`](../GOVERNANCE.md).
