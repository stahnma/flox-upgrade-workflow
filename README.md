# flox-upgrade-workflow

Reusable GitHub Actions workflow that runs `flox upgrade` on a schedule,
verifies the upgraded environment, and opens a PR when `.flox/` changes.

## Usage

Add `.github/workflows/flox_upgrade.yml` to your repo:

```yaml
name: Flox Upgrade
on:
  schedule:
    - cron: '0 14 * * 1'  # Mondays 14:00 UTC
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  upgrade:
    uses: stahnma/flox-upgrade-workflow/.github/workflows/flox-upgrade.yml@v1
    with:
      test-command: make test
    secrets: inherit
```

Then, in the calling repo:

1. Add a `FLOXHUB_TOKEN` repository secret. Set it from a real terminal
   (`gh secret set FLOXHUB_TOKEN`) or the web UI; piping an empty stdin
   silently stores a blank secret.
2. Enable **Settings → Actions → General → Workflow permissions → Allow
   GitHub Actions to create and approve pull requests**. Without it the PR
   step fails with `GitHub Actions is not permitted to create or approve
   pull requests`. Or via the API:

   ```sh
   gh api -X PUT repos/OWNER/REPO/actions/permissions/workflow \
     -f default_workflow_permissions=read \
     -F can_approve_pull_request_reviews=true
   ```

## Inputs

| Input | Default | Description |
|---|---|---|
| `test-command` | `make test` | Run inside `flox activate` before opening the PR. Empty string skips it. |
| `base-branch` | `main` | Branch the PR targets. |
| `branch` | `chore/flox-upgrade` | Branch the upgrade is pushed to. |

## Secrets

| Secret | Description |
|---|---|
| `FLOXHUB_TOKEN` | Required. `flox upgrade` needs FloxHub auth to resolve packages. |

## Notes

- PRs opened with `GITHUB_TOKEN` don't trigger other workflows, so the
  verification step is the only CI the upgrade gets before the PR opens.
- `v1` is a moving tag; pin to a commit SHA if you want changes to roll out
  only when you choose.
