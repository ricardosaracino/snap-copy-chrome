# Snap Paste for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/snap-paste.md) · [Privacy](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/PRIVACY.md)

Use the shared Paste conventions for a selected paragraph, URL or screenshot.

Uses ordinary v2 files and the local review queue. Pairing is optional.

## Integration points

Accept the context-menu selection or a deliberate paste in the review page. Keep text input separate from browser tab metadata and clipboard permissions.

## Implementation

1. Represent links and text as neutral UTF-8 files. Preserve line endings and Unicode. Validate PNG input and discard unneeded HTML. Show the exact destination and a plain-text preview.
2. Reject oversized input before transfer creation. Permit editing or cancellation. Recompute the outgoing bytes after edits. Keep raw text and thumbnails outside durable storage.

## Acceptance

Test query strings, multiline and right-to-left text, HTML, mixed clipboard types, restricted pages and copy denial. No passive clipboard access.

**Cross-client check [SP](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Round-trip Unicode text, multiline code, a link and a screenshot. Deny clipboard access and confirm manual fallback. Cancel without a network write.
