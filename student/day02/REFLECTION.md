# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No. Silver should stay at 75 trips, not 78. The pipeline merges late data into Silver using trip_id as the business key: a receipt whose trip_id already exists in Silver updates or matches that row instead of inserting a new one. Replaying the same late file therefore brings three trip_ids that Silver already holds, so no new trips are added and the total stays at SAR 1,875.60 (SAR 1,794.60 base plus SAR 81.00 of late fares). Bronze still records the duplicate arrival as three extra receipts (150 receipts in total), which keeps the audit trail of what was delivered and when. Bronze keeps every arrival; Silver keeps one current row per trip.

## Evidence from my run

Lab 03b, Silver check cell: My PySpark result printed trips = 75 and total_fare = 1875.60, with bronze_trip_receipts = 150 after the late_replay_004 delivery. The dbt phase counts were 72, 72, 75, 75 (base, rerun, late, late_replay). Matches expected/day02.json (total_fare_sar 1875.60).

## What I corrected after discussion

No correction needed: the values from my run matched my first answer.
