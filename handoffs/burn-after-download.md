# Burn after download for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/burn-after-download.md) · [HTTP contract](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/HTTP.md)

Offer burn only after the API and compatible receivers can enforce it.

Depends on the receipt contract and server-enforced exclusive claims.

Related handoffs — [Transfer receipts](transfer-receipts.md)

## Delivery requirements

Burn defaults off. A sender can toggle **Burn all** and individual fire icons. Apply the setting before publication for queued files. Lock changes during a claim. Explain that only a confirmed save removes the server copy. Unsupported clients must decline protected originals.

After saving, use **Burning** in the pending colour and show burning and burned counts. Retry an uncertain confirmation with the same claim. Once deletion is confirmed, remove the row and preview on both sides. Keep the totals and completion summary even for an empty list. Never delete the saved destination.

## Integration points

Use policy-aware transfer creation and private receipt status from the review page. Default the option off and keep it unavailable for unsupported flows.

## Implementation

1. State the per-file removal rule, confirmable destination requirement and retry limitation before the user sends. Preserve the policy on upload retry.
2. On an unsupported policy or creation failure, stop with a clear message. Do not retry as a normal share. Remove consumed rows and remove stale share actions.

## Acceptance

Test older clients, failed policy negotiation, missed receipt events and worker suspension. Never advertise a guarantee that the recipient retained only one copy.

**Cross-client check [BA](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Race two readers, abort one, confirm a retry and replay the old confirmation after a replacement. Only the confirmed revision becomes unavailable.
