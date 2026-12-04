# Setup LPM

GitHub Action to configure the [LPM](https://lpm.dev) package registry for `npm install`. Supports OIDC (no secrets needed) and token-based authentication.

## Quick Start (OIDC — recommended)

No secrets to manage. Just link your GitHub account at [lpm.dev/dashboard/settings/security](https://lpm.dev/dashboard/settings/security).

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  - uses: lpm-dev/setup-lpm@v1
  - run: npm ci
```

## With Token (fallback)

For CI platforms without OIDC, or when you prefer static tokens:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  - uses: lpm-dev/setup-lpm@v1
    with:
      oidc: "false"
      token: ${{ secrets.LPM_TOKEN }}
  - run: npm ci
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `oidc` | Use OIDC for secret-free auth (requires `id-token: write`) | `"true"` |
| `token` | LPM auth token (fallback when OIDC is unavailable) | `""` |
| `cli-version` | LPM CLI version to install | `"latest"` |
| `registry` | Configure the LPM.dev registry for npm; `false` for a job that only uses `remote-cache` | `"true"` |
| `remote-cache` | `github` keeps `lpm run` task results in this repository's GitHub Actions cache | `""` |

## Cache `lpm run` tasks in the GitHub Actions cache

`remote-cache: github` keeps the results of cached `lpm run` tasks in this repository's [GitHub Actions cache](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), the storage `actions/cache` uses. It needs no account, token, or secret.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: lpm-dev/setup-lpm@v1
    with:
      registry: false
      remote-cache: github
  - run: lpm install
  - run: lpm run build
```

`registry: false` skips the LPM.dev registry setup for a job that doesn't install from it. Tasks need `cache: true` and `outputs` in `lpm.json`.

The runner gives the cache's credentials (`ACTIONS_RUNTIME_TOKEN`, `ACTIONS_RESULTS_URL`) only to JavaScript actions. This input passes them, and the job's `cache-mode`, on to the steps that follow, and sets `LPM_REMOTE_CACHE=1` and `LPM_REMOTE_CACHE_PROVIDER=github` for them.

Every step after this one can read the job's token. With it, a step can write any entry in the branch's GitHub Actions cache, including `actions/cache` entries that other jobs restore, not only LPM CLI's. LPM CLI doesn't pass the token to the tasks it runs. Sign LPM CLI's artifacts with `LPM_REMOTE_CACHE_SIGNATURE_KEY` from a secret, and in a job on the default branch that runs code you don't trust, leave the input off or set `cache-mode: read`.

See the [GitHub Actions cache guide](https://cli.lpm.dev/docs/guides/github-actions-cache) for limits, branch scopes, and signing.

## How OIDC Works

1. GitHub Actions generates a signed identity token (JWT)
2. The action exchanges this token with LPM for a 30-minute read-only install token
3. The token is written to `.npmrc` — `npm install` works immediately
4. No secrets are stored anywhere

If OIDC exchange fails, the action falls back to `${LPM_TOKEN}` environment variable.

**Prerequisite:** Your GitHub account must be linked to your LPM account at [Settings > Security](https://lpm.dev/dashboard/settings/security).

## Full CI + Publish Example

```yaml
name: CI + Publish
on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: lpm-dev/setup-lpm@v1
      - run: npm ci
      - run: npm test

  publish:
    needs: build
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: lpm-dev/setup-lpm@v1
      - run: npm ci
      - run: npx lpm publish
```

## License

MIT
