# Agent instructions for Snap Copy Chrome

## Start here

[README](README.md) · [Privacy policy](PRIVACY.md) · [License](LICENSE) · [Handoffs](handoffs/README.md) · [Changelog](CHANGES.md)

Run `git status --short` and review the relevant diff before editing. Preserve unrelated changes.

| Task            | Where to start                                                                                                                                                                    |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Planning status | Start with the [extension handoff](handoffs/snap-copy-chrome.md). The proposed workflow has no runnable package or store build yet.                                               |
| Browser access  | Trace each toolbar or context-menu action through [permissions](PERMISSIONS.md), the review screen and [privacy](PRIVACY.md). Specify what leaves the browser on send and cancel. |
| Verification    | Use the [test matrix](TESTING.md) to record expected results. Distinguish documented scenarios from tests run on an installed extension.                                          |

## Project scope

Work in this repository unless the user includes others. Read [the feature index](handoffs/README.md),
[permissions](PERMISSIONS.md) and [privacy](PRIVACY.md) before changes. This is an explicit, single-item
sharing tool. Preserve review and consent. Keep planned features visibly separate from released ones.

## Consistency

- Use strict TypeScript. Keep one typed boundary for extension messages, one input validation path,
  one API client, one upload queue and one error model. Normalize input before validation. Reuse
  existing implementations and consolidate duplicate logic within the change.
- Use one shared set of UI tokens and components for spacing, typography, radius, colour, icon size,
  buttons, controls, focus, disabled states and progress. Match established Snap Copy terminology.
  Do not introduce one-off styles, duplicate dialogs or alternative validation for another entry point.
- Keep keyboard navigation, focus restoration, contrast, zoom, visible errors and busy states working.
  Test the same action from the toolbar and context menu.
- Limit worker duties to browser events and routing. Keep review and approved uploads in a visible
  extension page. Treat external content as untrusted. Validate sender and destination. Render text
  as text. Never log content, grants, keys or transfer links.
- For each new permission, document the user action, scope, fallback and test. Bundle code locally.
  Reject insecure redirects and never silently downgrade Secure Copy or another requested policy.

## Documentation and handoff

- Keep the README introduction and navigation above the detailed sections. Preserve section anchors, examples and third-party notices.
- Check relative links, heading targets and the final diff. Keep policy wording and licensing terms intact during layout changes.
- Summarize the change, checks run, remaining risks and next step if work is unfinished. List unresolved permission decisions and the next acceptance case.

## Checks and changes

Keep separate feature files in `handoffs/`. Update the index, privacy notice, permission rationale and
user-visible changes when relevant. Use `CHANGES.md` under Unreleased. Add store notes for actual
user-facing releases. Never present planning work as installed behaviour.

Run applicable formatting, lint, type checks, tests and package validation once available. Use
[the test matrix](TESTING.md). Check links and whitespace for documentation-only updates. Review
the final diff, include a suggested imperative commit title and bullets, and report skipped checks.
Leave work uncommitted unless the user explicitly requests Git updates. Never change versions,
sign, tag, upload or publish a release without authorization.
