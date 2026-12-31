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

## Suggested next steps

1. Build a refund-only prototype of the gateway pipeline against a provider simulator.
2. Write provider simulators and the fault-injection conformance suite described in section 15.
3. Measure real token sizes, cache hit rates and the share of requests each routing path handles.
4. Resolve the "verify" items listed at the end of section 15 against each provider's own documentation.

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

Copyright 2026 Ashwin H
