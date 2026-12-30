# ci-toolkit

[![Self-test](https://github.com/youssefammardev/ci-toolkit/actions/workflows/self-test.yml/badge.svg)](https://github.com/youssefammardev/ci-toolkit/actions/workflows/self-test.yml)

Reusable GitHub Actions workflows for Python and Docker projects. Instead of copying the same CI steps into every repository, each project calls these workflows with a few lines of YAML and gets the same quality gates everywhere.

## Available workflows

| Workflow | What it does |
|---|---|
| [`python-lint.yml`](.github/workflows/python-lint.yml) | Lints Python code with [ruff](https://docs.astral.sh/ruff/) |
| [`python-test.yml`](.github/workflows/python-test.yml) | Runs tests with [pytest](https://docs.pytest.org/) and uploads a JUnit XML report |

More workflows are on the way, see the [roadmap](#roadmap).

## Usage

Call a workflow from a job in your own repository with `uses:`:

```yaml
# .github/workflows/ci.yml in your project
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  lint:
    uses: youssefammardev/ci-toolkit/.github/workflows/python-lint.yml@main
    with:
      src-dir: src
```

All inputs are optional. Without `with:`, the defaults below are used.

> **Note:** There is no tagged release yet, so the example points to `main`. Once `v1.0.0` is released, pin to `@v1` instead.

## Inputs

### python-lint

| Input | Type | Default | Description |
|---|---|---|---|
| `python-version` | string | `"3.12"` | Python version used to run ruff |
| `ruff-version` | string | `"0.17.6"` | ruff version to install. Pinned so a new ruff release cannot break CI unexpectedly. |
| `src-dir` | string | `"."` | Directory to lint, relative to the repository root |

### python-test

| Input | Type | Default | Description |
|---|---|---|---|
| `python-version` | string | `"3.12"` | Python version used to run pytest |
| `working-directory` | string | `"."` | Directory to run pytest in, relative to the repository root. A `requirements.txt` in this directory is installed automatically. |

The JUnit report is uploaded as the artifact `pytest-report`, also when tests fail.

## Security

- Workflows request only `contents: read` for the `GITHUB_TOKEN`. A lint job never needs write access.
- Inputs are passed to shell commands through environment variables, never interpolated directly, to prevent script injection.
- Workflow files are checked with [actionlint](https://github.com/rhysd/actionlint) on every push and PR.
- More hardening (SHA-pinned actions, zizmor) is planned, see the roadmap.

## How it is tested

Every push to `main` and every pull request runs [`self-test.yml`](.github/workflows/self-test.yml). It calls the workflows in this repository against small sample projects in [`tests/fixtures/`](tests/fixtures/), so a broken workflow fails here before any other project uses it.

The same run also lints all workflow files with [actionlint](https://github.com/rhysd/actionlint) (version `1.7.12`). To run the same check locally:

```bash
actionlint
```

## Repository layout

```
.github/workflows/
├── python-lint.yml      # reusable workflow (on: workflow_call)
├── python-test.yml      # reusable workflow (on: workflow_call)
└── self-test.yml        # runs the reusable workflows on every push and PR
tests/fixtures/
└── python-sample/       # minimal Python project used by the self-test
```

## Roadmap

- [x] `python-lint`: ruff
- [x] `python-test`: pytest with JUnit report
- [ ] `docker-build`: build images with layer caching
- [ ] `security-scan`: dependency and container scanning
- [ ] Hardening: pin actions to commit SHAs, run actionlint and zizmor in CI
- [ ] First release `v1.0.0` with a moving `v1` tag
