# ci-sandbox

[![CI](https://github.com/baranakgull/ci-sandbox/actions/workflows/ci.yml/badge.svg)](https://github.com/baranakgull/ci-sandbox/actions/workflows/ci.yml)
[![Coverage](https://raw.githubusercontent.com/baranakgull/ci-sandbox/python-coverage-comment-action-data/badge.svg)](https://github.com/baranakgull/ci-sandbox/tree/python-coverage-comment-action-data)
[![Release](https://img.shields.io/github/v/release/baranakgull/ci-sandbox)](https://github.com/baranakgull/ci-sandbox/releases)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/baranakgull/ci-sandbox/badge)](https://scorecard.dev/viewer/?uri=github.com/baranakgull/ci-sandbox)

Test repository for the shared CI workflows in [baranakgull/.github](https://github.com/baranakgull/.github).
It holds the smallest possible Python project, so changes to the shared workflows can be tried here before other repositories use them.

## Start a new project from this template

1. On GitHub, click **Use this template → Create a new repository**.
2. Replace `app/` and `tests/` with your code. For a Node project, point `.github/workflows/ci.yml` at `node-ci.yml` instead of `python-ci.yml` and change the Dependabot ecosystem to `npm`.
3. Nothing else to do: within an hour the `repo-koruma` job in [baranakgull/.github](https://github.com/baranakgull/.github) adds the `main-koruma` ruleset, turns on the security features, and opens a pull request for any missing CI, Dependabot or Scorecard file.

## What is here

| Path | Purpose |
| --- | --- |
| `app/calc.py` | A one-function module (`add`) for the test and lint jobs to run on. |
| `tests/test_calc.py` | A pytest test for `add`. |
| `.github/workflows/ci.yml` | Calls the shared `python-ci.yml`, pinned to a commit SHA. |
| `.github/dependabot.yml` | Weekly updates for Python packages and GitHub Actions, each release at least 7 days old. |
| `.github/workflows/scorecard.yml` | OpenSSF Scorecard: rates the repository's security practices and publishes the badge. |
| `.github/workflows/coverage.yml` | Measures test coverage, comments it on pull requests and updates the coverage badge. |
| `.github/workflows/release.yml` | release-please: keeps a release pull request with `CHANGELOG.md`; when it merges, builds the package, attests its provenance and attaches it to the GitHub release. |
| `release-please-config.json`, `.release-please-manifest.json`, `version.txt` | Release settings and the current version. |

## Checks

The shared workflow runs three jobs, and all three must pass before a pull request can merge into `main`:

- **ci / Tests**: `uv sync --locked`, then `pytest`.
- **ci / Lint**: Ruff with the error-only rule set.
- **ci / Security**: Gitleaks (secrets), `pip-audit` (dependency vulnerabilities), Bandit on `app/`, Semgrep (SQL injection, command injection, XSS and similar), zizmor (workflow security) and, on pull requests, Dependency Review.

## Releases

Commit titles decide the next version: `fix:` raises the patch number, `feat:` the minor number, and `feat!:` or a `BREAKING CHANGE:` footer the major number. Other types (`docs:`, `ci:`, `test:` ...) do not start a release.

1. After each push to `main`, release-please opens or updates a pull request named `chore(main): release X.Y.Z`.
2. Merge it when you want to release. That creates the `vX.Y.Z` tag and the GitHub release.
3. The **Build and attest** job then builds the wheel and source archive, signs their build provenance and attaches them to the release.

Check a downloaded file with:

```bash
gh attestation verify ci_sandbox-X.Y.Z-py3-none-any.whl --repo baranakgull/ci-sandbox
```

The release pull request is opened with the workflow token, so CI does not run on it; merge it as an administrator. It only changes `CHANGELOG.md`, `version.txt` and the manifest.

## Branch rules

`main` is protected: no deletion, no force push, changes only through a pull request, the three checks above must be green, and every commit must be signed.

## Run locally

```bash
uv sync
uv run pytest
```
