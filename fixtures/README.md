# Conformance fixtures

A document is a **conforming trust receipt** if and only if it (1) validates against
`schema/tasknode-trust-receipt.schema.json`, (2) has a top-level `verdict` matching the
derivation rule in the spec Section 2, and (3) has a non-empty `limitations` array.

## valid/
Receipts that MUST satisfy all three rules.
- `valid-consistent.json` — all dimensions PASS → CONSISTENT.
- `valid-insufficient.json` — an UNVERIFIABLE dimension, no FAIL → INSUFFICIENT_PUBLIC_EVIDENCE.

## broken/
Documents that MUST fail at least one rule. Each violates the rule named below.
- `broken-missing-limitations.json` — empty `limitations` → fails rule 3 (and schema minItems).
- `broken-verdict-mismatch.json` — a FAIL dimension but verdict claims CONSISTENT → fails rule 2 (derivation).
- `broken-schema-violations.json` — invalid `task_id` pattern, invalid `verdict` enum, and a missing required dimension → fails rule 1 (schema).
