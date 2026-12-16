# Security policy · CI sandbox

The supported branch is `main`. This repository tests shared workflows. Reports are welcome for unexpected workflow permissions, exposure of real credentials, unsafe handling of untrusted input, or publication of private build artifacts.

## Report privately

[Open a private report for this sandbox](https://github.com/baranakgull/ci-sandbox/security/advisories/new). If that form is unavailable, use the [account reporting form](https://github.com/baranakgull/.github/security/advisories/new). For a defect in a shared workflow, identify the workflow and its pinned revision.

Include the commit, the expected permission boundary and the observed impact. Refer to a run or file by its location. Do not paste logs, tokens, or sensitive artifacts. A deliberately inert test fixture is expected. If you suspect a real credential is exposed, stop and report its location without using it.

Work only in an isolated copy with synthetic data. Do not trigger deployments, publish packages or incur charges on someone else's account. The [account policy](https://github.com/baranakgull/.github/blob/main/SECURITY.md) covers response targets and coordinated disclosure.
