# Chrome Web Store publishing FAQ

Short answers about Google Cloud, stored secrets, re-runs, dry runs and signed uploads.

## Do I need Google Cloud?

Yes, a Google Cloud project, whichever credential you use. Google only issues Chrome Web Store API tokens to an OAuth client or a service account, and both belong to a project with the Chrome Web Store API enabled. The project runs nothing: it only holds that identity. The [setup](oidc-setup.md) in this documentation was created on a project with no billing account.

The refresh token route skips the service account and Workload Identity Federation, but still needs an OAuth client in a project, and it puts a long-lived secret in your repository.

## Does it store a secret?

Not with Workload Identity Federation. Each run exchanges GitHub's OIDC token for an access token that lasts 30 minutes. The only values stored in the repository are two identifiers. If you opt in to Verified CRX Uploads, the RSA signing key is also stored, as an environment secret that only the `sign` job reads; on its own it cannot publish.

## Is it safe to re-run a release?

Yes, when only one writer uploads to the item. A version already published or in review is skipped, and a version the store would refuse stops the run before anything is uploaded.

## Can I try it without publishing?

Yes. `dry-run: true` reads the ZIP, obtains the token and fetches the item status, then stops.

## Does it work with private repositories and other operating systems?

Yes. Private repositories work; only the approval environment depends on your GitHub plan. The tests run the action on Linux, Windows and macOS runners.

## Can I use Verified CRX Uploads?

Yes, optionally. Opt the item in on its Package tab, sign with the `sign` action in its own environment, and pass the CRX through `crx`. See [With Verified CRX Uploads](verified-crx.md).

## Is it made by Google?

No. It is an independent open source project and calls Google's public API.
