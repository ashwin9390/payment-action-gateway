# Safe AI-Assisted Payment Actions: A Gateway Design

**Status:** design proposal, not built or tested. Token figures are illustrative estimates and are marked as such.

## Problem

Integrating with a payments API means reading dense docs to get field names, types, currency handling (minor units) and credential wiring right. LLM-driven tooling can shorten that, and it can also let an agent or a support bot perform real actions (refunds, payment links, account changes) from natural language. Adyen already publishes an alpha MCP server that turns requests like "Refund order #12345" into Checkout and Management API calls through function calling; per its public docs, access is controlled through API credential roles.

Roles say *which kinds of call* a credential may make. They do not say whether *this particular call* is authorized, correctly valued, non-duplicate and actually intended. This design is a safety layer that sits between any LLM client or tool server and the live API. It is not a replacement for either.

The core is provider-neutral. Adyen is the first connector; each provider sits behind a connector that owns its API mapping, idempotency, webhook and reconciliation behavior (section 15).

The core rule: **a valid request is not the same as an authorized, non-duplicate, intended request.** The gateway checks all three separately.

---

## Design Principles

1. **Contract-first, not reflection-guessed.** Schema comes from a declared, versioned API contract (the published OpenAPI spec or typed SDK models), never inferred from arbitrary application code.
2. **Model Space vs. System Space.** The LLM only produces a structured tool call. It has no network access, no code execution and no credentials. Assume the model can be manipulated; every control that matters lives in the gateway.
3. **Authorization is separate from validation.** Identity and scope come from the authenticated session. The model never supplies who the caller is or which merchant they act for.
4. **The gateway owns idempotency.** The model never chooses or reuses keys.
5. **Policy is data, and signed data.** Currency rules and limits live in versioned, signed configuration with dual-control changes, not in generated code and not in an ordinary editable table.
6. **Untrusted text never decides.** Ticket text, order notes, customer names, webhook fields and retrieved documents are data. They cannot select tools, supply authorization claims, or raise limits.
7. **Credentials never touch code or the model**, and are scoped as narrowly as the platform allows.
8. **Nothing changes what is enforced without a reviewed diff.** Automation is right for enforcing rules, wrong for changing them.
9. **Fail closed.** If policy, identity, state or approval cannot be verified, the write is rejected.

---

## Architecture

```text
[ API Contract (versioned, source of truth) ]
                 │
                 ▼
   ┌─────────────────────────────┐
   │  Codegen (CI)               │  ──► 2 outputs; PR needs CODEOWNERS +
   └───────────────┬─────────────┘      independent security review
                    │
        ┌───────────┴────────────┐
        ▼                        ▼
┌────────────────────┐   ┌──────────────────────────┐
│  Model Space       │   │  System Space Validator  │
│  Tool Definition   │   │  (Pydantic/Zod)          │
│  (field names,     │   │  types and shapes only;  │
│  types, no real    │   │  values come from signed │
│  values, no creds) │   │  policy at runtime       │
└─────────┬──────────┘   └────────────┬─────────────┘
          │                           │
          ▼                           │
┌────────────────────┐                │
│  LLM / AI Agent    │                │
│  emits structured  │                │
│  tool call only    │                │
└─────────┬──────────┘                │
          │                           │
          ▼                           ▼
   ┌────────────────────────────────────────────────────┐
   │ System Space Gateway (fails closed)                │
   ├────────────────────────────────────────────────────┤
   │ 1. Authenticate caller, resolve merchant scope     │
   │ 2. Authorize action and every resource ID          │
   │ 3. Validate shape (generated validator)            │
   │ 4. Check payment state (lifecycle rules)           │
   │ 5. Check signed policy: currency, limits           │
   │ 6. Approval needed? Verify signed approval         │
   │ 7. Reserve idempotency key (before sending)        │
   │ 8. Fetch scoped credential from secrets mgr        │
   │ 9. Execute live call (same key upstream)           │
   │ 10. Record evidence, redact, return trimmed result │
   └────────────────────────────────────────────────────┘
```

### 1. Contract sync and codegen
A codegen step reads the declared API contract and produces:
- **Model Space Tool Definition:** field names, types and descriptions. No real values, no credentials, no production examples.
- **System Space Validator:** a Pydantic/Zod class enforcing types and shapes. Limits and currency rules are not baked in; they are read from signed policy at load time (section 8).

Both outputs are committed as a reviewable PR. Because a malicious change to a validator, tool description or policy would undermine every other control, these paths require CODEOWNERS review, independent security review for payment-policy changes, signed builds and provenance checks.

### 2. Runtime flow
1. A classifier selects a task pack for the request (see Token Budget). The pack is limited to the capabilities the session already holds (section 3). The agent then emits a structured tool call matching that pack's Model Space definition.
2. The gateway runs its fixed pipeline (diagram above). The order matters: authorization comes before validation, and the intent is reserved before anything is sent. The accepted request is canonicalized (section 14) before it is hashed, approved or reserved.
3. Any failure rejects the call with a short code. Nothing partial is executed.
4. The model receives a trimmed result, never the raw upstream response.

### 3. Authorization (before validation)
- **Caller identity comes from the authenticated session**, resolved by the gateway. The model's output is never trusted for merchant, customer or role claims.
- **The gateway injects `merchantAccount` itself** from the caller's scope. If the model supplies one, it is ignored or compared against the scope and rejected on mismatch.
- **Every referenced resource ID** (payment reference, order, refund target) is resolved server-side and checked to belong to the caller's authorized merchant before execution. This closes the confused-deputy case where a well-formed call targets another merchant's payment.
- **Capabilities are separate per action class:** read, refund, payment link, payout, account change, dispute. A session or tool bundle gets only what its task needs.
- **The agent runtime authenticates to the gateway with workload identity** (for example mTLS). This identifies the calling service, not the model's intent; the end user's session still supplies caller identity and scope.

### 4. Semantic and lifecycle validation
Shape validation is not enough. After authorization, the gateway reads the payment's current state from its own webhook-fed state ledger, confirmed by a provider lookup where the connector offers one (section 15). This is plain code with no model tokens. It checks:
- amount is positive and uses the payment's currency;
- a refund does not exceed captured minus already refunded;
- the operation is allowed for the payment's current lifecycle state (capture vs refund vs cancel);
- the referenced payment is not already in a conflicting pending modification.

### 5. Currency and amount handling
- A reference table maps each currency to its ISO 4217 minor-unit exponent (JPY 0, USD/EUR 2, KWD 3, and so on), so amounts are validated as integers in the correct minor unit.
- Per-merchant allowed currencies and amount ceilings come from signed policy (section 8), not generated code.

### 6. Idempotency (gateway-owned)
Goal: **effectively-once** execution. A duplicate intent never produces a second financial action. Exactly-once delivery across an external API is not achievable in general; this is achieved with idempotency plus reconciliation.

- **An intent ID, not a content hash.** When the gateway accepts a request into a workflow step (for example after the user confirms it), it mints a random intent ID and persists it. Retries of that step reuse the ID; a genuinely new request mints a new one. A key derived only from request content would wrongly merge two legitimate, identical partial refunds on the same payment.
- **Duplicate guard.** If a new intent has the same canonical content as another on the same payment within a configured window, it is neither silently merged nor silently executed. It needs explicit confirmation, and approval where policy requires it. This also catches a model that emits the same call twice.
- **The model never supplies, reuses or sees intent IDs or keys.**
- **Persist before sending.** Call state machine: `RESERVED` → `SENT` → `ACKED` (the provider acknowledged the call), with `UNKNOWN` for a timeout or ambiguous failure. This is the *call* state; the provider's *outcome* state is tracked separately (section 15).
- **Retries return the original result** for `ACKED` intents. For `UNKNOWN`, the gateway runs the connector's reconciliation ladder (section 15) before any resend, and never resends after the provider's idempotency-key lifetime without independent confirmation.
- **The intent ID is sent upstream** as the provider's idempotency key, so duplicates are also caught on the provider's side. It is also placed in the provider's reference or metadata field so webhooks can be correlated back to the intent. Each connector declares its key-length limit (Adyen: 64 characters) and key lifetime.
- Duplicate protection is mandatory for every money-moving operation.

### 7. Approval plane (high-risk actions)
Which actions need approval is configured in signed policy (for example refunds above a threshold, payouts, bank-account changes, dispute actions). The mechanism:
- **Separate authenticated channel.** The approver is a different identity from the requester and approves in a distinct workflow, not in the conversation.
- **Signed and hash-bound.** The approver signs, with a hardware-backed key (a passkey or an HSM-backed key registered to that person), a payload containing the canonical request hash, the intent ID, the policy version and an expiry. At execution the gateway verifies the signature against the approver's registered public key and recomputes the hash from the request it is about to send. Any difference, an expired approval or a changed policy version invalidates it.
- **Canonical rendering.** The approver sees the exact request, rendered by a trusted application from the same canonical data that is hashed, never a summary written by the model.
- **Single-use and short-lived.** One approval authorizes one request and expires quickly. No blanket approvals for batches or retries.
- **Stored server-side with its signature**, so it survives a model restart (section 12) and cannot be forged from conversation text.
- **Approver keys have custody rules:** registered per person, never shared, revoked on offboarding, and changes to the approver list are a dual-control policy change (section 8).

### 8. Policy integrity
- Policy (currencies, limits, approval thresholds, tool bundles) is **versioned and signed**. The gateway verifies the signature at load and on refresh.
- Changes need **dual approval** and go through change control; out-of-band edits raise an alert.
- If policy is missing, unsigned, expired or fails verification, **writes fail closed**.
- Every audit record includes the policy version it was checked against.

### 9. Credentials
- Separate **read-only** and **payment-execution** credentials; read-only paths never hold write-capable keys.
- Per-merchant and per-environment credentials, using the minimum API credential roles the action needs.
- Short-lived where the platform supports it, rotated on a schedule, and fetched from the secrets manager at call time.
- The gateway process can read only its own secrets, over private networking or mTLS.

### 10. Untrusted input and prompt injection
Prompt injection cannot be fully eliminated in the model, so the design does not depend on the model resisting it.
- External text (tickets, notes, names, webhook fields, retrieved docs) is passed as delimited data and is never used to choose tools, set limits or supply identity.
- The task pack for a request is chosen **in code**, never by the model from user text. A classifier may propose a pack, but the result is intersected with the capabilities the session already holds (section 3): the classifier can narrow the set, never widen it. Classifier output is treated as untrusted, like any model output.
- High-risk actions require approval (section 7) regardless of how the request arrived.
- A manipulated model can at worst emit a call that the gateway then authorizes, validates, limits and, where needed, sends for approval.

### 11. Validation-oracle resistance
- Rejections return a short code and the field name only (such as `AMOUNT_OUT_OF_RANGE` on `amount`). They never include the allowed range, the limit value or rule text.
- A request is allowed **two rejected attempts**. After that it goes to a human. It is not escalated to a larger model, because that would reward probing and add cost.
- Rejections are **rate-limited per caller**, and repeated rejections trigger an alert, because iterative probing can map limits, supported currencies and authorization boundaries even through short codes.

### 12. Resilience and recovery
- On model failure, a circuit breaker trips and a healthy instance resumes.
- **On restart, every intent still in `RESERVED`, `SENT` or `UNKNOWN` is resolved through the reconciliation ladder (section 15).** The gateway never assumes a call was not sent.
- **Recovery restores only server-verified state.** Pending actions that were not approved are invalidated; recorded approvals and idempotency state are preserved because they live server-side, not in the conversation.
- Anomaly signals feed the breaker alongside model errors: unusual refund frequency or amount distribution, new payees, off-hours activity, cross-merchant access attempts. A model that consistently produces plausible but unauthorized calls would not trip an error-rate breaker on its own.

### 13. Audit and logging
**Record, for every request:** caller identity, authorization decision, policy version, validator version, request hash, intent ID, approval record and signature (if any), upstream Adyen reference and result, timestamps, and the algorithm ID of every hash and signature.

**Do not log raw payloads.** Card data, personal data, credentials and tokens are redacted or tokenized before the write. Logs are encrypted, access-controlled and retention-limited.

**Tamper evidence.** Each record includes the previous record's hash, forming a hash chain. Whoever controls the gateway could rewrite a chain end to end, so the chain head is signed at regular intervals and the signed checkpoint is stored in a separate trust domain with its own access control (for example write-once storage in another account). A scheduled job verifies the chain against the checkpoints, and a mismatch raises an alert.

### 14. Cryptographic controls
- **Canonicalization.** Requests are serialized with the JSON Canonicalization Scheme (RFC 8785). Amounts are integers in minor units, currencies are uppercase ISO 4217 codes, and floats are never used. Serializers that disagree produce different hashes, which is the usual way this fails, so one library is used everywhere and tested against fixed vectors.
- **Hashing.** SHA-256 or SHA-3-256 over the canonical request. Every hash and signature record carries an **algorithm ID**.
- **Approver signatures** as in section 7, and **signed policy and codegen artifacts** as in sections 1 and 8, verified by the gateway at load.
- **Workload identity** (section 3) for service-to-service calls. It identifies the service only.
- **Audit anchoring** as in section 13.
- **Algorithm agility.** The allowed algorithms are listed in signed policy. Migrating them, including to post-quantum signatures for long-retention checkpoints and code signing, is a policy change and not a rewrite. Use only standardized, reviewed algorithms.

### 15. Connector boundary (provider-neutral core)
The gateway core (identity, authorization, policy, approval, intent IDs, evidence ledger, token strategy) never mentions a provider. Each provider sits behind a connector. Adyen is the first. A second provider, with Stripe as the proposed test case, proves the boundary only if it survives the failure cases below, not just the happy path.

**What a connector owns**
- Capability mapping (neutral action to provider call), contract schema and response normalizer.
- **Idempotency profile:** key-length limit, key lifetime, replay semantics, which errors are safe to retry.
- **Webhook adapter:** signature verification, acknowledgement format, event-to-state mapping, correlation to the intent ID.
- **Reconciliation methods** available for this provider, in order.
- **Capability flags:** partial refunds by payment method, whether outcomes are asynchronous, the rule for when an outcome is final.
- Error mapping into a neutral taxonomy: `EXCEEDS_REFUNDABLE`, `PARTIAL_NOT_SUPPORTED`, `ALREADY_REFUNDED`, `INSUFFICIENT_FUNDS`, `INVALID_STATE`, `PROVIDER_UNAVAILABLE` (transient), `AUTH_FAILED`, `UNKNOWN_PROVIDER_ERROR`.

**Two state layers**
- **Call state** (the gateway's view of the API call): `RESERVED` → `SENT` → `ACKED`, or `REJECTED`, or `UNKNOWN`.
- **Outcome state** (the provider's view of the money movement): `PENDING` → `SUCCEEDED` | `FAILED` | `CANCELED`. A `SUCCEEDED` refund may later move to `FAILED`, so the transition is allowed and every transition is recorded with its source and time.
- A refund is shown to the user as "completed" only when the connector's finality rule is met. Until then it is "submitted".

**Paper mapping: refund**

| Aspect | Adyen | Stripe |
|---|---|---|
| Create | `POST /payments/{paymentPspReference}/refunds` with `merchantAccount`, `amount`, `reference` | `POST /v1/refunds` with `payment_intent` or `charge`, optional `amount` |
| Immediate response | Request received; the outcome arrives later in a `REFUND` webhook | Refund object with a status: `pending`, `requires_action`, `succeeded`, `failed` or `canceled` |
| Lookup by reference | Not found in the docs I searched (verify) | Retrieve and list refunds endpoints exist |
| Partial refunds | Several allowed if the sum stays within the captured amount; some payment methods don't support them; line items required for some buy-now-pay-later methods | Supported through `amount`; an error is thrown if already refunded |
| Uncaptured payment | Use the reversals endpoint instead | Cancel the PaymentIntent; the charge can't be refunded directly |
| Idempotency key | `Idempotency-Key` header, max 64 characters, unique per company account, valid at least 7 days, first response replayed; a `transient-error` header marks a safe retry | `Idempotency-Key` header up to 255 characters; keys may be pruned after 24 hours; the saved result is replayed, including 500 errors; validation failures and concurrent conflicts are not saved |
| Late failure | `REFUND_FAILED` event when the card scheme rejects a refund | A refund can move to `failed` later, for example a closed account, or insufficient balance after 45 days |
| Webhook authentication | HMAC-SHA256 in `additionalData.hmacSignature`; not every delivery is signed | `Stripe-Signature` header with a timestamp; 5-minute default tolerance in the official helper |
| Webhook acknowledgement | HTTP 200 with the literal body `[accepted]` within 10 seconds | 2xx response |
| Webhook delivery | At-least-once; failed deliveries wait in a retry queue that can run for days | Live mode retries for up to 3 days, then the endpoint is disabled and missed events are not redelivered |
| Ordering | Treat as unordered (verify) | Not guaranteed |

**Reconciliation ladder** (the connector declares which rungs exist). Used for any call in `UNKNOWN` and for outcomes that stay `PENDING` too long:
1. **Replay with the same idempotency key**, only while the key is within its declared lifetime. The provider returns the original result and creates nothing new.
2. **Provider lookup**, where the provider has one.
3. **The webhook-fed state ledger.**
4. **Periodic reconciliation** against provider reports or an events API.
5. **Human review.**

**Key-lifetime rule.** After the provider's idempotency key could have expired (use the documented minimum: Adyen at least 7 days, Stripe 24 hours), the same request would be treated as new. The gateway therefore never resends an `UNKNOWN` request past that point without independent confirmation from rungs 2 to 4. Unresolved intents are escalated well before the key expires.

**Webhook ingestion rules**
1. Verify the signature before parsing, and check the timestamp tolerance where the provider supplies one. Reject on failure.
2. Acknowledge in the provider's required format immediately, then process asynchronously. A slow handler can push the provider into a retry queue or mark the endpoint as failing.
3. Deduplicate using the identity the connector defines for that provider's events.
4. Store the redacted event (section 13), map it to a normalized event, and correlate it to the intent through the reference or metadata field.
5. Apply the event through the outcome state machine. Never order by timestamp alone. Where a lookup exists, re-fetch the object's current state instead of trusting the event body. Where it doesn't, keep the event history and flag conflicting sequences for review instead of overwriting.
6. **Webhooks update state only.** They never trigger a payment or an approval, and only reduced fields reach the model (Token Budget).
7. Monitor endpoint health (failing or disabled) and run periodic reconciliation, because missed events are not always redelivered.

**Partial-failure matrix**

| Scenario | What the provider does | Gateway action |
|---|---|---|
| Timeout after send; unclear whether it arrived | Adyen and Stripe both replay the first result for a repeated key within its lifetime | Call state `UNKNOWN`; replay with the same key; if the key may have expired, use lookup, ledger or reports |
| Acknowledged, but the webhook never arrives | Adyen acknowledges receipt, not completion | Stay `PENDING`; reconcile after a deadline; tell the user "submitted", never "refunded" |
| Webhook arrives before the API response is stored | Delivery is asynchronous | Correlate by intent ID in the reference or metadata field; the state machine accepts events for `SENT` intents |
| Duplicate webhook | At-least-once delivery | Deduplicate; transitions are idempotent |
| Out-of-order webhooks | No ordering guarantee | Re-fetch where possible; otherwise keep history and flag the conflict |
| Late failure after success | Adyen `REFUND_FAILED`; Stripe `failed` | Allow `SUCCEEDED` → `FAILED`; alert; evidence record; human follow-up for money owed |
| Partial refund on a method that doesn't support it | Adyen rejects for some methods | Capability flag checked first; otherwise map to `PARTIAL_NOT_SUPPORTED` |
| Refund exceeds refundable amount, or already refunded | Adyen limits the sum to captured; Stripe errors if already refunded | Section 4 check; on a race, map to `EXCEEDS_REFUNDABLE` or `ALREADY_REFUNDED` and reconcile |
| Insufficient balance | Stripe holds card refunds as pending for up to 45 days; other methods fail | `PENDING` with a reason and a deadline; do not retry |
| Provider returns 500 | Stripe replays a saved 500 for the same key once execution began; Adyen marks transient errors with a header | Never switch to a new key blindly. Confirm through lookup or ledger first (Stripe: list refunds on the payment), then decide |
| Webhook endpoint down | Adyen queues and marks it failing; Stripe retries 3 days, then disables | Alert on endpoint health; periodic reconciliation fills gaps |
| Gateway crash between `RESERVED` and `SENT`, or after `SENT` before the response is stored | Not applicable | Restart scan resolves every open intent through the ladder; never assume not sent |

**Conformance suite.** A connector is not done until it passes a fault-injection suite run against a provider simulator, covering at least: timeout after send, duplicate webhook, out-of-order events, late failure, missing webhook, replay after key expiry, unsupported partial refund, and the 500-replay case. Simulators encode the documented behavior so the suite runs without touching real money; sandbox accounts give the final check.

**Sources and verification status.** Adyen rows come from Adyen's refund API reference and API idempotency page. Stripe rows come from Stripe's refunds guide, Refunds API reference and idempotent requests page. Webhook delivery, retry and ordering behavior also draws on third-party guides (Hookdeck's Adyen and Stripe webhook guides) and should be checked against each provider's own documentation. Items marked "verify" are not confirmed.

**Open items to verify before relying on this**
- Whether Adyen offers an endpoint that returns a payment's or refund's current state by reference. I did not find one.
- Adyen webhook ordering, and the right deduplication key for Adyen events.
- Stripe's official guidance on retrying after a saved 500 (its "when you can retry" page).
- The finality rule per payment method for each provider.
- What Adyen does when the same idempotency key is reused with a different request body.
- Per-method partial refund support on each provider.

### Considered and deferred
- **Agent-signed intents.** The model holds no keys, and a prompt-injected agent controls the same service that holds them. A signature would show which workload sent the call, which workload identity already shows.
- **Confidential computing (enclaves).** Heavy for a first version. Attestation proves which code is running, not that the code is safe.
- **Zero-knowledge proofs.** Substantial complexity for a narrow benefit. Signed policy decisions plus the evidence ledger deliver most of the value.
- **Quantum computing.** No role at runtime. It matters only as a future post-quantum migration of keys and long-lived signatures, handled through algorithm agility.

---

## Token Budget

**Status: illustrative estimate, not a measurement.** The sizes below are assumptions (about 240 tokens per tool schema, about 50 payment tools in the naive case, a roughly 3,000-token raw API response). Real numbers depend on Adyen's schemas and the model's tokenizer and must be measured on a prototype before being quoted.

### Principle
The model does one narrow job: turn language into one structured call, then read a trimmed result. Authorization, validation, state checks, credential fetch, idempotency, the live call and the audit log are plain code and cost zero tokens. The largest savings come from avoiding model calls where the intent is already known.

### Request flow

```text
Request
  │
  ▼
Intent and risk classifier (rules first, small model if needed)
  │
  ├─ deterministic workflow? ─► gateway runs a preapproved template
  │                             (0 model tokens; all gateway checks still apply)
  ▼
Task pack = classifier choice ∩ session capabilities
  │
  ▼
Small model: extract entities, emit one structured call
  │
  ├─ ambiguous or multi-step? ─► larger model (same pack, same gateway)
  ▼
Gateway: authorize, validate, policy, approval, idempotency
  │
  ├─ rejected ─► code + field only; max 2 attempts, then human
  ▼
Canonical result envelope ─► user or model
```

### Rules for this routing
- **The deterministic path still runs the full gateway pipeline** (authorization, state check, policy, idempotency, approval where configured). "No model tokens" never means "no checks".
- **"0 tokens" applies only to structured input** (a button, a form, an API call). Free text needs a classifier: simple rules can route some of it, the rest needs a small-model step.
- **The classifier can narrow, never widen.** Pack = its choice intersected with session capabilities (section 3). High-risk intents go to approval regardless of path.

### Task packs
- **Split by capability:** read, refund, payment link, payout, account change, dispute, management. A refund session never loads terminal or webhook-management tools.
- **3 to 8 tools per pack**, with terse schemas: name, type, constraints, required or optional, one short description. No marketing prose or long examples.
- **Versioned** (for example `refund_v3`), so an unrelated API change does not rebuild the prompt.
- **Target roughly 1,000 to 1,500 tokens per pack**, including system policy. Uncommon operations use a small discovery tool that returns candidate tool IDs; only the selected schema is then loaded.

### State: a versioned, server-built schema
The gateway builds the state from verified data. It is not written by the model and is not chat history. Merchant and payment identifiers are opaque handles that only the gateway resolves, consistent with section 3.

```json
{
  "schema": "state_v1",
  "intent": "refund",
  "merchant_ref": "mr_8f2a",
  "payment_ref": "pr_41c9",
  "currency": "EUR",
  "amount_minor": 2500,
  "status": "awaiting_approval",
  "last_error": null,
  "attempts": 1
}
```

- Conversation summaries are stored outside the model context; the gateway injects only decision-relevant fields.
- Webhook payloads are reduced to event type, object reference, status and a few safe fields before they reach the model.

### Canonical result envelope
The gateway maps every upstream response to a fixed shape: `status`, `psp_reference`, `amount_minor`, `currency`, `error_code`, `next_action`. Raw payloads go only to the redacted audit store (section 13).

### Structured retries
- A rejection returns `{code, field}` only (section 11).
- A retry sends a compact correction for the affected field, not a replay of the dialogue or the full tool schema.
- Two rejected attempts end in a human handoff, not a larger model.

### Caching
- **Cache only the immutable prefix:** system policy, task-pack definition, envelope schema and safety instructions.
- **Put volatile fields after the cached prefix:** merchant ref, amount, currency, references.
- **Cache key:** pack version, model version, policy version and region.
- **Never cache** user data, merchant-specific limits, conversation history or untrusted external content, which could persist poisoned instructions or leak context across requests.
- **Track hit rate per intent.** A low rate means packs are being assembled inconsistently.

### Per-request estimate (one payment action, two model calls)

| Component | Naive design | Optimized | With task packs + envelope |
|---|---|---|---|
| System prompt + tool definitions (both calls) | 24,000 (12,000 × 2) | 3,600 (1,800 × 2, cached) | 2,400 (1,200 × 2, cached) |
| Context | 6,000 (full history × 2) | 600 (state × 2) | 500 (`state_v1` ~250 × 2) |
| User request | 200 | 200 | 200 |
| Tool call echoed into call 2 | 150 | 150 | 150 |
| API response fed back | 3,000 (raw JSON) | 120 | 100 (envelope) |
| Model output | 300 | 250 | 250 |
| **Total** | **~33,650** | **~4,920** | **~3,600** |

**Honest read:** task packs shrink the *cached* prefix, which is billed at a fraction of normal input price. Uncached tokens per request barely move (about 1,320 before, about 1,200 after). Prefix size matters more for latency and context room than for cost. The larger saving comes from routing.

### Expected cost across paths (illustrative mix)

| Path | Assumed share | Tokens per request |
|---|---|---|
| Deterministic (structured input, or rules match) | 40% | 0 |
| Standard (small model, task pack, ~400-token classify step) | 45% | ~4,000 |
| Complex or ambiguous (adds a larger-model call of ~4,000) | 15% | ~8,000 |

Expected average: 0.40 × 0 + 0.45 × 4,000 + 0.15 × 8,000 = **~3,000 tokens per request**. That is about 39% below the single-path 4,920 and about 91% below the naive 33,650.

The mix is an assumption. The takeaway is that the average depends on routing far more than on prefix size, and that a two-stage design adds a call for complex requests, so it only pays off if the cheap paths carry most of the traffic.

### Observability
- **Per request:** model, prompt, completion and cached tokens, billed cost; intent, pack, tool count, path (deterministic, small, large), retry count; rejection code, outcome, whether approval was required.
- **Derived:** tokens and cost per successful action, per refund and per ticket; cache hit rate per intent.
- **Alerts:** token growth after an Adyen contract update or a pack change.
- Telemetry follows section 13: no raw payloads or personal data.

### What not to optimize
Authorization, validation, idempotency, credential handling, approval and audit logging run in code and add no tokens, so cutting them saves nothing and removes protection.

### Open items to measure
- Token size of Adyen's Checkout, Management and Transfers tool schemas.
- Prompt-cache hit rate and cached-token price on the chosen model.
- **Share of traffic per path.** This is a launch requirement, not a later nice-to-have.
- Classifier accuracy and misroute rate, including attempts to steer requests toward privileged packs.
- Retry rate after rejections, and added latency from the state lookup in section 4.

---

## Threat Model Summary

| Risk | Control | Section |
|---|---|---|
| Confused deputy: valid call against another merchant's resource | Session-derived identity, gateway-injected merchant, server-side resource ownership check | 3 |
| Valid-looking but unsafe operation for the payment's state | Lifecycle and amount-against-state checks | 4 |
| Replay or duplicate execution after timeout or retry | Gateway-minted intent ID, persist-before-send, reconcile on `UNKNOWN`, same ID upstream | 6 |
| Legitimate repeats merged, or accidental repeats executed | Intent IDs instead of content hashes; duplicate guard needs confirmation | 6 |
| Approval bypass, fatigue, or a misleading summary | Separate channel, signed over request hash and intent ID, canonical rendering, single-use, expiry | 7 |
| Approval swapped or reused for a different request | Signature covers hash, intent ID, policy version and expiry; verified at execution | 7, 14 |
| Tampering with limits or currencies | Signed, versioned policy; dual-control change; fail closed | 8 |
| Over-broad credentials | Read vs execute split, per-merchant/environment, minimal roles | 9 |
| Prompt injection via untrusted text | Text is data only; tool bundle chosen in code; control sits in the gateway | 10 |
| Probing limits through rejection responses | Code and field only (no ranges), per-caller rate limit, two-attempt cap, alerting | 11 |
| Classifier steers a request to a more privileged tool pack | Pack = classifier choice ∩ session capabilities; classifier output untrusted | 10 |
| Repeated failures escalate to a larger model and reward probing | Two rejected attempts go to a human, not a larger model | 11 |
| Poisoned state after recovery | Restore only server-verified state; invalidate unapproved pending actions | 12 |
| Compromised model that stays plausible | Anomaly signals feeding the breaker | 12 |
| Malicious change to codegen, validator or policy | CODEOWNERS, independent review, signed builds, provenance | 1, 8 |
| Sensitive data in logs | Redact or tokenize before write, encrypt, restrict, retention limit | 13 |
| Forged or replayed provider webhook | Signature verified before use, timestamp check and dedupe; webhooks update state only and never trigger payments | 15 |
| Missed or reordered provider events leave state wrong | Dedupe, transition rules, re-fetch where possible, periodic reconciliation, endpoint-health alerts | 15 |
| Resend after the provider's idempotency key has expired | Connector-declared key lifetime; no resend without independent confirmation; escalate before expiry | 6, 15 |
| Provider-specific behavior hidden by the abstraction | Capability flags and failure matrix exposed to policy; conformance suite per connector | 15 |
| Weak non-repudiation | Evidence record, signed approvals, hash chain with signed external checkpoints | 7, 13 |
| Audit chain rewritten by whoever controls the gateway | Signed checkpoints in a separate trust domain, scheduled verification | 13 |
| A cryptographic algorithm is weakened or retired | Algorithm IDs on every record; allowed list in signed policy | 14 |

### Residual risks (not eliminated by this design)
- A **compromised gateway or secrets path** can still move money. Least privilege and the split credentials limit the damage; they do not remove it.
- **Approver fatigue and social engineering** remain human risks. Canonical rendering and single-use approvals reduce them.
- **Dependencies** (codegen pipeline, validator library, secrets SDK, model provider) sit inside the trust boundary. Standard practice applies (pinned, verified, patched); this design does not add to it.
- **Approver device compromise.** A signature shows that the approver's key signed a hash, not that the person understood what was rendered. The approval app and device are part of the trust boundary.
- **Signatures prove an approval happened, not that it was wise.** Policy and approver judgment still carry the real weight.
- **Provider behavior drifts or is misdocumented.** Connector facts come from public docs, some via secondary sources, and can change. The conformance suite, the "verify" list in section 15 and periodic reconciliation are the safety net.
- **Prompt injection** can still cause the model to *propose* a bad call. The design's claim is only that the gateway does not execute it unless it passes every check.

---

## Before / After

| Concern | Original draft | Current design |
|---|---|---|
| Schema source | Reflection-parses arbitrary application code at runtime | Declared, versioned API contract, human-reviewed |
| Credentials | Hardcoded as a class default in generated code | Scoped, per-merchant, fetched from secrets manager at call time |
| Currency handling | Regex allowlist of 3 currencies, one global cap | Signed policy, per-currency minor units, per-merchant limits |
| Schema changes | Auto-generated and auto-promoted | Generated, CODEOWNERS and security-reviewed, signed builds |
| Authorization | Not addressed | Session-derived identity and server-side resource ownership checks |
| Idempotency | Mentioned in passing | Gateway-minted intent ID, persisted before send, reconciled on timeout, duplicate guard |
| Approval | "Route to a human" | Separate channel, signed by the approver's hardware-backed key over the request hash, single-use, canonical rendering |
| Provider scope | Adyen-specific | Provider-neutral core; Adyen first; a second connector proves the boundary |
| Audit trail | Full input/output logged | Redacted evidence record, hash chain with signed external checkpoints |
