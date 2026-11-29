# Validation and Testing Guide

## Input validation
The notebook rejects:
- Missing required top-level or financial fields
- Empty identifiers and descriptions
- Non-numeric values and booleans supplied as numbers
- Negative financial amounts
- Zero or negative commitment
- Drawn balance greater than commitment
- Interest rate above 100%
- Invalid ISO maturity date
- EBITDA greater than revenue

## Report validation
The report validator checks:
- Required report keys
- Expected participating agents
- Finding count consistency
- Allowed severity values
- Required finding text fields
- Facility availability and utilization bounds
- Successful validation/execution flags

## Included test cases
1. Valid loan invokes all three agents.
2. Drawn amount above commitment is rejected.
3. Negative cash is rejected.
4. Missing EBITDA is rejected.
5. End-to-end report integrity is checked.

Run the notebook cells sequentially. Each test prints PASS or raises an AssertionError / LoanValidationError.

## Limitations
These are baseline tests, not a full quality assurance program. Add boundary tests, property-based tests, fuzzing, security testing, integration tests, and independent review before any production use.
