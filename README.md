# ci-sandbox

Test repository for the shared CI workflows in [baranakgull/.github](https://github.com/baranakgull/.github).
It holds the smallest possible Python project, so changes to the shared workflows can be tried here before other repositories use them.

## Start a new project from this template

1. On GitHub, click **Use this template → Create a new repository**.
2. Replace `app/` and `tests/` with your code. For a Node project, point `.github/workflows/ci.yml` at `node-ci.yml` instead of `python-ci.yml` and change the Dependabot ecosystem to `npm`.
3. Add the `main-koruma` branch ruleset (templates do not copy rulesets): no deletion, no force push, pull request required, the `ci / Tests`, `ci / Lint` and `ci / Security` checks required, signed commits required.

## What is here

| Path | Purpose |
| --- | --- |
| `app/calc.py` | A one-function module (`add`) for the test and lint jobs to run on. |
| `tests/test_calc.py` | A pytest test for `add`. |
| `.github/workflows/ci.yml` | Calls the shared `python-ci.yml`, pinned to a commit SHA. |
| `.github/dependabot.yml` | Weekly updates for Python packages and GitHub Actions. |

## Checks

The shared workflow runs three jobs, and all three must pass before a pull request can merge into `main`:

- **ci / Tests**: `uv sync --locked`, then `pytest`.
- **ci / Lint**: Ruff with the error-only rule set.
- **ci / Security**: Gitleaks (secrets), `pip-audit` (dependency vulnerabilities) and Bandit on `app/`.

## Branch rules

`main` is protected: no deletion, no force push, changes only through a pull request, the three checks above must be green, and every commit must be signed.

## Run locally

```bash
uv sync
uv run pytest
```
