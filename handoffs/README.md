# Snap Copy Chrome handoffs

[Shared proposal](https://github.com/ricardosaracino/snap-copy-proposal) · [Roadmap](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/ROADMAP.md) · [All projects](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/README.md) · [Acceptance tests](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md)

This repository is in planning. These briefs describe proposed work.

Start with the extension handoff. Later integrations are optional and must stay hidden until their server and client prerequisites pass.

| Handoff                                       | Outcome                                                                         | Test |
| --------------------------------------------- | ------------------------------------------------------------------------------- | ---- |
| [Snap Copy Chrome](snap-copy-chrome.md)       | Send exactly one reviewed browser item with a QR code or temporary link.        | CH   |
| [Snap Paste](snap-paste.md)                   | Use the shared Paste conventions for a selected paragraph, URL or screenshot.   | SP   |
| [Strip metadata](strip-metadata.md)           | Offer photo cleaning for image bytes the extension is authorized to read.       | SM   |
| [Shared WebSockets](websockets.md)            | Use the shared event channel only while a visible extension view needs updates. | WS   |
| [Snap Copy Live](snap-copy-live.md)           | Offer a currently approved pair as an explicit destination in the review page.  | PL   |
| [Transfer receipts](transfer-receipts.md)     | Let senders see an opt-in report while the result page remains open.            | TR   |
| [Burn after download](burn-after-download.md) | Offer burn only after the API and compatible receivers can enforce it.          | BA   |

## Verification

Follow the [permission rationale](../PERMISSIONS.md) and run the relevant [extension checks](../TESTING.md) on the packaged build. Keep all review and upload actions explicit.

Follow the [project instructions](../AGENTS.md). Update privacy text and release notes when behaviour changes. Keep planned work out of store announcements.
