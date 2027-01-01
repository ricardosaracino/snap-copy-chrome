# Transfer receipts for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/transfer-receipts.md) · [HTTP contract](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/HTTP.md)

Let senders see an opt-in report on the private status page.

Requires revision-bound delivery claims and private sender status.

Related handoffs — [Shared WebSockets](websockets.md)

## Delivery requirements

Deliver receipts together with [burn after download](burn-after-download.md) and [sender recovery](sender-recovery.md). Inform recipients before saving. Count each file UUID once after a complete original response and a client report of successful verification, write and close. Never count a preview, browser dispatch, cancellation or failed save. A receipt cannot prove identity or viewing.

Show **Transferred** and a transferred count on the sender. Keep the status grant separate from write access. Use `receipt.changed` for private snapshot refresh and `transfer.changed` for listing refresh. Reconcile on reconnect. Keep only the file UUID, time and burn result after consumption, until transfer expiry.

## Integration points

Use a separate receipt-read grant and the visible event subscription. The initial extension sends files. It cannot attest to a recipient saving a local copy.

## Implementation

1. Explain the status shared with the sender. Fetch the private per-file state on receipt changes and recover once after reconnect. Use separate labels for upload complete and save confirmed.
2. Discard receipt access when the result closes. Keep no recipient information in extension storage, badges or notifications. The normal link continues to follow transfer expiry.

## Acceptance

Test a browser-only download, verified native save, denied subscription and duplicate confirmation. Never infer receipt from the page opening.

**Cross-client check [TR](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Distinguish save success, download-manager dispatch, failed decryption, interrupted write and duplicate confirmation. Only one verified client acknowledgement counts.
