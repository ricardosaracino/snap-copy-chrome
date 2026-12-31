# Snap Copy for Chrome

Send a link, selected text, a tab address or an image from Chrome to another device using a
temporary Snap Copy link or QR code.

**Planning stage.** This repository contains the extension design and development handoffs.
There is no installable build or Chrome Web Store listing yet. You can use
[Snap Copy on the web](https://snapcopy.cc/) today.

**[Start implementation](handoffs/snap-copy-chrome.md)** · [All handoffs](handoffs/README.md) · [Permissions](PERMISSIONS.md) · [Testing](TESTING.md) · [Ecosystem roadmap](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/ROADMAP.md)

[Privacy policy](PRIVACY.md) · [MIT license](LICENSE) · [Agent guide](AGENTS.md) · [Changelog](CHANGES.md)

## Proposed workflow

1. Choose the toolbar action to send the current page address, or right-click a link, selection or image.
2. Review exactly what will leave the browser. Edit the text, remove private URL parameters, choose
   a supported image option or cancel.
3. Choose **Send**. Scan the resulting QR code on a phone or copy the temporary download link.
4. Close the result to clear the extension's working state. Files already sent follow Snap Copy's
   expiry and deletion rules.

| Selection           | Outgoing item                        | What stays behind                          |
| ------------------- | ------------------------------------ | ------------------------------------------ |
| Current tab or link | Reviewed URL as a small text file    | Page contents and browsing history         |
| Selected text       | Plain UTF-8 text                     | Other page text and markup                 |
| Image               | A single reviewed file if accessible | Other images, cookies and page credentials |
| Pasted screenshot   | A reviewed PNG                       | Clipboard history                          |

## First release boundary

Use Manifest V3, TypeScript and a dedicated extension review page. Start with Standard Copy.
Use a fresh UUID, read the API's public limits, create one transfer on Send and upload through the
[existing v2 endpoints](https://github.com/ricardosaracino/snap-copy-api/blob/main/openapi.yaml). Generate the QR code locally. Never send
content to a third-party QR service.

Keep Secure Copy unavailable until the extension passes the existing cross-client encryption and
manifest tests. Introduce pairing, receipts and burn only after the corresponding API capabilities
are available. Keep a failed protected action protected. Do not offer an invisible downgrade.

This extension sends individual items. [Snap Scrape](https://github.com/ricardosaracino/snap-scrape-chrome-extension)
remains a separate image collection tool.

## Development

Start with [the first handoff](handoffs/snap-copy-chrome.md). The initial implementation should
add reproducible build, lint, type-check and test scripts, then replace this planning note with
verified setup instructions. Bundle all executable dependencies locally. Keep signing material and
generated packages outside version control.

[Contributing](CONTRIBUTING.md) · [Report a security concern](SECURITY.md)

## License

[MIT License](LICENSE) · Copyright © 2026 Ricardo Saracino
