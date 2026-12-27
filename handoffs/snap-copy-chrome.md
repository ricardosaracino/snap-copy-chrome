# Snap Copy Chrome extension

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/snap-copy-chrome.md) · [Privacy](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/PRIVACY.md)

Send exactly one reviewed browser item with a QR code or temporary link.

Start with the Standard v2 contract and explicit review. Pairing is optional.

Related handoffs — [Snap Paste](snap-paste.md)

## Integration points

Start with a Manifest V3 service worker, a durable review page in an extension tab, typed item adapters and one v2 HTTP client. This repository starts with planning files only.

## Implementation

1. Register a toolbar action for the active URL and context menus for link, selection and image. Validate schemes and length. Use a one-time local message to the review page. Show the actual payload. Require an explicit Send action.
2. Load current limits, create a fresh Standard transfer, upload one file, display the returned result and generate the QR locally. Handle cancellation and grant loss without a duplicate transfer. Clear temporary content on close.

## Acceptance

Exercise the entire [Chrome checklist](../TESTING.md). Test worker suspension before review, an unsupported browser page, a rejected host permission, a full server and one successful download on Android.

**Cross-client check [CH](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Send one tab link and one selection. Deny image access, close the view and restart the worker. Never send an unreviewed payload.
