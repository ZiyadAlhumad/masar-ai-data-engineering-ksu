# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

The 82-row candidate is rejected as a whole, and nothing from it is approved by that failed run. First, the seven bad rows are written to quarantine with their root reasons (missing trip_id, negative fare, unknown driver, unparseable timestamp, end before start, zero distance and unsupported city), and the failed candidate and its validation result are kept for diagnosis. Then the 75 remaining rows have to become a new, separate candidate and be validated again from the start with the same rules: 75 rows, unique and present trip keys, known drivers, supported cities, valid timestamps and positive duration, distance and fare. Only if that recheck passes is a new approved snapshot written for downstream use. The trusted Silver table itself is never overwritten, and the quarantined rows are not silently fixed or dropped.

## Evidence from my run

Lab 06 quality cell, reports/day04_quality_latest.json: the trusted candidate (75 rows) passed, the mixed candidate (82 rows) failed with 7 rows quarantined, and the separate rechecked candidate (75 rows) passed before approval. Silver stayed at 75 trips and SAR 1,880.60.

## What I corrected after discussion

No correction needed: the values from my run matched my first answer.
