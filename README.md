# Publish to Chrome Web Store

Publish updates to an existing Chrome extension from GitHub Actions, with Chrome Web Store API v2.

### [Documentation website](https://hamidihamza.com/extension-publishing/chrome/)

[![CI](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-chrome-web-store?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-chrome-web-store)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-chrome-web-store)](LICENSE)

- **No stored publishing secret.** The recommended setup uses GitHub OIDC to get a 30-minute Google token.
- **Skips finished work.** A re-run does not upload a version that is already published or in review.
- **More than uploads.** It also handles partial rollouts, signed CRX files, drafts and dry runs.

Publishing to Firefox or Edge too? See [which action to use](#related-actions).

## Quick start

1. **Check the extension.** It must already exist in the Developer Dashboard, with its listing filled out. See the [requirements](https://hamidihamza.com/extension-publishing/chrome/publish/#before-you-start).
2. **Connect GitHub to Google Cloud.** Do the [OIDC setup](https://hamidihamza.com/extension-publishing/chrome/oidc-setup/) once, or use the [OAuth credentials you already have](https://hamidihamza.com/extension-publishing/chrome/refresh-token/).
3. **Add the workflow.** Copy the [full workflow](https://hamidihamza.com/extension-publishing/chrome/publish/#with-workload-identity-federation-recommended) to `.github/workflows/publish.yml`. Add your build commands, and replace the publisher ID and item ID with yours from the Developer Dashboard. With OAuth credentials, use the publish step from that guide instead of the last two steps.
4. **Release.** Raise `version` in `manifest.json`, commit, and push a tag such as `v1.2.3`. Approve the job if GitHub asks.

To test first, add `dry-run: true` to the last step. A [dry run](https://hamidihamza.com/extension-publishing/chrome/publish/#trying-it-first) checks the package and that the token can read the item, and uploads nothing.

The publish job in that workflow:

```yaml
publish:
  needs: build
  runs-on: ubuntu-latest
  environment: chrome-web-store
  permissions:
    id-token: write
  concurrency:
    group: chrome-web-store
    cancel-in-progress: false
  steps:
    - uses: actions/download-artifact@v8
      with:
        name: extension
    - id: auth
      uses: google-github-actions/auth@v3
      with:
        workload_identity_provider: ${{ vars.CWS_WIF_PROVIDER }}
        service_account: ${{ vars.CWS_SERVICE_ACCOUNT }}
        token_format: access_token
        access_token_scopes: https://www.googleapis.com/auth/chromewebstore
        access_token_lifetime: 1800s
        create_credentials_file: false
        export_environment_variables: false
    - uses: hamzahamidi/publish-to-chrome-web-store@v1
      with:
        access-token: ${{ steps.auth.outputs.access_token }}
        publisher-id: your-publisher-id
        item-id: abcdefghijklmnopabcdefghijklmnop
        zip: extension.zip
```

## Inputs

<details>
<summary>Show all 15 inputs</summary>

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `access-token` | one of the two credential forms | | Access token with the `https://www.googleapis.com/auth/chromewebstore` scope |
| `client-id`, `client-secret`, `refresh-token` | one of the two credential forms | | OAuth client and refresh token, exchanged for an access token at the start of the run |
| `publisher-id` | yes | | Publisher ID from the Account page of the Developer Dashboard |
| `item-id` | yes | | The 32 letter extension ID |
| `zip` | one of `zip` or `crx`, unless `rollout-only` | | Path to the extension ZIP, with `manifest.json` at its root |
| `crx` | one of `zip` or `crx`, unless `rollout-only` | | Path to a CRX3 you signed, for an item opted in to Verified CRX Uploads. Uploaded as is |
| `publish` | no | `true` | `false` uploads the package as a draft without submitting it |
| `dry-run` | no | `false` | `true` stops after the status check and reports what would happen |
| `deploy-percentage` | no | | Share of users, 0 to 100, who get the version. Needs `publish: true`. See [Partial rollout](docs/partial-rollout.md) |
| `rollout-only` | no | `false` | `true`, with `deploy-percentage` and no `zip` or `crx`, raises the rollout of the newest published version without uploading. It cannot be combined with `skip-review`, `block-on-warnings` or `publish-type: staged` |
| `skip-review` | no | `false` | `true` asks the store to publish without review. The store refuses the submission when the change needs review. Needs `publish: true` |
| `block-on-warnings` | no | `false` | `true` makes the store refuse the submission when it has warnings. Needs `publish: true` |
| `publish-type` | no | `default` | `default` makes the version live once it passes review. `staged` holds the approved version until you publish it in the dashboard or with a separate publish call to the API. You have 30 days after approval, then it reverts to a draft and needs a new review. This action does not publish a staged version, even when re-run |

</details>

## Outputs

<details>
<summary>Show all 3 outputs</summary>

| Output | Description |
| --- | --- |
| `result` | `submitted`, `uploaded` (when `publish` is `false`), `skipped` (this version was already in the store, or its rollout already reached `deploy-percentage`), `raised` (the rollout of the published version went up) or `dry-run` (a dry run that would upload or raise) |
| `state` | Store state of this version at the end, such as `PENDING_REVIEW`, `STAGED` or `PUBLISHED`. Empty when `result` is `uploaded`, or `dry-run` for an upload, or when the store reports no state after submitting |
| `version` | The version read from `manifest.json` in the ZIP, or in the ZIP inside the CRX, or with `rollout-only` the newest published version |

</details>

## Guides

| Guide | What it covers |
| --- | --- |
| <a id="before-you-start"></a><a id="usage"></a><a id="with-workload-identity-federation-recommended"></a><a id="trying-it-first"></a>[Publish](https://hamidihamza.com/extension-publishing/chrome/publish/) | Requirements, the full workflow and a dry run |
| <a id="setting-up-workload-identity-federation"></a><a id="repositories-without-environments"></a><a id="publishing-from-a-branch"></a>[OIDC setup](https://hamidihamza.com/extension-publishing/chrome/oidc-setup/) | Google Cloud and repository settings, once |
| <a id="with-an-oauth-refresh-token"></a>[Refresh token or service account key](https://hamidihamza.com/extension-publishing/chrome/refresh-token/) | Keep the credentials you already have |
| <a id="partial-rollout"></a>[Partial rollout](https://hamidihamza.com/extension-publishing/chrome/partial-rollout/) | Release to a share of users and raise it later |
| <a id="with-verified-crx-uploads-optional"></a>[Verified CRX Uploads](https://hamidihamza.com/extension-publishing/chrome/verified-crx/) | Sign the package in its own job |
| [Moving off API v1.1](https://hamidihamza.com/notes/migrate-chrome-web-store-api-v2-github-actions/) | Move to API v2 and keep your OAuth credentials |
| <a id="moving-from-plasmohqbpp"></a>[Moving from PlasmoHQ/bpp](https://hamidihamza.com/extension-publishing/chrome/migrate-from-bpp/) | Hand Chrome over and keep the other stores |
| <a id="what-it-does"></a><a id="limits"></a>[How it works](https://hamidihamza.com/extension-publishing/chrome/how-it-works/) | Each step, each store state and the limits |
| <a id="trust-and-security"></a><a id="every-request-the-action-makes"></a><a id="what-it-does-not-do"></a><a id="the-code"></a><a id="how-it-is-checked"></a><a id="your-side"></a>[Trust and security](https://hamidihamza.com/extension-publishing/chrome/trust-and-security/) | Every request, the code and how it is checked |
| <a id="how-it-compares"></a><a id="why-this-action"></a>[Comparison](https://hamidihamza.com/extension-publishing/chrome/comparison/) | Why this action, next to four others |
| <a id="faq"></a><a id="do-i-need-google-cloud"></a><a id="does-it-store-a-secret"></a><a id="is-it-safe-to-re-run-a-release"></a><a id="can-i-try-it-without-publishing"></a><a id="does-it-work-with-private-repositories-and-other-operating-systems"></a><a id="can-i-use-verified-crx-uploads"></a><a id="is-it-made-by-google"></a>[FAQ](https://hamidihamza.com/extension-publishing/chrome/faq/) | Short answers to common questions |

The same pages are in this repository under [docs/](docs/README.md).

<a id="other-stores"></a>

## Related actions

- **One job per store:** use this action with the [Firefox](https://github.com/hamzahamidi/publish-to-firefox-add-ons) and [Edge](https://github.com/hamzahamidi/publish-to-edge-add-ons) actions. Each job holds only its own store's credentials, and you can retry one store alone.
- **One step for two or three stores:** use [Publish to Extension Stores](https://github.com/hamzahamidi/publish-to-extension-stores). The workflow is shorter, but one job holds every credential.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)

Not affiliated with or endorsed by Google. Chrome Web Store is a trademark of Google LLC.
