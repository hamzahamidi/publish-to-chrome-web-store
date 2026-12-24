# Publish to Chrome Web Store

[![CI](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/ci.yml)
[![CodeQL](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/hamzahamidi/publish-to-chrome-web-store/actions/workflows/codeql.yml)
[![GitHub Marketplace](https://img.shields.io/github/v/release/hamzahamidi/publish-to-chrome-web-store?label=Marketplace&logo=github)](https://github.com/marketplace/actions/publish-to-chrome-web-store)
[![runtime deps](https://img.shields.io/badge/runtime%20deps-0-2ea44f)](package.json)
[![license](https://img.shields.io/github/license/hamzahamidi/publish-to-chrome-web-store)](LICENSE)

Publish Chrome extension updates from GitHub Actions with Chrome Web Store API v2. Use GitHub OIDC for short-lived access tokens with no long-lived publishing credential stored in GitHub.

- **Moving off v1.1?** Follow the [API v2 migration guide](https://hamidihamza.com/notes/migrate-chrome-web-store-api-v2-github-actions/). You can keep your existing OAuth credentials for the migration. See [Google's deprecation schedule](https://developer.chrome.com/docs/webstore/api/migration#deprecation_timeline).
- **Removing a stored publishing credential?** Follow the [OIDC setup](docs/oidc-setup.md), then copy the [build and publish workflow](docs/publish.md#with-workload-identity-federation-recommended). The example requests a 30-minute token.
- **Inspect a real release.** See the [Yoke workflow](https://github.com/hamzahamidi/yoke/blob/d01ee933811ef13496232e015fd4f9174a577f07/.github/workflows/publish-npm.yml) and its [Chrome Web Store job](https://github.com/hamzahamidi/yoke/actions/runs/49445134319/job/152209536627).

The action checks the store before uploading, skips versions already published or in review, and runs without runtime dependencies. It supports signed CRX uploads, partial rollouts and dry runs.

Full guides are in [docs/](docs/README.md) and on the [documentation site](https://hamidihamza.com/extension-publishing/chrome/).

## Quick start

Start with an existing Chrome Web Store item, a Google Cloud project with the Chrome Web Store API enabled, the publisher ID and extension ID, and a ZIP with `manifest.json` at its root. See [the full prerequisite checklist](docs/publish.md#before-you-start).

After the [one-time setup](docs/oidc-setup.md) in Google Cloud and the repository settings, add this job to a workflow that runs when you push a release tag:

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

The ZIP comes from a `build` job without `id-token: write`, shown in full under [Usage](docs/publish.md#with-workload-identity-federation-recommended). Add `dry-run: true` to the last step to validate the package and read the store state before attempting an upload. A successful dry run verifies read access. The first upload verifies write access.

## Why this action

- **The credential is short-lived.** Three of the four actions [compared here](docs/comparison.md) require an OAuth refresh token, a long-lived secret that can publish every extension of the publisher. Here the Workload Identity provider issues a 30-minute token only to a tag run of your repository, in an environment that can require approval, and no reusable publishing credential is stored in GitHub.
- **The store API leaves the checks to you.** `publish` takes no version and submits whatever was uploaded last, and the store refuses uploads during a review. The action checks the state before uploading and again after submitting. See [What it does](docs/how-it-works.md#what-it-does).
- **Signing stays away from the token.** For items opted in to Verified CRX Uploads, a companion `sign` action signs the package in a separate job, so the signing key and the store token never meet.

Not affiliated with or endorsed by Google. Chrome Web Store is a trademark of Google LLC.

## Before you start

The extension must already exist in the Developer Dashboard, every release needs a higher `version`, and only one writer should upload to the item at a time. See the [full checklist](docs/publish.md#before-you-start).

## Usage

- <a id="with-workload-identity-federation-recommended"></a>[With Workload Identity Federation (recommended)](docs/publish.md#with-workload-identity-federation-recommended): the full build and publish workflow with a 30-minute token
- <a id="with-verified-crx-uploads-optional"></a>[With Verified CRX Uploads (optional)](docs/verified-crx.md): sign the package in its own job, then upload the CRX
- <a id="trying-it-first"></a>[Trying it first](docs/publish.md#trying-it-first): a dry run that reads the store and uploads nothing
- <a id="partial-rollout"></a>[Partial rollout](docs/partial-rollout.md): submit to a share of users, raise it later, `skip-review` and `block-on-warnings`
- <a id="with-an-oauth-refresh-token"></a>[With an OAuth refresh token](docs/refresh-token.md): keep an existing OAuth client, or use a service account key
- <a id="moving-from-plasmohqbpp"></a>[Moving from PlasmoHQ/bpp](docs/migrate-from-bpp.md): hand Chrome to this action and keep the other stores on bpp
- <a id="other-stores"></a>[Other stores](docs/publish.md#other-stores): the matching actions for Firefox, Edge and all three at once

## Inputs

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

## Outputs

| Output | Description |
| --- | --- |
| `result` | `submitted`, `uploaded` (when `publish` is `false`), `skipped` (this version was already in the store, or its rollout already reached `deploy-percentage`), `raised` (the rollout of the published version went up) or `dry-run` (a dry run that would upload or raise) |
| `state` | Store state of this version at the end, such as `PENDING_REVIEW`, `STAGED` or `PUBLISHED`. Empty when `result` is `uploaded`, or `dry-run` for an upload, or when the store reports no state after submitting |
| `version` | The version read from `manifest.json` in the ZIP, or in the ZIP inside the CRX, or with `rollout-only` the newest published version |

## What it does

It checks the package, reads the store state, uploads, waits for processing, submits, then reads the state again. It skips a version already in the store and stops before uploading when the store would refuse the package. See [every step and store state](docs/how-it-works.md#what-it-does).

## How it compares

A [comparison of five actions](docs/comparison.md) by store API, credentials, signed uploads and runtime packages.

## Setting up Workload Identity Federation

A one-time setup in Google Cloud and the repository settings. It lets only a release tag of your repository, in the `chrome-web-store` environment, get a 30-minute store token. Follow the [eight steps](docs/oidc-setup.md).

- <a id="repositories-without-environments"></a>[Repositories without environments](docs/oidc-setup.md#repositories-without-environments): for private repositories whose plan has none
- <a id="publishing-from-a-branch"></a>[Publishing from a branch](docs/oidc-setup.md#publishing-from-a-branch): for releases that do not use tags

## Trust and security

Credentials go only to `chromewebstore.googleapis.com` and `oauth2.googleapis.com`. They are masked before the first log line and never returned as outputs. The action has no runtime dependencies, and Node runs the TypeScript in `src/` as it is.

- <a id="every-request-the-action-makes"></a>[Every request the action makes](docs/trust-and-security.md#every-request-the-action-makes): each URL and when it is called
- <a id="what-it-does-not-do"></a>[What it does not do](docs/trust-and-security.md#what-it-does-not-do): credentials, files, processes and telemetry
- <a id="the-code"></a>[The code](docs/trust-and-security.md#the-code): every file and its role
- <a id="how-it-is-checked"></a>[How it is checked](docs/trust-and-security.md#how-it-is-checked): tests, CodeQL, Scorecard and immutable releases
- <a id="your-side"></a>[Your side](docs/trust-and-security.md#your-side): what the linked service account can reach

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## Limits

The API cannot create an item, change its visibility or lower a rollout. The action does not publish a staged version or cancel a pending review. See [all limits](docs/how-it-works.md#limits).

## FAQ

- <a id="do-i-need-google-cloud"></a>[Do I need Google Cloud?](docs/faq.md#do-i-need-google-cloud)
- <a id="does-it-store-a-secret"></a>[Does it store a secret?](docs/faq.md#does-it-store-a-secret)
- <a id="is-it-safe-to-re-run-a-release"></a>[Is it safe to re-run a release?](docs/faq.md#is-it-safe-to-re-run-a-release)
- <a id="can-i-try-it-without-publishing"></a>[Can I try it without publishing?](docs/faq.md#can-i-try-it-without-publishing)
- <a id="does-it-work-with-private-repositories-and-other-operating-systems"></a>[Does it work with private repositories and other operating systems?](docs/faq.md#does-it-work-with-private-repositories-and-other-operating-systems)
- <a id="can-i-use-verified-crx-uploads"></a>[Can I use Verified CRX Uploads?](docs/faq.md#can-i-use-verified-crx-uploads)
- <a id="is-it-made-by-google"></a>[Is it made by Google?](docs/faq.md#is-it-made-by-google)

## Development

The [release policy](RELEASING.md) describes release PR review, exact-commit CI
gating, immutable version tags and publication recovery.

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local mock of the store API. `CWS_API_BASE` and `CWS_TOKEN_ENDPOINT` point the action at that mock, and it refuses them unless they are loopback `http` addresses.

## License

[MIT](LICENSE)
