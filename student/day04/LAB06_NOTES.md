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
| Run date, environment, GX version, run ID | _Pending my Colab run._ |

## What ran

Plan for the run: the **06** cell after Lab 05, which validates three candidates (`trusted`, `mixed`, `rechecked`) with GX and the row policy, writes quarantine and approves only a passing candidate. Any failed or skipped cell will be listed here.

## Evidence and interpretation

**Grain.** One candidate row is one trip. One bad row can break several GX expectations, so I count rows by *root reason*, not by the number of failed assertions.

| Candidate | Expected | My observed value |
|---|---|---|
| `trusted` | 75 rows, pass | _pending_ |
| `mixed` | 82 rows, fail, 7 quarantined | _pending_ |
| `rechecked` | new 75-row candidate, pass | _pending_ |
| Silver after the lab | unchanged: 75 trips, SAR 1,880.60 | _pending_ |
| Quality checks passed | 9 of 9 | _pending_ |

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

_Pending: confirm these reasons against the quarantine records from my run._

**What this proves:** a candidate with any invalid row is blocked as a whole, bad rows are kept with reasons instead of being dropped, and only a separately rechecked candidate is approved.

**What it does not prove:** quality at scale (GX validates a bounded snapshot of up to 500 rows here), or that these seven rules cover every possible defect.

## Rerun and recovery

The failed 82-row candidate and its validation result are kept for diagnosis. Trusted Silver is never overwritten by the gate. _Pending: anything I observe on rerun._

## Decision and next step

Approve only the rechecked 75-row snapshot for Day 5. Governance decisions are in [`GOVERNANCE.md`](../GOVERNANCE.md).
