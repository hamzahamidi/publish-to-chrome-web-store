# Chrome Web Store action documentation

Guides for [publish-to-chrome-web-store](../README.md), a GitHub Action that publishes extension updates through the Chrome Web Store API v2.

- [Publish to the Chrome Web Store](publish.md): what the item needs first, the full build and publish workflow with a 30-minute token, and a dry run.
- [Setting up Workload Identity Federation](oidc-setup.md): the one-time Google Cloud and GitHub setup that lets a release tag publish without a stored credential.
- [Verified CRX Uploads](verified-crx.md): sign the package with your own RSA key in a separate job, so a leaked store token alone cannot publish.
- [Partial rollout and review options](partial-rollout.md): submit a version to a share of users, raise it later, skip the review or stop on warnings.
- [Use an OAuth refresh token or a service account key](refresh-token.md): the two long-lived credentials the action also accepts.
- [Moving from PlasmoHQ/bpp](migrate-from-bpp.md): move Chrome off API v1.1 and keep Firefox and Edge on bpp.
- [How the Chrome action works](how-it-works.md): what each run checks and sends, how it decides, and its limits.
- [Trust and security of the Chrome action](trust-and-security.md): every request the action makes, what it never does, the code it runs and how it is checked.
- [How the Chrome action compares](comparison.md): store API version, credentials, signed uploads and runtime packages of five publishing actions.
- [Chrome Web Store publishing FAQ](faq.md): short answers about Google Cloud, stored secrets, re-runs, dry runs and signed uploads.

Inputs and outputs are listed in the [README](../README.md#inputs). The same pages are on the [documentation site](https://hamidihamza.com/extension-publishing/chrome/).
