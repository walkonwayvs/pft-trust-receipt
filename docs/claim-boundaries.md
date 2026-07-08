# Claim boundaries

The trust receipt asserts **bounded consistency from public/operator-visible data**. This document states the full boundary. It is the most important part of the specification: a receipt that is read beyond this boundary is misread.

## What a receipt CAN assert

From public data, a receipt can state whether:

- a task's forensic events form a valid ordered chain;
- the displayed status is backed by a real terminal event (no phantom status);
- an evidence CID is present and retrievable;
- the retrieved evidence envelope is well-formed;
- the evidence is anchored in the reward transaction memo and the hash matches;
- the reward outcome reconciles with the on-chain transaction (amount, tx, recipient).

These are all checks over data anyone can fetch and re-verify.

## What a receipt CANNOT assert

A receipt does not — and by design cannot — state:

- **reviewer judgment** — the scoring rationale is private;
- **decrypted evidence truth** — whether the evidence content is factually correct or complete;
- **Sybil eligibility** — whether the recipient is a unique, eligible identity;
- **hidden routing / eligibility logic** — why a task was offered or routed;
- **internal reward policy** — discretionary listed-vs-over-reward decisions made off-chain.

## Why the boundary matters

A `CONSISTENT` verdict is a statement that the *public signals line up*. It is not a certificate that the task was good, honest, correctly reviewed, or correctly rewarded — those judgments require information the public does not have. Stating the boundary explicitly is what keeps the receipt from being over-read as a trust guarantee it cannot provide. The `INSUFFICIENT_PUBLIC_EVIDENCE` verdict exists for the same reason: when the public data runs out, the receipt says so rather than guessing.
