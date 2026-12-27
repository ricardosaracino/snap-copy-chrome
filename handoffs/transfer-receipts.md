# Transfer receipts for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/transfer-receipts.md) · [HTTP contract](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/HTTP.md)

Let senders see an opt-in report while the result page remains open.

Requires revision-bound delivery claims and private sender status.

Related handoffs — [Shared WebSockets](websockets.md)

## Integration points

Use a separate receipt-read grant and the visible event subscription. The initial extension sends files. It cannot attest to a recipient saving a local copy.

## Implementation

1. Explain the status shared with the sender. Fetch the private per-file state on receipt changes and recover once after reconnect. Use separate labels for upload complete and save confirmed.
2. Discard receipt access when the result closes. Keep no recipient information in extension storage, badges or notifications. The normal link continues to follow transfer expiry.

## Acceptance

Test a browser-only download, verified native save, denied subscription and duplicate confirmation. Never infer receipt from the page opening.

**Cross-client check [TR](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Distinguish save success, download-manager dispatch, failed decryption, interrupted write and duplicate confirmation. Only one verified client acknowledgement counts.
