# Governance evidence

**Author:** Ziyad Alhumad · **Repository:** [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) · [Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

This note covers a synthetic training exercise. It is not legal advice or a compliance certificate.

## Dataset and ownership

- **Dataset:** `MASAR_SMALL_V1` in `data/masar-small-v1`, a fixed synthetic dataset for a fictional transport company (manifest SHA-256 `20a7e45b…68e3`). It contains no real people, phone numbers, ID numbers or real GPS traces, and I added none.
- **Permitted use:** learning ingestion, quality, traceability and controlled downstream use in SDA-DSC-214.
- **Roles** (all held by me as one learner in this exercise):

| Role | Responsibility here |
|---|---|
| Data owner | Approves the purpose and who may read each layer. |
| Operator | Runs the notebooks and investigates failed runs. |
| Data steward | Explains the quality rules, the seven defects and the quarantine reasons. |
| Consumer | Uses only approved snapshots (Day 5 reads the rechecked 75-trip snapshot). |

In a real team, a change to a quality rule would be reviewed by the data steward and approved by the data owner before it reaches production.

## Lineage and access

**Events:** `gps*.ndjson` files (with SHA-256) → Kafka producer acknowledgments → topic, partition and offset → raw Delta event table with checkpoint → distinct-event snapshot. In my run: topic `masar-day04-fa2df88221c84d3ca4ac148b4b8f0ae2`, raw table `mini_lakehouse/bronze/gps_stream/fa2df88221c84d3ca4ac148b4b8f0ae2`, distinct events in `mini_lakehouse/silver/gps_events_day04/fa2df88221c84d3ca4ac148b4b8f0ae2` (217 events from 219 messages). Evidence: [`day04_stream_latest.json`](results/day04/day01_bronze_t822q39h/reports/day04_stream_latest.json).

**Trips:** Bronze (Day 1) → Silver merged on `trip_id` (Day 2) → corrected Silver, revision 2 (Day 3) → isolated quality candidates → quarantine, or a separately revalidated snapshot → Day 5 input. In my run: quality run `00bc9c55a0834ecdb2ba968d8392871a`, failed candidate `mini_lakehouse/staging/day04_quality/00bc9c55a0834ecdb2ba968d8392871a` (82 rows), quarantine `mini_lakehouse/quarantine/day04/00bc9c55a0834ecdb2ba968d8392871a` (7 rows) and approved snapshot `mini_lakehouse/silver/validated_day04/00bc9c55a0834ecdb2ba968d8392871a` (75 trips, SAR 1,880.60). Evidence: [`day04_quality_latest.json`](results/day04/day01_bronze_t822q39h/reports/day04_quality_latest.json).

| Layer | Intended access |
|---|---|
| Bronze / raw events | Operator and steward only. Keeps every delivery and the raw identifiers. |
| Silver | Pipeline and steward. Trusted business rows, one per trip. |
| Quarantine | Steward only, for diagnosis. Never read by reports. |
| Approved snapshot / Gold | Consumers (BI and AI). No raw delivery metadata needed. |

**Implemented in this lab:** the broker listens on loopback only, inputs are fixed synthetic files, each run has separate paths, validation checks run before approval, bad rows go to quarantine, and reports are preserved.

**Design proposals, not implemented here:** user authentication, TLS, multi-user permissions and row-level access policies. A folder name or a passing GX report does not enforce any of these. No credentials are stored in the repository.

## Quality and retention

- Quality evidence: [`day04/LAB06_NOTES.md`](day04/LAB06_NOTES.md) and `reports/day04_quality_latest.json`. The failed 82-row candidate is kept for diagnosis; only the rechecked 75-row snapshot is approved.
- **Retention:** learning evidence is kept until submission and the organizer's review are complete. The broker's 168-hour setting is an exercise value, not an organizational or legal retention period. Kafka log retention and Delta version retention are separate mechanisms.
- **Erasure:** in this exercise, data is removed only by deleting a whole run workspace after assessment. Checkpoints and volumes are not deleted to hide a failure. With real personal data, erasure would also need to reach older Delta versions, archives and the broker log, which this exercise does not do.
- **Transfer:** the daily handoff ZIP carries Delta tables, reports, GX files and Spark checkpoints, but not the broker's data volume. Raw data, quarantine, broker storage and local GX folders stay out of ordinary Git commits.
- Before using this design with real data, the organization's privacy, access and retention rules and the SDAIA references (S10–S12 in [day04/SOURCES.md](../day04/SOURCES.md)) would apply.
