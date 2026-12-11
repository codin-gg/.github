# `*`.codin.gg

Organization-wide community defaults, templates, and reusable workflows for **[codin.gg](https://github.com/codin-gg)** repositories.

## Reusable Workflows

Repositories across `codin-gg` consume shared pipelines from `.github/workflows/`:

- **`ci-node.yml`** — Runs `eslint|neostandard` formatting validation on `lts/*` and native `node --test` matrices on Node.js 22 - 26.
- **`cd-pages.yml`** — Builds (or passes through zero-build static assets) and deploys artifacts to GitHub Pages via `actions/upload-pages-artifact@v5` and `actions/deploy-pages@v5`.
- **`cd-worker.yml`** — Deploys zero-dependency Cloudflare Workers via `cloudflare/wrangler-action@v4` using inherited organization secrets.

### Caller Examples (`.github/workflows/cd.yml`)

```yaml
name: pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  pages:
    uses: codin-gg/.github/.github/workflows/cd-pages.yml@main
    with:
      artifact-path: _site # or `www`, `dist` depending on repo
```

```yaml
name: pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  pages:
    uses: codin-gg/.github/.github/workflows/cd-pages.yml@main
    with:
      build-command: ''
      artifact-path: .
```

```yaml
name: cd

on:
  push:
    branches: [main]
  pull_request:

jobs:
  verify:
    uses: codin-gg/.github/.github/workflows/ci-node.yml@main

  deploy:
    needs: verify
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: codin-gg/.github/.github/workflows/cd-worker.yml@main
    secrets: inherit
```