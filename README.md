# ci-sandbox

Test repository for the shared CI workflows in [baranakgull/.github](https://github.com/baranakgull/.github).
It holds the smallest possible Python project, so changes to the shared workflows can be tried here before other repositories use them.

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
