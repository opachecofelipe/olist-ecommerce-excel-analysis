# Cleaning log

## Steps and issues

| Step | Description | Challenge | Resolution |
|---|---|---|---|
| 1 | Imported CSV files and converted them to Excel tables | Compatibility limits of an older Excel version | Used legacy-compatible functions and manual formatting adjustments |
| 2 | Preserved leading zeros in ZIP code fields using text formatting | ZIP codes losing leading zeros | Imported as text |
| 3 | Resolved the date-time serial format issue | Dates displayed as serial numbers | Applied custom date-time formatting |
| 4 | Used `VLOOKUP` to integrate the fact and dimension tables | Missing dates converted to the year 1900 | Handled with a custom date format and blank-value conditions |
| 5 | Created calculated fields for analytics | | |
| 6 | Checked missing values | | |
| 7 | Checked data consistency | | |

## Missing values check

| Column | Missing values |
|---|---|
| product_category | 1,603 |
| purchase_timestamp | 0 |
| delivered_customer_date | 2,965 |
| estimated_delivery_date | 0 |
| delivery_delay_days | 2,965 |

## Data quality checks

| Check | Result |
|---|---|
| Negative prices | None found |
| Negative freight | None found |
| Invalid dates | None found |
| Duplicated order item records | None found |
