# Excel Analysis

This folder contains the Microsoft Excel work for the Nigerian Fintech Transaction Analysis project.

## Workbook
**File:** `fintech_excel_analysis.xlsx`

| Sheet | Purpose |
|---|---|
| `raw_backup` | Untouched copy of the raw data (5,025 rows) |
| `clean_data` | Cleaned data (5,000 rows). See `documentation/cleaning-log.md` |
| `pivot_revenue_region` | Fee revenue by region |
| `pivot_monthly_trend` | Transactions and revenue by month |
| `pivot_failure_channel` | Failure rate by channel |
| `pivot_failure_reason` | Failure reasons by channel |
| `pivot_revenue_type` | Transactions and revenue by transaction type |
| `pivot_age_group` | Transactions, average fee and average amount by age group |
| `pivot_top_customers` | Customers ranked by revenue |

## Key Findings
- **Revenue:** The company earned ₦238,971 in fees from 5,000 transactions worth ₦81.7 million in 2025.
- **Regions:** Lagos earned the most (₦70,467, about 29% of revenue) and Warri the least (₦9,126).
- **Trends:** December had the highest revenue and transaction volume, and February the lowest. Revenue per transaction stayed close to ₦50 in both months, so the difference comes from volume.
- **Failures:** 10% of all transactions failed. USSD fails most often (15.8%), followed by POS Terminal (10.3%), Web (5.4%) and Mobile App (5.2%).
- **Failure reasons:** Network Timeout is the biggest cause (173 of 500 failures), and USSD accounts for about two-thirds of those timeouts.
- **Transaction types:** Transfers are the most frequent (1,922) but earn only about ₦23 per transaction. Bill payments earn the most revenue (₦83,534) at about ₦114 per transaction.
- **Customers by age:** Customers aged 26-35 generate the most revenue because they transact most often. Average transaction value is similar across all age groups (about ₦15,700 to ₦16,500).
- **Top customers:** The top 10 customers (1.7% of customers) bring in about 18% of revenue.

## Tools Used
- Microsoft Excel (formulas, filters, Remove Duplicates, pivot tables)
