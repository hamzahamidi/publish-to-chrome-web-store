# Moving from PlasmoHQ/bpp

Move Chrome off API v1.1 and keep Firefox and Edge on bpp.

[Browser Platform Publisher v3.8.0](https://github.com/PlasmoHQ/bpp/blob/v3.8.0/index.js#L71) uses API v1.1 for Chrome. Firefox and Edge can stay on bpp:

1. Remove Chrome from the keys passed to bpp. bpp also takes a Chrome package from a `zip` or `file` path inside the keys, or from a shared `zip` or `artifact` input, so dropping `chrome-file` alone is not enough.
2. Pass the Chrome OAuth client ID, client secret and refresh token from the keys to this action. Both APIs use the `chromewebstore` scope, so the existing refresh token works.
3. Add the publisher ID, which API v2 requires.

```yaml
      - id: keys
        env:
          BPP_KEYS: ${{ secrets.BPP_KEYS }}
        run: |
          # Values taken out of a JSON secret are not masked by GitHub.
          for field in clientId clientSecret refreshToken; do
            value=$(jq -er ".chrome.$field" <<< "$BPP_KEYS")
            echo "::add-mask::$value"
            echo "$field=$value" >> "$GITHUB_OUTPUT"
          done
          others=$(jq -c 'del(.chrome)' <<< "$BPP_KEYS")
          echo "::add-mask::$others"
          echo "others=$others" >> "$GITHUB_OUTPUT"
      - uses: PlasmoHQ/bpp@v3.8.0
        with:
          keys: ${{ steps.keys.outputs.others }}
          firefox-file: firefox.zip
      - uses: hamzahamidi/publish-to-chrome-web-store@v1
        with:
          client-id: ${{ steps.keys.outputs.clientId }}
          client-secret: ${{ steps.keys.outputs.clientSecret }}
          refresh-token: ${{ steps.keys.outputs.refreshToken }}
          publisher-id: ${{ vars.CWS_PUBLISHER_ID }}
          item-id: abcdefghijklmnopabcdefghijklmnop
          zip: chrome.zip
```
