# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

No. It should stay at SAR 23.00. The correction is applied as a revision, not as a difference: Silver stores the approved fare for SYN_T0001 at source revision 2, and the merge only replaces a row when the incoming revision is newer than the one already stored. When the same revision 2 arrives again, it is not newer, so nothing changes. Adding SAR 5.00 each time would turn a repeated delivery into a fake price increase (18 -> 23 -> 28). An older revision (SAR 18.00, revision 1) is ignored for the same reason, and a conflicting value at the same revision (SAR 24.00) is rejected before the merge because the source cannot have two different fares for one revision. Delta itself does not know which business revision is authoritative; that rule lives in the merge condition on trip_id plus source_revision.

## Evidence from my run

Lab 04a, transactions cell: Corrected trip SYN_T0001 printed fare SAR 23.00, Silver has 75 trips and the total is SAR 1,880.60 (up from SAR 1,875.60). In reports/day03_transactions.json the business-content hashes of after_correction, after_replay and after_stale_replay are identical, and the versionAsOf read of the pre-correction version still shows SAR 18.00.

## What I corrected after discussion

No correction needed: the values from my run matched my first answer.
