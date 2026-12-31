# Agent instructions for Snap Copy Chrome

## Start here

[README](README.md) · [Privacy policy](PRIVACY.md) · [License](LICENSE) · [Handoffs](handoffs/README.md) · [Changelog](CHANGES.md)

Run `git status --short` and review the relevant diff before editing. Preserve unrelated changes.

| Task            | Where to start                                                                                                                                                                    |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Planning status | Start with the [extension handoff](handoffs/snap-copy-chrome.md). The proposed workflow has no runnable package or store build yet.                                               |
| Browser access  | Trace each toolbar or context-menu action through [permissions](PERMISSIONS.md), the review screen and [privacy](PRIVACY.md). Specify what leaves the browser on send and cancel. |
| Verification    | Use the [test matrix](TESTING.md) to record expected results. Distinguish documented scenarios from tests run on an installed extension.                                          |

## Git permissions

- Leave edits unstaged for review by default. A request to commit authorizes staging and committing the requested work. A request to push also authorizes the necessary commit and a normal push to the requested branch, including `main` when specified.
- Apply permission only to the repositories and changes in the current request. For a multi-project request, check each repository separately. Preserve unrelated staged, unstaged and untracked work.
- Review the diff, run applicable checks and verify the destination before pushing. If the remote advances, inspect the new commits and revalidate the combined result. Verify the remote commit and report CI failures or pending checks.
- Get separate explicit authorization for history rewrites, force pushes, tags, releases, signing, store submissions and deployments. A Git push alone grants none of these permissions.

## Handoff lifecycle

Use the [handoff index](handoffs/README.md) as the source of status. Read the relevant brief and check the current branch before resuming work. Keep one row per brief and update it in the same change as the work.

- **Planned** records a proposal. **In progress** means work has started. **Blocked** names the dependency and what would unblock it.
- **Partial** separates working behaviour from outstanding scope. **Implemented** requires a link to the implementation or delivered document and verification evidence. Record release status separately.
- **Archived** retains the history of a retired or superseded item. Link its replacement or explain why it ended. Reopen the existing item if work resumes.

For a new brief, use `handoffs/<topic>.md`. Record the goal, owning component, current behaviour, remaining work, relevant files, checks and results, and the next concrete action. Keep secrets and personal data out of examples. Use the existing guide directly when it already covers the topic.

## Continuous integration

[CI](.github/workflows/ci.yml) runs on pull requests targeting `main`, pushes to `main` and manual dispatch. Run `python .github/check_docs.py` from the repository root with Python 3.10 or newer to check local file links, JSON examples and handoff coverage.

The checks cover the proposed extension documents. Add build, lint, type and browser checks when the executable extension exists. Track manual scenarios in the [test matrix](TESTING.md).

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
Never change versions, sign, tag, upload or publish a release without authorization.
