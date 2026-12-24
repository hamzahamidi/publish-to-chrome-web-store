# Trust and security of the Chrome action

Every request the action makes, what it never does, the code it runs and how it is checked.

## Every request the action makes

| When | Request |
| --- | --- |
| Refresh token flow only | `POST https://oauth2.googleapis.com/token` with the client ID, client secret and refresh token |
| Always | `GET https://chromewebstore.googleapis.com/v2/publishers/{publisher-id}/items/{item-id}:fetchStatus` |
| Unless skipped, refused, raised or a dry run | `POST https://chromewebstore.googleapis.com/upload/v2/publishers/{publisher-id}/items/{item-id}:upload` with the ZIP, or with the CRX plus the `X-Goog-Upload-Protocol: raw` and `X-Goog-Upload-File-Name` headers Google documents for it |
| While an earlier upload or this one is processing | `GET ...:fetchStatus` again, every 10 seconds, up to 30 times |
| After a successful upload, unless `publish` is `false` | `POST https://chromewebstore.googleapis.com/v2/publishers/{publisher-id}/items/{item-id}:publish` with `{"publishType": ...}`, plus `deployInfos`, `skipReview` and `blockOnWarnings` when their inputs are set |
| When `deploy-percentage` raises a published version, with a ZIP or CRX of that version or with `rollout-only`, unless a dry run | `POST https://chromewebstore.googleapis.com/v2/publishers/{publisher-id}/items/{item-id}:setPublishedDeployPercentage` with `{"deployPercentage": ...}` |
| After submitting | `GET ...:fetchStatus` once, to confirm which version is in review |

The hosts are fixed in the code. There is no input to change them, redirects are refused rather than followed, and the test settings described under [Development](../CONTRIBUTING.md#development) only accept loopback addresses. `publisher-id` and `item-id` are validated before they are placed in a URL.

## What it does not do

- It does not print credentials. `access-token`, `client-id`, `client-secret` and `refresh-token` are masked before the first log line, and a token minted from a refresh token is masked as soon as Google returns it, also before the first log line.
- It does not return credentials. The outputs are `result`, `state` and `version`.
- It writes no file other than its step outputs, starts no process and sends no telemetry.
- It has no runtime dependencies. TypeScript and `@types/node` are development dependencies that type-check the code in CI; the runner never installs them.

## The code

| File | Lines | Role |
| --- | --- | --- |
| [`src/main.ts`](../src/main.ts) | ~160 | Reads and validates inputs, masks secrets, sets outputs |
| [`src/store.ts`](../src/store.ts) | ~400 | The store calls, their response types and the state decisions |
| [`src/zip.ts`](../src/zip.ts) | ~130 | Reads `manifest.json` from the ZIP, with checksum verification |
| [`src/token.ts`](../src/token.ts) | ~50 | Refresh token exchange |
| [`src/runner.ts`](../src/runner.ts) | ~50 | GitHub Actions inputs, outputs, masking and annotations |
| [`src/errors.ts`](../src/errors.ts) | ~20 | The error type for failures shown as an error annotation, and network error wording |
| [`src/crx.ts`](../src/crx.ts) | ~30 | Finds the ZIP inside a CRX3, refusing CRX2 and damaged headers |
| [`src/sign.ts`](../src/sign.ts), [`sign/main.ts`](../sign/main.ts) | ~50, ~50 | The `sign` action: CRX3 signing with one RSA proof |

## How it is checked

- Every pull request type-checks the code and runs the tests on Linux, Windows and macOS with a coverage floor of 95% of lines. The tests start the action's entry point against a mock store on all three, and two separate jobs run the action from `action.yml`: one uploads a ZIP, the other signs a CRX with `sign/action.yml` and uploads it. See [ci.yml](../.github/workflows/ci.yml).
- [OpenSSF Scorecard](../.github/workflows/scorecard.yml) checks the repository's security practices on every push to `main` and weekly, and publishes the result.
- [CodeQL](../.github/workflows/codeql.yml) scans the JavaScript and the workflows on every pull request, every push to `main` and weekly. Dependabot keeps the workflow actions current.
- [Release PRs](../RELEASING.md) expose the proposed version and changelog for maintainer review. The release job waits for tests and CodeQL on the release merge. Release Please manages tags, release notes and release labels.
- Releases are immutable: once `v1.0.0` is published, its tag and contents cannot change. `v1` points at the newest `1.x` release. [The workflow that moves it](../.github/workflows/major-tag.yml) always points `v1` at the highest `1.x.y` release, refuses one that is not immutable, and runs one release at a time. If your organization requires full commit SHAs, pin the commit of a release.

## Your side

The linked service account can manage every item of the publisher. Bind only repositories you control, and keep the environment in the provider condition.

Report a vulnerability as described in [SECURITY.md](../SECURITY.md).
