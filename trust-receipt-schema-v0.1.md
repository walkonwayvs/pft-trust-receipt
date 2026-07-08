# Task Node Integrity Trust Receipt Schema v0.1 — Specification

*A public standard for expressing the integrity of a single Post Fiat Task Node task as one reviewer-legible receipt.*

---

## 1. Purpose and scope

A Task Node task exposes public, operator-visible signals — forensic lifecycle events, an evidence CID, an on-chain reward transaction. This specification defines a single receipt format that composes those signals into one integrity statement a reviewer can read at a glance.

The receipt asserts **bounded consistency from public data**. It does not assert truth, honesty, or correctness in any sense that requires private information. Section 5 (the limitation model) is not an appendix — it is the part that makes the rest credible.

This is a specification. Conforming receipts may be produced by any tool; two reference producers are named in Section 6.

## 2. The verdict model

Every receipt carries exactly one top-level `verdict`:

| Verdict | Meaning |
|---|---|
| `CONSISTENT` | All checked dimensions pass, no warnings. |
| `CONSISTENT_WITH_WARNINGS` | Checked dimensions pass, with non-fatal caveats. |
| `INCONSISTENT` | At least one dimension actively fails. |
| `INSUFFICIENT_PUBLIC_EVIDENCE` | The public data needed to judge one or more dimensions is unavailable. A first-class outcome, not a failure. |

### Verdict derivation rule

The top-level verdict is derived from the four dimension statuses (`PASS` / `WARN` / `FAIL` / `UNVERIFIABLE`) as follows, in order:

1. If any dimension is `FAIL` → `INCONSISTENT`.
2. Else if any dimension is `UNVERIFIABLE` → `INSUFFICIENT_PUBLIC_EVIDENCE`.
3. Else if any dimension is `WARN` → `CONSISTENT_WITH_WARNINGS`.
4. Else (all `PASS`) → `CONSISTENT`.

`FAIL` outranks `UNVERIFIABLE`: an active contradiction in public data is a stronger signal than a gap in it. A receipt that both fails one dimension and cannot check another is `INCONSISTENT` — the failure is the headline.

## 3. Top-level fields

| Field | Required | Description |
|---|---|---|
| `schema_version` | yes | Must be `"0.1"`. |
| `receipt_id` | yes | Stable identifier for this receipt. |
| `task_id` | yes | The task described, matching `^task_[0-9a-f]{32}$`. |
| `generated_at` | yes | UTC ISO-8601 timestamp. |
| `verdict` | yes | One of the four values in Section 2. |
| `dimensions` | yes | The four per-dimension findings (Section 4). |
| `limitations` | yes | Non-empty list of what was not verified (Section 5). |
| `producers` | no | Tools/sources that produced each dimension's signal. |
| `input_fingerprint` | no | SHA-256 hex of the public inputs, for reproducibility. |

## 4. The four dimensions

Each dimension is an object with a `status` (`PASS` / `WARN` / `FAIL` / `UNVERIFIABLE`), an optional one-line `summary`, and a non-empty `checks` array.

### 4.1 `lifecycle_integrity`
Do the task's forensic events form a valid ordered chain, and is the displayed status backed by a real terminal event? This is where a "phantom" status (e.g. a task shown Refused with no refusal event) surfaces as a `FAIL`. Suggested check ids: `lifecycle.events_present`, `lifecycle.single_task`, `lifecycle.transition_chain`, `lifecycle.status_backed`.

### 4.2 `evidence_availability`
Is the task's evidence CID actually retrievable, and is its envelope well-formed? A CID that cannot be retrieved from any gateway is a `FAIL`; a CID that is absent from public data is `UNVERIFIABLE`. Suggested check ids: `evidence.cid_present`, `evidence.retrievable`, `evidence.envelope_wellformed`.

### 4.3 `anchor_match`
Is the evidence anchored in the reward transaction memo, and does the retrieved content match the anchor? A mismatch between the anchored hash and the retrieved bytes is a `FAIL`. Suggested check ids: `anchor.memo_present`, `anchor.hash_match`.

### 4.4 `reward_linkage`
Does the reward outcome reconcile with the supplied payment evidence — amount, transaction hash, recipient? A reward whose on-chain amount or recipient contradicts the task's stated outcome is a `FAIL`. Suggested check ids: `reward.tx_present`, `reward.amount_reconciles`, `reward.recipient_matches`.

## 5. The limitation model (central)

Every receipt MUST carry a non-empty `limitations` array. A receipt without stated limitations is non-conforming, because a receipt that does not state its boundary invites over-reading.

This receipt does **not** verify:

- **private reviewer judgment** — the reviewer's scoring rationale is not public.
- **decrypted evidence truth** — whether the evidence content is factually correct or complete.
- **Sybil eligibility** — whether the recipient is a unique, eligible identity.
- **hidden routing / eligibility logic** — why a task was routed or offered.
- **internal reward policy** — discretionary or listed-vs-over-reward decisions made off-chain.

A `CONSISTENT` verdict means the public signals line up. It is not a statement that the task was good, honest, or correctly rewarded in any sense requiring private data. See [`docs/claim-boundaries.md`](docs/claim-boundaries.md).

## 6. Reference producers

This schema defines the receipt; it does not produce it. Two existing tools emit the per-dimension signals it composes:

- [**pft-task-audit**](https://github.com/walkonwayvs/pft-task-audit) → `lifecycle_integrity`, `reward_linkage`.
- [**pft-evidence-anchor**](https://github.com/walkonwayvs/pft-evidence-anchor) → `evidence_availability`, `anchor_match`.

A producer maps its own output into the corresponding dimension. The schema is producer-agnostic; any conforming tool may emit a receipt.

## 7. Conformance

A document is a **conforming trust receipt** if and only if:

1. It validates against [`schema/tasknode-trust-receipt.schema.json`](schema/tasknode-trust-receipt.schema.json).
2. Its top-level `verdict` matches the derivation rule in Section 2 applied to its four dimension statuses.
3. Its `limitations` array is non-empty.

The [`fixtures/valid/`](fixtures/valid/) directory contains receipts that MUST satisfy all three. The [`fixtures/broken/`](fixtures/broken/) directory contains documents that MUST fail at least one, each annotated with the rule it violates. A conformance checker is any process that enforces these three rules; building one is out of scope for this specification.

## 8. Versioning

This is `v0.1`. Breaking changes to field names, the verdict enum, or the derivation rule increment the minor version until `v1.0`. The `schema_version` field in every receipt records the version it was written against.
