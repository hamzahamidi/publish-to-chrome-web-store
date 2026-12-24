# How the Chrome action compares

Store API version, credentials, signed uploads and runtime packages of five publishing actions.

Checked on 26 September 2026 from each repository's `action.yml`, `package.json` and upload code.

| Action | Store API | Credentials it accepts | Signed CRX upload | Runtime packages | What the runner executes |
| --- | --- | --- | --- | --- | --- |
| This action | v2 | Access token (for example from Workload Identity Federation), or OAuth refresh token | Yes, plus a `sign` action | None | The TypeScript source in `src/` |
| [mnao305/chrome-extension-upload](https://github.com/mnao305/chrome-extension-upload) | v2 | OAuth refresh token | No: every upload is labeled as a ZIP | 3 | A bundled `dist/index.js` |
| [wdzeng/chrome-extension](https://github.com/wdzeng/chrome-extension) | v2 | OAuth refresh token | No | 3 | A bundled `index.cjs` |
| [cssnr/webstore-publish-action](https://github.com/cssnr/webstore-publish-action) | v2 | Bearer token, or a service account key | No | 5 | A bundled `dist/index.js` |
| [PlasmoHQ/bpp](https://github.com/PlasmoHQ/bpp) | v1.1 | OAuth refresh token | No | None, bundled | `index.js`, declared for Node 20 |

## Why this action

- **The credential is short-lived.** Three of the four actions [compared here](comparison.md) require an OAuth refresh token, a long-lived secret that can publish every extension of the publisher. Here the Workload Identity provider issues a 30-minute token only to a tag run of your repository, in an environment that can require approval, and no reusable publishing credential is stored in GitHub.
- **The store API leaves the checks to you.** `publish` takes no version and submits whatever was uploaded last, and the store refuses uploads during a review. The action checks the state before uploading and again after submitting. See [What it does](how-it-works.md#what-it-does).
- **Signing stays away from the token.** For items opted in to Verified CRX Uploads, a companion `sign` action signs the package in a separate job, so the signing key and the store token never meet.
