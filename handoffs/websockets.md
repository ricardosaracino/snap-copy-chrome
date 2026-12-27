# Shared WebSockets for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/websockets.md) · [Event protocol](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/WEBSOCKETS.md)

Use the shared event channel only while a visible extension view needs updates.

Implement the shared transport before enabling any live views.

## Integration points

Keep the one-off sender independent of sockets. A future paired view or live receipt view owns its connection and the corresponding scoped tickets.

## Implementation

1. Add the packaged extension origin to the API allowlist through a reviewed configuration change. Validate the public endpoint and extension CSP. Never store raw grants in synchronized or local settings.
2. Close when the view ends. Fetch a new authorized snapshot after reconnect. Do not hold the service worker alive or run a background polling alarm.

## Acceptance

Test a closed review page, a suspended worker, a rejected extension origin and a blocked upgrade. A normal QR share must work without a socket.

**Cross-client check [WS](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Connect two clients, commit an upload, disconnect one client and verify recovery with an HTTP snapshot. Reject a reused ticket and an expired grant.
