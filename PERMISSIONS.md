# Proposed Chrome permissions

[Implementation](handoffs/snap-copy-chrome.md) · [Privacy notice](PRIVACY.md) · [Test plan](TESTING.md)

Start with an explicit browser action. Add a permission only when a working feature and a denial
test demonstrate the need. Document any change in the store disclosure before release.

| Capability                   | Intended use                                                        | Failure or narrower option                                                                               |
| ---------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `contextMenus`               | Receive the selected text, link or image address after a menu click | Read only the data needed for the chosen action. No page scan.                                           |
| `activeTab`                  | Read the current tab URL on a deliberate toolbar action             | Reject unsupported schemes and restricted pages. Avoid general browsing access.                          |
| `https://snapcopy.cc/*`      | Allow the extension page to call the Snap Copy service              | Restrict the HTTP adapter to the configured v2 paths. Reject unexpected redirects.                       |
| Optional, exact image origin | Retrieve one eligible image when a normal request is unavailable    | Defer arbitrary-origin access. Start with readable images, a user-selected file or explicit URL sharing. |
| Deliberate paste or copy     | Handle user input in the focused review page                        | Prefer the paste event and manual copy. No persistent clipboard access.                                  |

## Processing boundaries

The worker receives the chosen menu event and opens an extension-owned review page. Bind a single
pending item to that page through a validated one-time message exchange. Never put a selection,
URL, ticket or key in a tab URL. If the worker loses the pending item, show **Select again**.
The visible page owns an approved upload, and discards previews and credentials when it closes.

Do not request general history, cookies, downloads, unrestricted host access or permanent content
scripts for the initial flow. Do not load a page's credentialed request or let page messages choose an
arbitrary fetch target. Restrict remote images to validated HTTPS origins, omit credentials, reject
unapproved redirects and enforce size and decoded pixel limits. Do not fetch local addresses or
unsupported schemes. No remote executable code.

[Context menu API](https://developer.chrome.com/docs/extensions/reference/api/contextMenus) · [Temporary tab access](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab) · [Extension requests](https://developer.chrome.com/docs/extensions/develop/concepts/network-requests) · [Worker lifetime](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
