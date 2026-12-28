# Publish to the Chrome Web Store

What the item needs first, the full build and publish workflow with a 30-minute token, and a dry run.

## Before you start

- The extension must already exist in the [Developer Dashboard](https://chrome.google.com/webstore/devconsole): uploading the first ZIP there creates the item and its ID. The API cannot create an item. Before the first publish, Google requires the Store listing and Privacy tabs to be filled out.
- Google requires 2-step verification on the account that owns the publisher.
- Every release needs a `version` in `manifest.json` higher than the published one. The action stops before uploading when it is not.
- The ZIP holds the contents of your extension folder, with `manifest.json` at its root, not the folder itself.
- One writer per item. The API submits whichever package was uploaded last and has no way to submit a specific one, so nothing else should upload to the same item while a run is going: not the dashboard, not another workflow. The action detects a competing upload, but only after the fact.

## With Workload Identity Federation (recommended)

```yaml
on:
  push:
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      # ... build your extension into dist/ ...
      - run: cd dist && zip -qr ../extension.zip .
      - uses: actions/upload-artifact@v7
        with:
          name: extension
          path: extension.zip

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

The build runs in its own job, so your build tools and their dependencies never run next to the store token. The publish job only downloads the ZIP, gets the token and runs this action. It waits for approval in the `chrome-web-store` environment, and the concurrency group keeps two releases from uploading at the same time.

When moving an existing release workflow from a refresh token to Workload Identity Federation, change only authentication. Keep the build job unchanged and publish the artifact it already produces. Upload that artifact with `actions/upload-artifact` in the build job, then use `actions/download-artifact` in the publish job, following the example above. See GitHub's [artifact documentation](https://docs.github.com/en/actions/tutorials/store-and-share-data).

The one-time Google Cloud setup is described in [Setting up Workload Identity Federation](oidc-setup.md). With the provider it creates, every run must come from a tag. A run from a branch fails in the `google-github-actions/auth` step, before this action starts, with "The given credential is rejected by the attribute condition".

[Stasher’s release workflow](https://github.com/taichikuji/Stasher/blob/f04d7e0321c673eae245a1f112a04bdbaf63540e/.github/workflows/release.yml#L47-L69) shows how a tagged release obtains a short-lived access token and passes it to the action.

## Trying it first

Add `dry-run: true` to the publish step of any setup in these guides (the `sign` action has no such input). The run reads the ZIP, or the ZIP inside the CRX, obtains the token, fetches the item status and prints what a real run would do. It sends nothing to the store except that status request. To start a dry run by hand, give the workflow a `workflow_dispatch` trigger and pick a tag under "Use workflow from".

The status request also accepts a read-only token, so a dry run proves that the credentials can read the item. Write access is first used by the upload, and the store checks a CRX signature only then.

## Other stores

This action publishes to the Chrome Web Store only, which also serves Brave, Opera and Vivaldi. Firefox Add-ons and Microsoft Edge Add-ons have their own APIs and credentials. [Publish to Firefox Add-ons](https://github.com/marketplace/actions/publish-to-firefox-add-ons) and [Publish to Edge Add-ons](https://github.com/marketplace/actions/publish-to-edge-add-ons) are built the same way: TypeScript run directly, no runtime dependencies, safe re-runs. For credential isolation, run each in its own job, with its own environment holding only that store's secret. [Publish to Extension Stores](https://github.com/marketplace/actions/publish-to-extension-stores) runs all three in one job when a shorter workflow matters more than keeping store credentials apart.

## Moving off API v1.1

Follow the [API v2 migration guide](https://hamidihamza.com/notes/migrate-chrome-web-store-api-v2-github-actions/). You can keep your existing OAuth credentials for the migration. See [Google's deprecation schedule](https://developer.chrome.com/docs/webstore/api/migration#deprecation_timeline).

## A real release

See the [Yoke workflow](https://github.com/hamzahamidi/yoke/blob/d01ee933811ef13496232e015fd4f9174a577f07/.github/workflows/publish-npm.yml) and its [Chrome Web Store job](https://github.com/hamzahamidi/yoke/actions/runs/49445134319/job/152209536627).
