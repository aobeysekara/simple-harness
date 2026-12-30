# Transformation interface

Implement `transform(rows, contract)` in `model.py`. Return a list sorted by `category`. Each dictionary must contain exactly `project`, `workflow`, `category` and integer `points`.

Use the contract supplied to each call. Support both `include` and `exclude` for cancelled entries. Use the supplied context to determine the policy and record identity for your assigned extract.

## Check the contract and rows

Check the required contract fields in order. They are `project`, `workflow`, `record_identity` and `cancelled_issues`. For a missing field, raise `ValueError("Missing contract field: FIELD")`.

The record identity is an ordered list of field names. If a row lacks an identity field, raise `ValueError("Missing row field: FIELD")`.

Every row must match the contract’s project and workflow. For a mismatch, raise `ValueError("Row outside contract scope: PROJECT/WORKFLOW")` using the values from the row.

Count identical copies of an entry once. If copies conflict, raise `ValueError("Conflicting record identity: IDENTITY")`. Join the identity values with `/` in the declared order.

The evaluator checks the assigned extract and other contracts. It also checks missing and contradictory inputs.
