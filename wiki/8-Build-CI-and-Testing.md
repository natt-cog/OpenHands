8-Build, CI & Testing
# Build, CI & Testing

This section explains how OpenHands is linted, tested, packaged and released.

```mermaid
flowchart LR
    Dev["Developer: make lint / make test / pre-commit"] --> PR["Pull request"]
    PR --> L["lint.yml (frontend, python, enterprise, version consistency)"]
    PR --> PT["py-tests.yml (Linux, Windows, enterprise)"]
    PR --> FT["fe-unit-tests.yml (Vitest)"]
    PR --> GH["ghcr-build.yml (app/runtime/enterprise images + runtime tests)"]
    PR -->|labels| Opt["e2e-tests, integration-runner, run-eval, lint-fix, enterprise-preview"]
    Main["push to main / tag"] --> GH
    Main --> Docs["dispatch-to-docs.yml"]
    Main --> NPM["npm-publish-ui.yml"]
    Manual["workflow_dispatch"] --> PyPI["pypi-release.yml (./build.sh, poetry publish)"]
```

| Page | Covers |
| --- | --- |
| [8.1 CI Workflows & Linting](8.1-CI-Workflows-and-Linting.md) | GitHub Actions workflows, pre-commit, ruff, mypy, ESLint/Prettier |
| [8.2 Container & Deployment Assets](8.2-Container-and-Deployment-Assets.md) | `containers/app`, `containers/runtime`, `containers/dev`, Docker Compose, `kind/` |
| [8.3 Test Suites](8.3-Test-Suites.md) | `tests/unit`, `tests/runtime`, `tests/e2e`, frontend tests |

Package versions: the Python package is `openhands-ai` (`pyproject.toml`, version `0.56.0` at the time of writing); `check-version-consistency` in `lint.yml` checks that version strings agree across the repo.
