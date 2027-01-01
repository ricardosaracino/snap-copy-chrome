# Snap Copy Chrome handoffs

[Lifecycle and status definitions](../AGENTS.md#handoff-lifecycle)

Status describes the linked scope on `main`. Confirm deployment or store availability separately.

[Shared proposal](https://github.com/ricardosaracino/snap-copy-proposal) · [Roadmap](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/ROADMAP.md) · [All projects](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/README.md) · [Acceptance tests](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md)

This repository is in planning. These briefs describe proposed work.

Start with the extension handoff. Later integrations are optional and must stay hidden until their server and client prerequisites pass.

| Handoff | Status | Outcome | Test |
| --- | --- | --- | --- |
| [Snap Copy Chrome](snap-copy-chrome.md) | Planned | Send exactly one reviewed browser item with a QR code or temporary link. | CH |
| [Snap Paste](snap-paste.md) | Planned | Use the shared Paste conventions for a selected paragraph, URL or screenshot. | SP |
| [Strip metadata](strip-metadata.md) | Planned | Offer photo cleaning for image bytes the extension is authorized to read. | SM |
| [Shared WebSockets](websockets.md) | Planned | Use the shared event channel only while a visible extension view needs updates. | WS |
| [Snap Copy Live](snap-copy-live.md) | Planned | Offer a currently approved pair as an explicit destination in the review page. | PL |
| [Sender recovery](sender-recovery.md) | Planned | Recover private sender status with a one-time code. | RCV |
| [Transfer receipts](transfer-receipts.md) | Planned | Let senders see an opt-in report on the private status page. | TR |
| [Burn after download](burn-after-download.md) | Planned | Offer burn only after the API and compatible receivers can enforce it. | BA |

## Verification

Follow the [permission rationale](../PERMISSIONS.md) and run the relevant [extension checks](../TESTING.md) on the packaged build. Keep all review and upload actions explicit.

Follow the [project instructions](../AGENTS.md). Update privacy text and release notes when behaviour changes. Keep planned work out of store announcements.
