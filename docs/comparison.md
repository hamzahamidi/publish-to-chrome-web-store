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
