# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No. The two tables have different grains, so their row counts are not supposed to match. In bi.fact_trips one row is one trip (key trip_id), so 75 rows means all 75 approved trips are there, and they still reconcile to SAR 1,880.60. In ai.zone_hourly_features one row is one zone at one prediction cutoff and horizon (zone_key + as_of_utc + prediction_hour_utc). With three zones (Riyadh, Jeddah, Dammam) and one fixed cutoff, that gives three rows; each row summarizes the trips of the previous 24 hours for that zone (for example completed_trips_24h), so the trips are aggregated into features, not dropped. The matching three label rows are UNOBSERVED with null targets, because the future hour has not been observed yet; they are not zero-trip examples.

## Evidence from my run

Lab 08 serving cell, reports/day05_serving_latest.json: bi.fact_trips has 75 rows reconciling to SAR 1,880.60 and 217 distinct GPS events, ai.zone_hourly_features has 3 rows (one per zone) and ai.zone_hourly_labels has 3 rows, all UNOBSERVED with null targets.

## What I corrected after discussion

No correction needed: the values from my run matched my first answer.
