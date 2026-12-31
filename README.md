# Payment Action Gateway

A design for letting AI agents *propose* payment actions (status lookups, refunds and similar) while a deterministic gateway decides whether each one is authorized, valid, non-duplicate and approved before any money moves.

**Status:** design proposal. Nothing here is built or tested. Token figures are illustrative estimates. Provider behavior comes from public documentation and is marked "verify" where it could not be confirmed.

**Not affiliated with Adyen or Stripe.** Provider names are used only to describe their public APIs.

## The idea in short

- **The model proposes, the gateway decides.** The model emits one structured call. It has no credentials, no network access and no say in identity or limits.
- **A valid request is not the same as an authorized, non-duplicate, intended request.** The gateway checks all three separately.
- **Fixed gateway pipeline that fails closed:** authenticate, authorize every resource, validate shape, check payment state, check signed policy, verify approval, reserve the intent, fetch a scoped credential, execute, record evidence.
- **Gateway-owned idempotency** using an intent ID, persisted before sending and reconciled when a call times out.
- **Signed, hash-bound approvals** for high-risk actions, with a hash-chained audit trail anchored by signed checkpoints.
- **Provider-neutral core** with a connector boundary, a reconciliation ladder, webhook ingestion rules and a failure matrix.
- **Token budget:** task packs, a canonical result envelope and rules-first routing keep model calls few and small.

## Contents

| Path | What it is |
|---|---|
| [`docs/DESIGN.md`](docs/DESIGN.md) | Full design: architecture, 15 controls, token budget, threat model, residual risks |

## Open questions

Items I couldn't confirm against provider documentation are listed under "Open items to verify" at the end of section 15 of [`docs/DESIGN.md`](docs/DESIGN.md). Corrections and failure cases I've missed are welcome as issues.


## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

Copyright 2026 Ashwin H
