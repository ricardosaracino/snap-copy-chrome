# Burn after download for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/burn-after-download.md) · [HTTP contract](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/HTTP.md)

Offer burn only after the API and compatible receivers can enforce it.

Depends on the receipt contract and server-enforced exclusive claims.

Related handoffs — [Transfer receipts](transfer-receipts.md)

## Integration points

Use policy-aware transfer creation and private receipt status from the review page. Default the option off and keep it unavailable for unsupported flows.

## Implementation

1. State the per-file removal rule, confirmable destination requirement and retry limitation before the user sends. Preserve the policy on upload retry.
2. On an unsupported policy or creation failure, stop with a clear message. Do not retry as a normal share. Replace a consumed result with its confirmed state and remove stale share actions.

## Acceptance

Test older clients, failed policy negotiation, missed receipt events and worker suspension. Never advertise a guarantee that the recipient retained only one copy.

**Cross-client check [BA](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Race two readers, abort one, confirm a retry and replay the old confirmation after a replacement. Only the confirmed revision becomes unavailable.
