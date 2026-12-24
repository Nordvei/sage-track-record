# SAGE Track Record

Public, timestamped calls on the direction of Norwegian electricity spot prices (NO1-NO5),
each graded against Nord Pool's day-ahead prices. No claim of predictive skill.

## Files
- `predictions.csv` — every call, with the time it was written (`created_at`) and its delivery hour (`target_time`)
- `accuracy_log.csv` — share of right calls by zone, week and month

The prices are Nord Pool's and are not passed on here (`actuals.csv` was removed in December 2026).

## How to verify
1. Compare `created_at` with the time at which Nord Pool published the price of the delivery hour. Many of these prices were already public when the call was written.
2. Look the prices up at [Nord Pool](https://data.nordpoolgroup.com) and see where the price of the delivery hour stands against the price known when the call was written. BULLISH says higher, BEARISH lower, NEUTRAL about the same.
3. The git history shows the changes made between the daily uploads.

## Current accuracy
Updated daily at 14:00 CET.

## Source
- Predictions: [SAGE](https://infinity-folder.no)
- Prices: [Nord Pool](https://data.nordpoolgroup.com)
