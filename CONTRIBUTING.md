# Contributing

## Development

The [release policy](RELEASING.md) describes release PR review, exact-commit CI
gating, immutable version tags and publication recovery.

Node.js 24 or later:

```bash
npm ci
npm run typecheck
npm test
```

The tests run the action against a local mock of the store API. `CWS_API_BASE` and `CWS_TOKEN_ENDPOINT` point the action at that mock, and it refuses them unless they are loopback `http` addresses.
