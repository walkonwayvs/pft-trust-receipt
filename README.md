# Post Fiat Task Node — Integrity Trust Receipt Schema v0.1

**A public schema for expressing the integrity of a single Post Fiat Task Node task as one reviewer-legible receipt, with an explicit boundary on what can and cannot be verified from public data.**

Author: walkonwayvs (operator of pft.bigwoodnode.com)

---

## What this is

A Task Node task leaves a trail of public, operator-visible signals: forensic lifecycle events, an evidence CID, an on-chain reward transaction. Today those signals are checked by separate tools that emit separate receipts in separate vocabularies. A reviewer has to run each and merge the results in their head.

This repository defines **one receipt format** that composes those signals — lifecycle integrity, evidence availability, on-chain anchor match, and reward linkage — into a single integrity statement with **one top-level verdict** and an explicit **limitation model** stating what the receipt does *not* prove.

It is a **specification**, not a tool. The artifact is the schema, the example receipts, and the conformance fixtures. Tools produce receipts; this defines the shape they conform to.

## Where this sits (upstream / downstream)

This is the **downstream** half of a pair. The upstream half — the [Task Node Evidence Quality Standard](https://articles.bigwoodnode.com/evidence-quality.html) — defines how a contributor should *prepare* evidence so it is reviewable. This receipt defines how a reviewer should *summarize* a task's integrity once that evidence, lifecycle, and reward data already exist.

## The top-level verdict model

Every receipt carries exactly one overall verdict:

- **CONSISTENT** — all checked dimensions pass; no warnings.
- **CONSISTENT_WITH_WARNINGS** — checked dimensions pass, but with non-fatal caveats.
- **INCONSISTENT** — at least one dimension actively fails (e.g. a phantom status, an unretrievable CID, a reward-linkage mismatch).
- **INSUFFICIENT_PUBLIC_EVIDENCE** — the public data needed to reach a verdict on one or more dimensions is not available. This is a first-class outcome, not a failure: it states honestly that the receipt could not check something, rather than guessing.

Underneath the verdict sit the per-dimension findings:

1. **lifecycle integrity** — do the forensic events form a valid ordered chain, and is the displayed status backed by a real terminal event?
2. **evidence availability** — is the evidence CID actually retrievable, and is its envelope well-formed?
3. **on-chain anchor match** — is the evidence anchored in the reward transaction memo, and does the retrieved content match?
4. **reward linkage** — does the reward outcome reconcile with the supplied payment evidence (amount, transaction, recipient)?
5. **public-data limitations** — what could not be checked, and why.

## The limitation model (read this first)

This receipt describes **bounded consistency from public/operator-visible data only**. It explicitly does **NOT** verify:

- private reviewer judgment or scoring rationale,
- the decrypted truth of evidence contents,
- Sybil eligibility or identity uniqueness,
- hidden task-routing or eligibility logic,
- internal reward policy or discretionary decisions.

A `CONSISTENT` receipt means the public signals line up. It does not mean the task was "good," "honest," or "correctly rewarded" in any sense requiring private information. That boundary is what makes the receipt credible; see [`docs/claim-boundaries.md`](docs/claim-boundaries.md).

## Reference implementations

Two existing tools already emit the per-dimension signals this schema composes. They are the reference producers:

- [**pft-task-audit**](https://github.com/walkonwayvs/pft-task-audit) — produces the *lifecycle integrity* and *reward linkage* signals from public forensic events.
- [**pft-evidence-anchor**](https://github.com/walkonwayvs/pft-evidence-anchor) — produces the *evidence availability* and *on-chain anchor match* signals from a task's evidence CID.

This schema defines the unified receipt their outputs map into. It does not replace them, and it is not a new tool.

## Contents

- [`schema/tasknode-trust-receipt.schema.json`](schema/tasknode-trust-receipt.schema.json) — the JSON Schema (draft 2020-12).
- [`trust-receipt-schema-v0.1.md`](trust-receipt-schema-v0.1.md) — the human-readable specification: every field, the verdict model, and conformance rules.
- [`examples/`](examples/) — one example receipt per verdict state, including an `INSUFFICIENT_PUBLIC_EVIDENCE` case.
- [`fixtures/valid/`](fixtures/valid/) and [`fixtures/broken/`](fixtures/broken/) — conformance fixtures: receipts that must pass schema validation, and malformed receipts that must fail, each with the reason it fails.
- [`docs/claim-boundaries.md`](docs/claim-boundaries.md) — the full can-verify / cannot-verify boundary.
- [`docs/public-input-surfaces.md`](docs/public-input-surfaces.md) — the public data sources a receipt is built from.

## License

MIT — see [LICENSE](LICENSE).
