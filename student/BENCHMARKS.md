# Benchmark evidence

**Author:** Ziyad Alhumad · **Repository:** [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) · [Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Day 1 · CSV vs Delta scan (Lab 02)

### Measurement contract

| Item | Setting |
|---|---|
| Question | How long does a row-count + fare-total aggregate take on the same 72 trips read from `trips.csv` and from Bronze Delta **version 0**? |
| Input | `data/masar-small-v1/trips.csv` (72 rows) vs Delta version 0 of the Lab 01 Bronze trips table (72 rows). Not the 144-row table after replay. |
| Environment | Google Colab CPU (runtime 2026.07), Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, Spark local mode. Run on 2026-12-03, workspace `day01_bronze_t822q39h`. |
| Warm-up | One unmeasured run per variant. |
| Repeats | Four measured runs per variant, alternating CSV-first and Delta-first. |
| Caching | No explicit DataFrame cache. OS, JVM and metadata caches are not controlled, so this is a warm repeated read, not a cold-cache test. |
| Timed scope | Query creation, planning, execution and `collect()`. Excludes Spark startup, ingestion and package installation. |
| Equal-result test | Both variants must return the same row count and fare total as independent Decimal arithmetic before any timing counts. |

### Observed values

From [`benchmark.json`](results/day01/day01_bronze_t822q39h/reports/benchmark.json). Equal-result check passed: both returned 72 rows and SAR 1,794.60.

| Variant | Median (s) | Min (s) | Max (s) | Samples (s) |
|---|---:|---:|---:|---|
| CSV | 0.220 | 0.174 | 0.280 | 0.280, 0.174, 0.232, 0.208 |
| Delta v0 | 1.522 | 1.405 | 1.564 | 1.548, 1.497, 1.564, 1.405 |

Round order: CSV→Delta, Delta→CSV, CSV→Delta, Delta→CSV. Delta was slower in every round, so the order did not explain the gap.

Cost model: the results are in hypothetical teaching units, kept apart from the timings above. From [`cost_model_result.json`](results/day01/day01_bronze_t822q39h/reports/cost_model_result.json) (TU = hypothetical teaching units, not currency):

| Work hours/day | Always-on (TU) | Scheduled (TU) | Difference |
|---:|---:|---:|---:|
| 2 (base) | 1,460 | 185 | 1,275 |
| 8 | 1,460 | 545 | 915 |
| 23.25 (break-even) | 1,460 | 1,460 | 0 |
| 23.75 (counterexample) | 1,460 | 1,490 | −30 |

### Limits

- 72 rows on one Colab machine is far too small to show how either format scales. Fixed overhead (planning, opening files, reading the Delta log) dominates at this size.
- A faster or slower result here says nothing about cloud cost or production speed, and it does not promise a speed-up for Delta.
- Colab hardware and neighbouring load vary between sessions, so timings from different runs are not directly comparable.
- The cost model is arithmetic on stated assumptions, not a bill or a provider comparison.

## Day 3 · OPTIMIZE on a compaction copy (Lab 04b)

### Measurement contract

`OPTIMIZE` runs on a separate copy of Silver, not the continuing table. The lab records `numFiles` and `sizeInBytes` before and after, and checks that the business values are unchanged.

### Observed values

From [`day03_maintenance_latest.json`](results/day03/day01_bronze_t822q39h/reports/day03_maintenance_latest.json), run on 2026-12-03:

| | Files | Size (bytes) |
|---|---:|---:|
| Before OPTIMIZE | 4 | 28,486 |
| After OPTIMIZE | 1 | 12,739 |

The check `compaction_preserves_values` passed, and the report records `speedup_claimed: false`. The size dropped by more than half, probably because four small files each repeat Parquet footer and column metadata that one file stores only once.

### Limits

A file count is not a speed measurement. With a few small files, compaction may change little, and no query timing is taken here, so this shows what OPTIMIZE did to the files, not that it made anything faster.

