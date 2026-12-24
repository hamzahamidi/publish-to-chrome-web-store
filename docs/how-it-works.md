# How the Chrome action works

What each run checks and sends, how it decides, and its limits.

## What it does

1. Reads `manifest.json` from the ZIP, or from the ZIP inside the CRX, and checks the version, before any network call. A ZIP whose manifest sits in a subfolder is refused with a hint. A CRX passed as `zip` is pointed to `crx`, and a CRX2 or differential CRX is refused.
2. Fetches the item status and decides:

   | Store state | What the action does |
   | --- | --- |
   | This version is published and `deploy-percentage` is higher than its rollout | Raises the rollout and stops. `result` is `raised` |
   | This version is published, in review, approved or published to testers | Nothing. `result` is `skipped` and the step succeeds |
   | This version was rejected or its review was cancelled | Fails. Resubmit it from the dashboard or release a new version |
   | The published version is equal or higher | Fails without uploading, because the store only accepts a higher version |
   | Another version is in review | Fails without uploading, because the store refuses new packages during a review |
   | Another version is approved but not published | Fails and asks you to publish or cancel it in the dashboard |
   | Anything else | Continues |

   A taken down item or one with a policy warning gets a warning in the log, and the run continues.

3. Stops here on a dry run.
4. Waits first if an earlier upload is still processing. Then uploads the package, the ZIP or the CRX as is, stops if the store reports a different version for it, and checks the status every 10 seconds, up to 30 times, while the store processes it. A check that fails with a network error or HTTP 429, 500, 502, 503 or 504 counts as one of the 30, and three such failures in a row end the run. If processing takes longer, the run fails without submitting. The store may still finish the package as a draft, or the upload may fail, so check the dashboard before re-running.
5. Submits the version for review, unless `publish` is `false`, with `deploy-percentage`, `skip-review` and `block-on-warnings` when given. Warnings the store returns appear as warning annotations.
6. Reads the status once more. If a different version is now in review, another writer replaced the package before this run submitted it. The run fails to report that, but the other package is already submitted.

With `rollout-only`, the action only fetches the status and raises the rollout of the newest published version to `deploy-percentage`.

Store errors are reported with the HTTP status, the store's message and a hint for the common causes.

## Limits

What this action does not do:

- It does not publish a staged version or cancel a pending review. Do both in the dashboard.
- It refuses ZIP64 archives, and gives the upload request 10 minutes to finish.

What the Chrome Web Store imposes on any publishing tool:

- The API cannot create an item or change its visibility. After you change visibility in the dashboard, publish once by hand with the new visibility: until then the API cannot publish ([Google's note](https://developer.chrome.com/docs/webstore/using-api)).
- One service account per publisher, shared by all its extensions.
- Packages up to 2 GB.
- A rollout percentage can only be set for items with more than 10,000 seven-day active users, and only upward. The API has no call to lower it.
