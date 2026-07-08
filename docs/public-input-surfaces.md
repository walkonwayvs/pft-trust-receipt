# Public input surfaces

The signals a trust receipt composes come from public/operator-visible surfaces only. This document lists them so a reader knows exactly what data a receipt is built from.

| Surface | Provides | Feeds dimension |
|---|---|---|
| Task forensic events (public lifecycle timeline) | ordered state transitions, displayed status | `lifecycle_integrity` |
| Evidence CID + public IPFS gateways | evidence retrievability, envelope shape | `evidence_availability` |
| Reward transaction memo (on-chain) | anchored evidence hash | `anchor_match` |
| Reward transaction (on-chain) | amount, tx hash, recipient | `reward_linkage` |

Everything above is fetchable and re-verifiable by any reviewer. No surface in this list requires privileged access, a logged-in session, or private keys. If a task does not expose one of these surfaces (e.g. no CID), the corresponding dimension is `UNVERIFIABLE` and the receipt's top-level verdict becomes `INSUFFICIENT_PUBLIC_EVIDENCE` rather than guessing.
