# Data Cleaning Log

This log records every data quality check performed on the raw dataset, what was found, and what was done about it.

## Overview
- **Raw file:** `fintech_transactions_raw.csv` (5,025 rows)
- **Cleaned file:** `fintech_transactions_clean.csv` (5,000 rows)
- **Tool used:** Microsoft Excel
- **Method:** The raw data was copied to a separate sheet (`raw_backup`) that was never edited. All cleaning was done on a working copy.

## Problems Found and Fixed

| # | Problem | Rows affected | Method | Result |
|---|---|---|---|---|
| 1 | Duplicate rows (same record entered twice) | 25 | Data > Remove Duplicates, all 12 columns selected | 25 rows removed, 5,000 unique transactions remain |
| 2 | Inconsistent region spelling (wrong capital letters or extra spaces) | 40 | Flagged with `=IF(EXACT(J2,PROPER(TRIM(J2))),"OK","CHECK")`, fixed with `=PROPER(TRIM(J2))`, pasted back as values | All regions consistently spelled |
| 3 | Missing `customer_age_group` | 55 | Recovered from the same customer's other transactions using a LOOKUP formula, pasted back as values | No blanks remain; no rows deleted |

## Checks That Found No Problems

| Check | Method | Result |
|---|---|---|
| `transaction_type`, `channel`, `status`, `device_type` | Reviewed unique values in the filter list | Only expected categories present |
| `failure_reason` | Reviewed unique values in the filter list | Five expected reasons; blanks only for successful transactions |
| `amount` | `MIN` and `MAX` | Range from ₦100 to ₦677,000; no zero or negative values. The largest value is a legitimate large transfer and was kept |
| `fee` | `MIN` and `MAX` | Range from ₦0 to ₦500; no negative values |
| `transaction_date` | Filter date grouping | All values are valid dates within 2025 |
| Failed transactions that earned a fee | `COUNTIFS` | 0 found |
| Failed transactions with no failure reason | `COUNTIFS` | 0 found |
| Successful transactions with a failure reason | `COUNTIFS` | 0 found |

## Decisions
- Duplicates were removed because counting the same transaction twice would inflate transaction counts and revenue.
- Missing age groups were recovered, not deleted, so that the 55 transactions still count towards revenue and volume totals.
- Blank `failure_reason` values were left as they are, because a successful transaction has no failure reason.
