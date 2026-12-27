# Chrome implementation and release checks

[Handoffs](handoffs/README.md) · [Permissions](PERMISSIONS.md) · [Cross-client tests](https://github.com/ricardosaracino/snap-copy-proposal/blob/main/TESTING.md)

Run with synthetic files and a disposable Chrome profile. Record the browser and extension versions,
the tested package and the result for each scenario. These are proposed checks for a future build.

| Test                                                                   | Expected result                                                                                       |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Install the packaged extension and inspect its manifest                | Only reviewed permissions, packaged code and intended network origins are present.                    |
| Open a link containing a private query and edit it                     | The reviewed value becomes the UTF-8 file. No page text or history is included.                       |
| Select multiline Unicode text beside HTML                              | The selection stays plain text. No scripts or page markup execute.                                    |
| Choose an image that needs access, deny it and cancel                  | No broad grant, credentialed retry or upload.                                                         |
| Navigate during capture or restart the worker before review            | Stale items cannot reach the wrong tab. A missing item prompts for a new selection.                   |
| Close the review before Send and during a send                         | No unapproved upload, background retry or retained sender grant. Explain partial completion.          |
| Exercise an oversized item, full storage, 409, 429 and offline service | Show a specific recoverable state. Never claim another transfer or retry rejected bytes indefinitely. |
| Send one approved item, scan on Android and download on Web            | The exact reviewed bytes arrive. QR and link contain no write token.                                  |
| Deny clipboard access and navigate by keyboard                         | Manual paste or copy remains possible. Focus, error messages and progress are accessible.             |
| Inspect traffic, logs, temporary storage and packaging output          | No private text in logs, no persistent credentials, no debug origins, signing keys or remote scripts. |

Before store submission, compare the built manifest, actual requests, privacy notice, store answers,
screenshots and user-visible changes. Verify the declared version and build from a clean checkout.
Only enable optional policies after the relevant cross-client acceptance cases pass.
