# Partial rollout and review options

Submit a version to a share of users, raise it later, skip the review or stop on warnings.

Google lets the API set a rollout percentage only for items with more than 10,000 seven-day active users, and the percentage can only go up. For a smaller item the store refuses the request, and the action shows Google's message with that rule.

To submit a version to 10% of users, add the input to the publish step:

```yaml
- uses: hamzahamidi/publish-to-chrome-web-store@v1
  with:
    access-token: ${{ steps.auth.outputs.access_token }}
    publisher-id: your-publisher-id
    item-id: your-32-letter-extension-id
    zip: extension.zip
    deploy-percentage: 10
```

To raise the published version to 50% later, run the step again with the ZIP of that version and `deploy-percentage: 50`. The action sees the version is published and raises it instead of skipping it. Without a package, set `rollout-only: true` and leave out `zip` and `crx`: the action reads which version is published and raises it.

```yaml
- uses: hamzahamidi/publish-to-chrome-web-store@v1
  with:
    access-token: ${{ steps.auth.outputs.access_token }}
    publisher-id: your-publisher-id
    item-id: your-32-letter-extension-id
    rollout-only: true
    deploy-percentage: 50
```

`rollout-only` is a separate input so that an empty `zip`, such as a mistyped step output, fails the run instead of turning a release into a rollout change. When the store already reports the percentage or more, nothing is sent and `result` is `skipped`, so a re-run is safe. `dry-run: true` reports the change without sending it.

`skip-review: true` asks the store to publish without review. The store refuses the submission when the change needs review, and the run fails with the package left as a draft, so drop the input for such a release. `block-on-warnings: true` makes the store refuse the submission when it has warnings, and the action shows the warnings the store returns.

`deploy-percentage`, `skip-review` and `block-on-warnings` only apply when the store publishes, so the action refuses them with `publish: false`.
