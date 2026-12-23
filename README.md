# centminmod-mariadb-rpms-workflows

Public GitHub Actions CI for Centmin Mod's MariaDB backport RPMs. These are
stop-gap security and bug-fix builds of end-of-life MariaDB LTS series, starting with
**MariaDB 10.6** on AlmaLinux 8, 9 and 10, published as a signed YUM repo at
`https://mariadb-rpms.centminmod.com`.

The patches and build scripts live in the private repo
`centminmod/centminmod-mariadb-rpms`, which each job checks out read-only. This repo
holds only the workflows, so builds run on free public-repo minutes.

> Everything in this repo's logs and artifacts is public. Embargoed security fixes are
> never built here; they are built locally until disclosure.

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `mariadb-106.yml` | `repository_dispatch` `mariadb-106-build` (sent by the private repo on push/PR), or manual `workflow_dispatch` | Build, test, optionally publish, report |
| `lint.yml` | pull requests (forks too) and pushes to `main` | `actionlint`, which also runs shellcheck on `run:` blocks. No secrets |

`mariadb-106.yml` jobs:

```mermaid
flowchart LR
  S[setup<br/>validate ref, EL matrix] --> B[build<br/>almalinux:N container<br/>parity check]
  B --> T[test<br/>almalinux/N-init + Sysbox<br/>upgrade/downgrade, mtr]
  T --> P[publish<br/>manual + approval<br/>sign, createrepo_c, R2]
  T --> R[report<br/>PR artifact on the<br/>private repo's PR]
```

- **build**, one job per EL release: `install-build-deps.sh` and `build-rpms.sh` in
  `almalinux:<N>` on the runner's `/mnt` disk, then `check-package-set.sh` against the
  official MariaDB repo. Uploads `rpms-el<N>` and a summary.
- **test**: starts `dockerfiles/Dockerfile-test` (`almalinux/<N>-init`) under Sysbox with
  systemd. It installs the official 10.6.28, writes data, upgrades to the build,
  writes more data, backs up and restores with mariadb-backup, downgrades back with
  `distro-sync`, and checks the data each time. It then upgrades again and runs the
  mtr tests the patches touch; a skipped patch test fails the job unless the private
  repo's `mtr-skip-allow.txt` lists it. EL10 has no official baseline, so it gets a
  fresh install with the backup and restore.
- **publish** (only `workflow_dispatch` with `publish: true`, run from this repo's
  `main`, for a commit on the private repo's `main`): setup fails a publish run early if
  the commit is not on the private `main`. The job waits for the
  `mariadb-rpms-release` environment approval. It copies the published tree from R2,
  signs, stages and writes signed metadata in `almalinux:9`, then uploads with rclone
  in safe order (RPMs, hashed repodata, `repomd.xml` + `.asc`). Nothing is deleted.
  Only `PUBLISH_ELS` (EL8 and EL9) is published.
- **report** (dispatched PR builds only): posts the build and test summaries as a
  pull request artifact named "CI build and test" on the private repo's PR. PR
  artifacts are a GitHub public preview, so this job never fails the run.

Third-party actions are pinned to commit SHAs, and downloaded tools (Sysbox, rclone,
actionlint) are sha256-checked.

## Running it manually

```bash
gh workflow run mariadb-106.yml -f ref=main -f els='8 9 10'
gh workflow run mariadb-106.yml -f ref=main -f els='8 9' -f publish=true
```

`publish=true` needs every EL in `PUBLISH_ELS` in the same run. Build jobs time out
after 330 minutes. Measured build times (first three runs, December 2026):

| EL | Build job | Test job |
|---|---|---|
| 8 | 47–55 min | about 2 min |
| 9 | 53–80 min | about 1 min |
| 10 | 79–101 min | about 1 min |

The ELs build in parallel, so a whole run takes about as long as the EL10 build:
roughly 1h20m to 1h45m.

## Setup

### This repo: secret

| Name | Value |
|---|---|
| `MARIADB_RPMS_REPO_TOKEN` | Fine-grained PAT, resource owner `centminmod`, repository `centminmod-mariadb-rpms` only. Permissions: Contents read, Pull requests read and write (for the PR artifact). Its user needs the "Pull Request Artifacts" feature preview enabled |

### This repo: environment `mariadb-rpms-release`

Settings, then Environments. Add required reviewers, set deployment branches to
`main` only, and turn on "prevent self-review" if more than one person can approve.

| Kind | Name | Value |
|---|---|---|
| secret | `GPG_PRIVATE_KEY` | Armored secret key of the repo signing key (RSA-4096) |
| secret | `GPG_PASSPHRASE` | Its passphrase |
| secret | `R2_ACCESS_KEY_ID` | R2 API token, Object Read & Write, scoped to the bucket |
| secret | `R2_SECRET_ACCESS_KEY` | Same token |
| secret | `R2_ENDPOINT` | `https://<account-id>.r2.cloudflarestorage.com` |
| variable | `R2_BUCKET` | `centminmod-mariadb-rpms` |
| variable | `GPG_KEY_FPR` | Signing key fingerprint |

Signing and R2 secrets exist only on this environment, so build and test jobs never see them.

### This repo: Actions settings

- Workflow permissions: read repository contents (the workflows also declare
  `contents: read`).
- Fork pull request workflows: require approval for all external contributors.
  Forks can trigger only `lint.yml`, which has no secrets.

### Private repo: secret

| Name | Value |
|---|---|
| `WORKFLOWS_DISPATCH_TOKEN` | Fine-grained PAT, repository `centminmod-mariadb-rpms-workflows` only, Contents read and write (needed for `POST /repos/{owner}/{repo}/dispatches`). If GitHub answers 403, its `X-Accepted-GitHub-Permissions` header names the permission it wants |

## Security model

- Untrusted code never meets secrets. Fork PRs here run only `lint.yml`. The build
  jobs run only from `repository_dispatch`, which always uses the workflow file on
  `main`, or from `workflow_dispatch`, which needs write access to this repo.
- The requested ref is validated against a strict pattern before checkout. The PR URL
  must match the private repo's PR URL pattern before the report job uses it.
- Checkouts use `persist-credentials: false`, so later steps can't reuse the token.
- Publishing needs a manual run from `main` here, and the built commit must be on the
  private repo's `main`, checked with the GitHub compare API. So only reviewed,
  merged code can ship. It also needs an environment approval and a single
  concurrency group, and it refuses to overwrite a published file.

## Related

- Design, versioning, backport workflow and user install steps: `README.md` in the
  private repo.
- Centmin Mod: https://centminmod.com
