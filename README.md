# ProAppStore shared workflows

Reusable GitHub Actions workflows called by ProAppStore app repositories.

This repository is public so that both public and private app repositories can call it, and an app can change
visibility without editing its workflow. It holds workflow files only: no application code, secrets or internal
documentation.

| Workflow | Purpose | Tag |
|---|---|---|
| `app-deploy.yml` | Build, check and deploy an app | `app-deploy-v1` |

```yaml
jobs:
  deploy:
    uses: proappstore-online/workflows/.github/workflows/app-deploy.yml@app-deploy-v1
    secrets: inherit
```

Do not edit workflows here. They are developed and tested in the ProAppStore platform repository, then released to
this one. `app-deploy-v1` moves to each compatible release; `app-deploy-v1.N` tags never move.
