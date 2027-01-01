# github-actions

Reusable GitHub Actions workflows for my repos.

| Workflow | What it does |
| --- | --- |
| [`ci-node.yml`](.github/workflows/ci-node.yml) | pnpm install, then lint, format check, typecheck and tests |
| [`release-node.yml`](.github/workflows/release-node.yml) | release-please, then build and publish to npm with pnpm |
| [`release-python.yml`](.github/workflows/release-python.yml) | release-please for a uv project, keeps `uv.lock` in step, optional PyPI publish |

Both release workflows follow the same flow: Conventional Commits land on `main`, release-please keeps a release PR open, and merging that PR tags the release and creates the GitHub release.

## CI (Node)

```yaml
permissions:
  contents: read

jobs:
  ci:
    uses: sonalip9/github-actions/.github/workflows/ci-node.yml@v1
```

The caller must use pnpm as its package manager, with the version pinned in `packageManager` in `package.json` (for example `pnpm@12.31.0`) and a committed `pnpm-lock.yaml`.

The workflow runs these `package.json` scripts, in this order:

| Script | Expected to |
| --- | --- |
| `lint` | Lint the code |
| `format:check` | Check formatting without writing |
| `typecheck` | Type-check without emitting |
| `test` | Run the tests once, without watching |

| Input | Default | Notes |
| --- | --- | --- |
| `node-version` | `24` | Ignored when `node-version-file` is set |
| `node-version-file` | | e.g. `.nvmrc` |

## Release: Node (pnpm)

```yaml
permissions:
  contents: write
  pull-requests: write
  id-token: write

jobs:
  release:
    uses: sonalip9/github-actions/.github/workflows/release-node.yml@main
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

| Input | Default | Notes |
| --- | --- | --- |
| `config-file` | `release-please-config.json` | |
| `manifest-file` | `.release-please-manifest.json` | |
| `target-branch` | default branch | |
| `node-version` | `24` | Ignored when `node-version-file` is set |
| `node-version-file` | | e.g. `.nvmrc` |
| `auto-merge` | `false` | Merges the release PR once required checks pass. See below |
| `app-client-id` | | GitHub App to act as, with `APP_PRIVATE_KEY` |
| `publish` | `true` | |
| `build-command` | `pnpm -r --if-present build` | |
| `publish-command` | `pnpm -r publish --access public --no-git-checks` | Single package: `pnpm publish --access public --no-git-checks` |
| `provenance` | `true` | |

`pnpm -r publish` skips versions already on npm, so only bumped packages go out.

With `auto-merge: true`, every releasable merge to `main` publishes with no further review. The repository needs:

- a GitHub App installed on the repository with read and write access to contents, issues and pull requests, passed as `app-client-id` and the `APP_PRIVATE_KEY` secret (or a `RELEASE_TOKEN` PAT),
- **Allow auto-merge** turned on,
- a ruleset or branch protection on `main` that requires the CI check.

## Python (uv)

```yaml
permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    uses: sonalip9/github-actions/.github/workflows/release-python.yml@main
```

| Input | Default | Notes |
| --- | --- | --- |
| `config-file` | `release-please-config.json` | |
| `manifest-file` | `.release-please-manifest.json` | |
| `target-branch` | default branch | |
| `uv-version` | latest or project pin | |
| `python-version` | project's | |
| `refresh-lock` | `true` | release-please does not bump the project's own version in `uv.lock`, so this runs `uv lock` on the release PR and commits it |
| `lock-directory` | `.` | |
| `publish` | `false` | Publishes with `PYPI_TOKEN` |
| `build-command` | `uv build` | |
| `publish-command` | `uv publish` | |

**PyPI trusted publishing does not work from inside a reusable workflow** ([PyPI docs](https://docs.pypi.org/trusted-publishers/troubleshooting/)). To use it, keep `publish: false` and publish in a job of the caller, gated on `needs.release.outputs.releases_created == 'true'`. See [`examples/python-uv`](examples/python-uv).

## Secrets

Pass secrets by name. `secrets: inherit` is documented for callers in the same organization or enterprise, so explicit is the safe choice for a personal account.

| Secret | Used by | Notes |
| --- | --- | --- |
| `NPM_TOKEN` | Node | npm automation token |
| `PYPI_TOKEN` | Python | Only when `publish: true` |
| `APP_PRIVATE_KEY` | Node | Optional. With `app-client-id`, used instead of `RELEASE_TOKEN` |
| `RELEASE_TOKEN` | both | Optional. Pushes made with the default `GITHUB_TOKEN` don't start other workflows, so CI won't run on the release PR. Pass a fine-grained PAT or app token if it should. |

npm trusted publishing checks the **caller's** workflow filename, and needs `id-token: write` in both workflows, npm CLI 11.5.1+ and Node 22.14+ ([npm docs](https://docs.npmjs.com/trusted-publishers)). Not yet tested here with `pnpm publish`.

## Outputs

Both workflows expose `releases_created`, `paths_released`, `prs_created`, `pr` and `tag_name` (root package only). If a rerun finds the tag already exists, `releases_created` is `false`, so a failed publish won't retry on its own: rerun the publish job.

## First run checklist

- Set the manifest versions to what's on npm or PyPI now, or the first release PR pulls in the whole history.
- Pin callers to a tag or commit SHA instead of `@main` once this repo has releases.

## Examples

- [`examples/pnpm-monorepo`](examples/pnpm-monorepo)
- [`examples/single-package`](examples/single-package)
- [`examples/python-uv`](examples/python-uv)
