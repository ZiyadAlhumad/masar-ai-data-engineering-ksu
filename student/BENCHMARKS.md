# Benchmark evidence

**Author:** Ziyad Alhumad · **Repository:** [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) · [Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Day 1 · CSV vs Delta scan (Lab 02)

### Measurement contract

| Item | Setting |
|---|---|
| Question | How long does a row-count + fare-total aggregate take on the same 72 trips read from `trips.csv` and from Bronze Delta **version 0**? |
| Input | `data/masar-small-v1/trips.csv` (72 rows) vs Delta version 0 of the Lab 01 Bronze trips table (72 rows). Not the 144-row table after replay. |
| Environment | Google Colab CPU runtime, local Spark (`local[2]`). Exact versions are recorded from the run below. |
| Warm-up | One unmeasured run per variant. |
| Repeats | Four measured runs per variant, alternating CSV-first and Delta-first. |
| Caching | No explicit DataFrame cache. OS, JVM and metadata caches are not controlled, so this is a warm repeated read, not a cold-cache test. |
| Timed scope | Query creation, planning, execution and `collect()`. Excludes Spark startup, ingestion and package installation. |
| Equal-result test | Both variants must return the same row count and fare total as independent Decimal arithmetic before any timing counts. |

### Observed values

_Pending my Colab run: median, minimum and maximum per variant, taken from `reports/benchmark.json`._

Cost model: the results are in hypothetical teaching units, kept apart from the timings above. _Pending my Colab run: always-on and scheduled totals, plus the break-even and counterexample cases, taken from `reports/cost_model_result.json`._

### Limits

- 72 rows on one Colab machine is far too small to show how either format scales. Fixed overhead (planning, opening files, reading the Delta log) dominates at this size.
- A faster or slower result here says nothing about cloud cost or production speed, and it does not promise a speed-up for Delta.
- Colab hardware and neighbouring load vary between sessions, so timings from different runs are not directly comparable.
- The cost model is arithmetic on stated assumptions, not a bill or a provider comparison.
