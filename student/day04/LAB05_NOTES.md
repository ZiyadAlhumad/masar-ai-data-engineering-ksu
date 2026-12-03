# Day 4 — Lab 05 evidence notes

**Author:** Ziyad Alhumad · **Lab 05 · Receive and reconcile Kafka events** · LO5, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 05 — Kafka to Delta with checkpoint restart, replay and late event |
| Repository | [ZiyadAlhumad/masar-ai-data-engineering-ksu](https://github.com/ZiyadAlhumad/masar-ai-data-engineering-ksu) |
| Notebook | [`day04/STUDENT.ipynb`](../../day04/STUDENT.ipynb) |
| Dataset | `data/masar-small-v1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Inputs | `gps.ndjson` (216), `gps_replay.ndjson` (2 repeated events), `gps_late.ndjson` (1 new event); my Day 3 workspace restored from `day03_handoff.zip` |
| Run date | 2026-12-03 |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, Spark 3.5.8, Delta Lake 3.3.3, local Kafka broker inside Colab (`STARTED_HEALTHY_LOCAL_BROKER`) |
| Topic / run ID | `masar-day04-fa2df88221c84d3ca4ac148b4b8f0ae2` / `fa2df88221c84d3ca4ac148b4b8f0ae2` |

## What ran

I ran [`day04/STUDENT.ipynb`](../../day04/STUDENT.ipynb) top to bottom in Colab: all 7 code cells executed with no errors. That covered setup and the Day 3 restore (`RESTORED_IN_SEPARATE_WORKSPACE`), starting the local broker, the **05** cell (`run_stream_lab`: base, restart, replay, late) with my `event_id` check, Lab 06, and stopping the broker (`STOP_REQUESTED`) before the save step. Nothing was skipped.

## Evidence and interpretation

**Grain.** A *transport row* is one Kafka message that reached the Delta raw table. A *business event* is one `event_id`. A replayed message is a new delivery of an event we already have, so it adds a transport row but not an event.

| Phase | Expected transport rows / distinct events | My observed value |
|---|---|---|
| Base | 216 / 216 | **216 / 216** |
| Restart from checkpoint | 216 / 216 | **216 / 216** |
| Replay of 2 events | 218 / 216 | **218 / 216** |
| Late event | 219 / 217 | **219 / 217** |
| My `event_id` distinct check | 217 | **217** (`Distinct business-event keys: 217`) |
| Stream checks passed | 13 of 13 | **13 of 13** |

Source: [`day04_stream_latest.json`](../results/day04/day01_bronze_t822q39h/reports/day04_stream_latest.json) and the producer/consumer receipts in [`reports/day04/fa2df88221c84d3ca4ac148b4b8f0ae2/`](../results/day04/day01_bronze_t822q39h/reports/day04/fa2df88221c84d3ca4ac148b4b8f0ae2/). The broker acknowledged 216 + 2 + 1 messages (the late event landed at partition 0, offset 110), and `producer_consumer_offsets_reconcile` passed. All four phases used the same checkpoint (`checkpoints/day04/gps_fa2df88221c84d3ca4ac148b4b8f0ae2`); the restart kept the same query identity with a new execution ID and read nothing new. Every event links to a trusted trip, and the replayed messages carried events that were already stored, so the distinct-event count stayed at 216 until the late event arrived.

**What this proves:** restarting from the checkpoint does not re-read messages already processed, replays are visible as extra deliveries but do not create new events, and a late event is added when it arrives.

**What it does not prove:** exactly-once delivery from Kafka in general, behaviour with several partitions or consumers, or anything about a secured or production broker.

## Rerun and recovery

The four phases share one topic and checkpoint. Running the whole cell again creates a fresh topic and checkpoint, so it is a new experiment, not a second restart. The checkpoint is part of the handoff archive; the broker's data volume is not. I ran the streaming cell once, so all four phases belong to one experiment. The raw table is `mini_lakehouse/bronze/gps_stream/fa2df88221c84d3ca4ac148b4b8f0ae2` and the distinct-event table is `mini_lakehouse/silver/gps_events_day04/fa2df88221c84d3ca4ac148b4b8f0ae2`; both are in `day04_handoff.zip` on my Drive.

## Decision and next step

Keep every delivery in the raw event table and treat `event_id` as the business identity downstream. Next: Lab 06 quality gate.
