# Verified CRX Uploads

Sign the package with your own RSA key in a separate job, so a leaked store token alone cannot publish.

[Verified CRX Uploads](https://developer.chrome.com/docs/webstore/update#opt-in-to-verified-crx-uploads) make the store accept only packages signed with your own RSA key, so a leaked store token alone cannot publish. It is per item and optional; without it, keep using `zip`.

The `crx` upload sends the headers Google documents, and `sign` matches Chrome's packer byte for byte for the same ZIP. After opting in, the dashboard still accepts a manual upload of the same CRX.

1. Create the key pair and register the public half. Google's page shows `openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out privatekey.pem` and `openssl rsa -in privatekey.pem -pubout`. On the item's Package tab, click Opt In under Verified CRX Uploads and paste the public key.
2. Create an environment named `crx-signing` with a deployment rule that only allows your release tags, and a required reviewer where your plan allows one. Store the whole unencrypted `privatekey.pem`, BEGIN and END lines included, as its environment secret: `gh secret set CRX_PRIVATE_KEY --env crx-signing --repo OWNER/REPO < privatekey.pem`. Use an environment secret rather than a repository secret, because anyone with write access can read repository secrets from any branch. Keep it out of `chrome-web-store`: the provider condition only issues the store token to that environment, so a job in `crx-signing` can never get it.
3. Decide on a backup. GitHub never shows a secret again. If the key is lost, no update can be uploaded until Chrome Web Store support registers a new one, which Google says can take up to one week, so keep one copy in a password manager unless you accept that wait. Delete any other copies.
4. Sign in its own job, then upload the CRX:

```yaml
  sign:
    needs: build
    runs-on: ubuntu-latest
    environment: crx-signing
    permissions: {}
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension
      - id: sign
        uses: hamzahamidi/publish-to-chrome-web-store/sign@v1
        with:
          zip: extension.zip
          private-key: ${{ secrets.CRX_PRIVATE_KEY }}
      - uses: actions/upload-artifact@v7
        with:
          name: extension-crx
          path: ${{ steps.sign.outputs.crx }}
```

In the publish job of the [publish workflow](publish.md#with-workload-identity-federation-recommended), change `needs: build` to `needs: sign`, download `extension-crx` instead of `extension`, and pass `crx` instead of `zip`:

```yaml
  publish:
    needs: sign
    # runs-on, environment, permissions and concurrency as in the publish workflow
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: extension-crx
      # the auth step as in the publish workflow
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          access-token: ${{ steps.auth.outputs.access_token }}
          publisher-id: your-publisher-id
          item-id: abcdefghijklmnopabcdefghijklmnop
          crx: extension.crx
```

`sign` accepts an unencrypted PKCS#8 or PKCS#1 PEM. Export a passphrase-protected key first with `openssl pkey -in encrypted.pem -out privatekey.pem`. It writes a CRX3 with one RSA proof, the format Chrome's `--pack-extension` writes, and a CI job compares the two byte for byte on every change. It never uploads anything.
