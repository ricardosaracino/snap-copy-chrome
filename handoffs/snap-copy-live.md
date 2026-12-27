# Snap Copy Live for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/snap-copy-live.md) · [Event protocol](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/WEBSOCKETS.md)

Offer a currently approved pair as an explicit destination in the review page.

Reuse the invitation mechanism and authenticated event connection.

Related handoffs — [Shared WebSockets](websockets.md)

## Integration points

Depend on the foreground WebSocket handoff and the shared pair API. Do not persist device membership across browser sessions.

## Implementation

1. Pair in the visible page, require the matching approval and show the destination immediately before sending. Create one ordinary transfer per reviewed selection.
2. Send only the authorized offer reference through HTTPS. On expiry or unlink, clear the destination and ask the user to choose again. Never silently fall back to a public share.

## Acceptance

Test worker restart, page close, stale offers and a pair that expires between review and upload. A failed offer must not resend the content.

**Cross-client check [PL](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Approve two devices once, send in both directions, reconnect one and reject a third device. Ending the session stops new offers.
