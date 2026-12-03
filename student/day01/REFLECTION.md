# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

There are 72 business trips. Bronze holds 144 trip receipt rows because the same trips file was delivered twice: base_001 (72 rows) and replay_002 (72 rows). Each row is a receipt of an arrival, not a separate trip, so counting distinct trip_id values gives 72. Bronze should keep every receipt with its arrival metadata (_batch_id, _ingested_at, _source_sha256) instead of deduplicating early. That history shows which delivery each row came from, when it arrived and which exact file produced it, so a duplicate delivery can be detected, audited and replayed. If Bronze dropped duplicates on load, that evidence would be lost and a wrong dedup rule could not be fixed later. Deduplication by trip_id belongs in Silver, where the business rule is applied on top of the complete raw history.

## Evidence from my run

Lab 01 Bronze ingestion: the trips table shows 144 receipt rows, split by _batch_id as base_001 = 72 and replay_002 = 72. The business-key check in Cell 4 (business_key = trip_id) printed 72 distinct values. Matches expected/day01.json (bronze_trip_receipts 144, unique_trips 72).

## What I corrected after discussion

No correction needed: the values from my run matched my first answer.
