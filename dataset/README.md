# Dataset

This folder contains the fictional fintech transaction data used in the Nigerian Fintech Transaction Analysis project.

## Files
| File | Description |
|---|---|
| `fintech_transactions_raw.csv` | Raw transaction data, exactly as generated, before any cleaning |
| `fintech_transactions_clean.csv` | Cleaned dataset (to be added after the Excel cleaning stage) |

## Dataset Summary
- **Records:** 5,025 rows (one transaction per row)
- **Period covered:** 1 January 2025 to 31 December 2025
- **Customers:** 600 fictional customers
- **Currency:** Nigerian naira (₦)
- **Source:** Fictional data created for educational and portfolio purposes only

## Data Dictionary
| Column | Description |
|---|---|
| transaction_id | Unique code for each transaction |
| customer_id | Unique code for each customer |
| transaction_date | Date and time of the transaction |
| transaction_type | Transfer, Airtime, Bill Payment, POS or Withdrawal |
| channel | Mobile App, USSD, Web or POS Terminal |
| amount | Transaction value in naira |
| fee | Fee earned by the company in naira (this is the revenue); 0 for failed transactions |
| status | Successful or Failed |
| failure_reason | Reason a transaction failed (blank if successful) |
| region | Nigerian city where the customer is based |
| customer_age_group | 18-25, 26-35, 36-45 or 46+ |
| device_type | Android, iOS, Feature Phone or POS Machine |

## Data Quality Note
The raw file intentionally contains typical data quality issues (such as duplicates, inconsistent spellings and missing values). These are identified and fixed during the cleaning stage, and every fix will be recorded in the `documentation/` folder.
