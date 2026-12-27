# Strip metadata for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/strip-metadata.md) · [Privacy](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/PRIVACY.md)

Offer photo cleaning for image bytes the extension is authorized to read.

Needs a shared fixture set and a tested format allowlist.

## Integration points

Use the image review step before the common transfer adapter. Keep an explicit distinction between file bytes and sharing an image URL.

## Implementation

1. Verify the image type and dimensions, normalize orientation and re-encode a private copy. Verify the tag allowlist. Build the review preview from that exact copy.
2. For an unsupported file or missing origin grant, offer cancel or an explicit alternative. A URL itself cannot be scrubbed. Discard temporary URLs and buffers after use.

## Acceptance

Test a tagged image, inaccessible source, unsupported animation, redirect and cancellation. A URL-only fallback must never appear as a cleaned file.

**Cross-client check [SM](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios)** — Use a rotated GPS-tagged JPEG, PNG and an unsupported file. Inspect outbound bytes and preview tags. Verify originals are intact and failures require a decision.
