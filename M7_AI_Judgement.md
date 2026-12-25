# M7 – AI judgement and validation

## Where AI helped
- Drafted pandas workflows for parsing mixed timestamps, standardising city names, deduplicating mirrored order records, calculating unit economics, and summarising experiment metrics.
- Suggested a dashboard layout and a concise CFO decision narrative.

## How outputs were checked
- Reconciled raw row count (340,249) to duplicate removal (3,702), test-row exclusion (900) and the 16-week window (335,611 rows).
- Confirmed all repeated order IDs have identical core business fields after city and timestamp normalisation; the Z-suffixed legacy_pos record and naive app record represent the same instant.
- Confirmed all 9,969 refund rows in the 16-week window have negative GMV and a matching delivered base order via the -R suffix.
- Verified the city map collapses 13 raw spellings into four canonical cities.
- Checked experiment group sizes, city randomisation balance (chi-square p=0.492), denominators and confidence intervals.

## One place AI could be wrong
A naive approach might treat every repeated order_id as a duplicate without first checking whether a row is a separate refund, or parse every timestamp as UTC. That would corrupt the night/day classification. Here, refunds are preserved as separate -R rows and linked to their original delivered order; only mirrored business-order rows are deduplicated. Naive app timestamps are treated as IST and Z-suffixed legacy_pos timestamps are converted from UTC.

## Human judgement
The analysis does not recommend scaling merely because night orders rise. The free-delivery group has more night orders per assigned user (+14.85%) but lower contribution margin per assigned user (−₹14.16); the commercial decision should be margin-led.
