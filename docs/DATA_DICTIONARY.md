# Synthetic Data Dictionary

| Field | Type | Meaning | Validation |
|---|---|---|---|
| loan_id | string | Synthetic facility identifier | Non-empty |
| borrower | string | Fictional borrower name | Non-empty |
| facility_type | string | Facility category | Non-empty |
| commitment_usd | number | Total facility commitment | Greater than zero |
| drawn_usd | number | Current drawn amount | 0 to commitment |
| interest_rate_pct | number | Demonstration interest rate | 0 to 100 |
| maturity_date | ISO date | Contractual maturity date | YYYY-MM-DD |
| annual_revenue_usd | number | Synthetic annual revenue | Greater than zero |
| ebitda_usd | number | Synthetic EBITDA | Non-negative and no greater than revenue |
| total_debt_usd | number | Synthetic total debt | Non-negative |
| cash_usd | number | Synthetic cash balance | Non-negative |
| documents_received | list[string] | Checklist of synthetic document labels | Strings only |

All sample entities and values are fictional. Thresholds are pedagogical examples and must not be interpreted as underwriting criteria.
