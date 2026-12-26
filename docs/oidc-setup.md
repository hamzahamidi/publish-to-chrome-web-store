# Setting up Workload Identity Federation

The one-time Google Cloud and GitHub setup that lets a release tag publish without a stored credential.

1. **Workload Identity Federation** lets an authorized GitHub Actions job exchange its GitHub OIDC token for a short-lived Google access token for the service account. The `auth` step uses `CWS_WIF_PROVIDER` to find the provider and `CWS_SERVICE_ACCOUNT` for the service account email.
2. **The service account** gets access to manage the publisher’s items when you link its email on the **Account** page of the Chrome Web Store Developer Dashboard (step 6).
3. **The publisher ID** identifies the Chrome Web Store publisher. Copy it from that same **Account** page into `publisher-id` in the [publish workflow](publish.md#with-workload-identity-federation-recommended). Use the extension’s own ID for `item-id` to select which extension to update.

You need the Google account that owns the Chrome Web Store publisher. The `gcloud` commands run in [Cloud Shell](https://shell.cloud.google.com) or anywhere `gcloud` is signed in. The `gh` commands need the [GitHub CLI](https://cli.github.com) signed in to an account with admin access to the repository. The resources below were created on a project with no billing account.

**1. Find the numeric IDs of your repository and its owner.** Numeric IDs keep working when the repository is renamed, and a different repository created later under the same name cannot use them.

```bash
gh api repos/OWNER/REPO --jq '"owner \(.owner.id), repository \(.id)"'
```

**2. Create a project and turn on the four APIs involved:** Chrome Web Store, IAM, IAM Service Account Credentials and Security Token Service.

```bash
PROJECT_ID=my-extension-publish
gcloud projects create "$PROJECT_ID"
gcloud config set project "$PROJECT_ID"
gcloud services enable chromewebstore.googleapis.com iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com
```

**3. Create the service account.** It gets no project roles. Its only power comes from being linked to the publisher in step 6.

```bash
gcloud iam service-accounts create cws-publisher --display-name="Chrome Web Store publisher"
```

**4. Create an identity pool and a GitHub provider.** The provider accepts a GitHub token only from a release tag beginning with `v` in your repository, by owner ID and repository ID, in a job that uses the `chrome-web-store` environment. Any other workflow, tag or branch in the repository is refused.

```bash
OWNER_ID=12345678
REPO_ID=987654321
gcloud iam workload-identity-pools create cws-publish --location=global --display-name="Chrome Web Store publishing"
gcloud iam workload-identity-pools providers create-oidc github \
  --location=global --workload-identity-pool=cws-publish \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository_id=assertion.repository_id,attribute.repository_owner_id=assertion.repository_owner_id,attribute.ref_type=assertion.ref_type" \
  --attribute-condition="assertion.repository_owner_id == '$OWNER_ID' && assertion.repository_id == '$REPO_ID' && assertion.ref_type == 'tag' && assertion.ref.startsWith('refs/tags/v') && assertion.environment == 'chrome-web-store'"
```

For an existing provider, update the same condition. Repository IDs, the release ref and the environment are separate checks, and each limits a different part of the trust relationship. The GitHub environment controls approval and deployment rules. The provider condition limits which GitHub token can reach Google Cloud.

```bash
gcloud iam workload-identity-pools providers update-oidc github \
  --location=global --workload-identity-pool=cws-publish \
  --attribute-condition="assertion.repository_owner_id == '$OWNER_ID' && assertion.repository_id == '$REPO_ID' && assertion.ref_type == 'tag' && assertion.ref.startsWith('refs/tags/v') && assertion.environment == 'chrome-web-store'"
```

**5. Let that repository act as the service account.** This grants `roles/iam.workloadIdentityUser` on the `cws-publisher` account only, not on the project, to tokens the pool accepted for your repository ID. The last two lines print the values for step 7.

```bash
PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
gcloud iam service-accounts add-iam-policy-binding "cws-publisher@$PROJECT_ID.iam.gserviceaccount.com" \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/cws-publish/attribute.repository_id/$REPO_ID"
echo "CWS_WIF_PROVIDER=projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/cws-publish/providers/github"
echo "CWS_SERVICE_ACCOUNT=cws-publisher@$PROJECT_ID.iam.gserviceaccount.com"
```

**6. Link the service account to the publisher.** In the Developer Dashboard, open Account and add the service account email in the service account section. A publisher can link one service account.

**7. Store the two printed values as repository variables.** They are identifiers, not secrets. In the web UI this is Settings, Secrets and variables, Actions, Variables.

```bash
gh variable set CWS_WIF_PROVIDER --repo OWNER/REPO --body "projects/..."
gh variable set CWS_SERVICE_ACCOUNT --repo OWNER/REPO --body "cws-publisher@..."
```

**8. Create the environment.** In the repository settings, add an environment named `chrome-web-store` with yourself as a required reviewer and a deployment rule that only allows your release tags, such as `v*`.

A tag ruleset that limits who can create release tags narrows it further.

## Repositories without environments

Environments on private repositories depend on your GitHub plan. Without one, drop `&& assertion.environment == 'chrome-web-store'` from the condition in step 4 and `environment: chrome-web-store` from the job. Keep the repository and release ref checks. Limit who can create release tags with a ruleset.

## Publishing from a branch

If you release from a branch instead of tags, keep an exact ref check and require a push event. For example, to release from `main` in the `chrome-web-store` environment, update the provider condition as follows:

```bash
gcloud iam workload-identity-pools providers update-oidc github \
  --location=global --workload-identity-pool=cws-publish \
  --attribute-condition="assertion.repository_owner_id == '$OWNER_ID' && assertion.repository_id == '$REPO_ID' && assertion.ref == 'refs/heads/main' && assertion.event_name == 'push' && assertion.environment == 'chrome-web-store'"
```

Use your release branch in place of `main`. Without the ref and event checks, every workflow in the repository could publish, including runs triggered by pull requests.
