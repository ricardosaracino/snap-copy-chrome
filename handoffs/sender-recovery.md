# Sender recovery for Chrome

[Project handoffs](README.md) · [Shared feature brief](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/handoffs/sender-recovery.md) · [HTTP contract](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/HTTP.md)

## Goal

A transfer UUID identifies the session. A random six-digit code restores read-only status for up to ten minutes, capped by transfer expiry. Rotate it on use without extending its lifetime. Five bad guesses disable recovery only. Never expose the code in a URL, QR, log or persistent client storage.

Secure Copy still requires the original key for local decryption. A code cannot restore write access, queued files, previews or keys. Keep the current writer independent of the status grant.

## Next steps

The proposed extension sends from a review page. Open a private status view only on user request. Require fresh code entry after the page closes. Keep secrets out of extension storage, service worker state, content scripts and URLs. Test closing and reopening the view and verify that no write controls return.

## Verification

Planned. The current baseline has no sender recovery flow. Run [RCV](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md#scenarios) against both Standard and Secure Copy before rollout.
