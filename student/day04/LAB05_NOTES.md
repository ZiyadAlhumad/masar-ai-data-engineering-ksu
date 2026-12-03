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
| Run date, environment, topic / run ID | _Pending my Colab run._ |

## What ran

Plan for the run: setup and Day 3 restore, the local Kafka broker, then the **05** cell (`run_stream_lab`): base ingestion, clean restart from the same checkpoint, deliberate replay and late arrival, followed by my distinct `event_id` check. Any failed or skipped cell will be listed here.

## Evidence and interpretation

**Grain.** A *transport row* is one Kafka message that reached the Delta raw table. A *business event* is one `event_id`. A replayed message is a new delivery of an event we already have, so it adds a transport row but not an event.

| Phase | Expected transport rows / distinct events | My observed value |
|---|---|---|
| Base | 216 / 216 | _pending_ |
| Restart from checkpoint | 216 / 216 | _pending_ |
| Replay of 2 events | 218 / 216 | _pending_ |
| Late event | 219 / 217 | _pending_ |
| My `event_id` distinct check | 217 | _pending_ |
| Stream checks passed | 13 of 13 | _pending_ |

**What this proves:** restarting from the checkpoint does not re-read messages already processed, replays are visible as extra deliveries but do not create new events, and a late event is added when it arrives.

**What it does not prove:** exactly-once delivery from Kafka in general, behaviour with several partitions or consumers, or anything about a secured or production broker.

## Rerun and recovery

The four phases share one topic and checkpoint. Running the whole cell again creates a fresh topic and checkpoint, so it is a new experiment, not a second restart. The checkpoint is part of the handoff archive; the broker's data volume is not. _Pending: anything I observe on rerun._

## Decision and next step

Keep every delivery in the raw event table and treat `event_id` as the business identity downstream. Next: Lab 06 quality gate.
