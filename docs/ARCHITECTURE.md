# Architecture

## Components
- **Input validator:** rejects malformed or inconsistent loan records before processing.
- **Loan Analysis Agent:** calculates utilization, availability, and maturity horizon.
- **Risk Assessment Agent:** computes simple debt/EBITDA and cash/revenue indicators using illustrative thresholds.
- **Loan Operations Agent:** compares recorded documents with a demonstration checklist.
- **Orchestrator:** invokes each agent, aggregates findings, sorts by severity, and emits a structured report.

## Execution flow
```text
Loan record -> Validator -> Orchestrator
                           |-> Loan Analysis Agent
                           |-> Risk Assessment Agent
                           |-> Loan Operations Agent
                           v
                    Consolidated report
                           v
                    Report validation
                           v
                       JSON export
```

## Design decisions
The first release uses deterministic Python rules instead of LLM calls. This makes the workflow reproducible, transparent, inexpensive to run, and straightforward to unit test. The agent boundaries allow future implementations to replace individual components while preserving the report contract.

## Trust boundaries
Input data is treated as untrusted. Validation occurs before agent execution. Future LLM-generated outputs must be treated as untrusted too and validated against strict schemas. Never let an LLM directly execute transactions, alter loan records, or make credit decisions.
