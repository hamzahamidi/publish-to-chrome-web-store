# Use an OAuth refresh token or a service account key

The two long-lived credentials the action also accepts.

```yaml
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          client-id: ${{ secrets.CWS_CLIENT_ID }}
          client-secret: ${{ secrets.CWS_CLIENT_SECRET }}
          refresh-token: ${{ secrets.CWS_REFRESH_TOKEN }}
          publisher-id: your-publisher-id
          item-id: abcdefghijklmnopabcdefghijklmnop
          zip: extension.zip
```

Google's guide [Use the Chrome Web Store API](https://developer.chrome.com/docs/webstore/using-api) shows how to create the OAuth client and obtain a refresh token. Refresh tokens of an OAuth app whose consent screen is in Testing status expire after 7 days. The action says so when Google refuses the token.

A service account key also works. Grant the service account `roles/iam.serviceAccountTokenCreator` on itself, then pass the key to `google-github-actions/auth` as `credentials_json` in place of `workload_identity_provider`, keeping `service_account`, `token_format` and `access_token_scopes`. A key is a long-lived secret, so prefer federation.
