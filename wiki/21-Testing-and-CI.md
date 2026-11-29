21-Testing and CI

# Testing and CI

OpenHands has several test layers. Each layer trades speed for realism:

| Layer | Location | Runner | What it exercises |
|---|---|---|---|
| Python unit tests | `tests/unit/` (160 `test_*.py` files) | `pytest` (+ `pytest-forked`, `pytest-xdist`) | Single modules with mocks: controller, events, LLM, server routes, storage, resolver, CLI |
| Runtime integration tests | `tests/runtime/` (17 files) | `pytest`, parametrised by `TEST_RUNTIME` | Real sandboxes: bash, file editing, IPython, browsing, MCP, microagents, env vars |
| Browser end-to-end tests | `tests/e2e/` | `pytest` + `pytest-playwright` | Full app (backend + frontend + Docker runtime) driven through the UI |
| Agent integration tests | `evaluation/integration_tests/tests/` (`t01`–`t07`) | `evaluation/integration_tests/scripts/run_infer.sh` | Real LLM agents solving small tasks |
| Frontend unit tests | `frontend/__tests__/` (~96 test files) | Vitest (jsdom) + MSW | React components, hooks, API clients |
| Frontend Playwright | `frontend/tests/` | `@playwright/test` against `npm run dev:mock` | UI flows against a mocked backend |
| Enterprise unit tests | `enterprise/tests/unit/` | `pytest` | SaaS stores, auth, billing, integrations |
| Lint / type checks | `dev_config/python/.pre-commit-config.yaml`, `frontend` scripts | pre-commit (ruff, mypy), ESLint, Prettier, `tsc` | Style and static types |

```mermaid
flowchart TB
    subgraph PR["Every PR / push to main"]
        L["lint.yml"]
        PY["py-tests.yml"]
        D["ghcr-build.yml (Docker)"]
    end
    subgraph Path["Path-filtered"]
        FE["fe-unit-tests.yml (frontend/**)"]
        UI["ui-build.yml (openhands-ui/**)"]
        VS["vscode-extension-build.yml"]
        MDX["mdx-lint.yml (docs/**/*.mdx)"]
    end
    subgraph Label["Label-triggered"]
        E2E["e2e-tests.yml ('end-to-end')"]
        INT["integration-runner.yml ('integration-test')"]
        EV["run-eval.yml ('run-eval-N')"]
        LF["lint-fix.yml ('lint-fix')"]
        EP["enterprise-preview.yml / ghcr enterprise-preview ('deploy')"]
    end
    D --> RT["test_runtime_root + test_runtime_oh"]
    RT --> OK["All Runtime Tests Passed"]
```

## Pytest configuration

The root `pytest.ini`:

```ini
[pytest]
addopts = -p no:warnings
asyncio_mode = auto
asyncio_default_fixture_loop_scope = function
```

With `asyncio_mode = auto`, `async def test_*` functions run without explicit markers. `tests/e2e/pytest.ini` overrides this for the E2E folder (`testpaths = tests/e2e`, `timeout = 300`).

Test dependencies live in the Poetry `test` group in `pyproject.toml`: `pytest`, `pytest-cov`, `pytest-asyncio`, `pytest-forked`, `pytest-xdist`, `pytest-playwright`, `pytest-timeout`, `pandas`, `reportlab`, and `gevent`. The `runtime` group adds `jupyterlab`, `notebook`, and `flake8`. `make install-python-dependencies` installs `--with dev,test,runtime` by default, or `--only $POETRY_GROUP` when `POETRY_GROUP` is set.

## Unit tests (`tests/unit/`)

The tree mirrors the `openhands/` package:

| Sub-folder | Files | Sub-folder | Files |
|---|---|---|---|
| `agenthub/` | 5 | `llm/` | 5 |
| `cli/` | 17 | `mcp/` | 6 |
| `controller/` | 5 | `memory/` | 6 |
| `core/` | 19 | `microagent/` | 3 |
| `evaluation/` | 1 | `resolver/` | 19 |
| `events/` | 9 | `runtime/` | 16 |
| `frontend/` | 1 | `security/` | 1 |
| `integrations/` | 10 | `server/` | 16 |
| `io/` | 3 | `storage/` | 6 |
| `utils/` | 8 | top level | 4 (`test_llm_registry.py`, `test_conversation_stats.py`, ...) |

CI runs them in isolated forked processes, parallelised across cores:

```bash
PYTHONPATH=".:$PYTHONPATH" poetry run pytest --forked -n auto -svv ./tests/unit
```

Locally (from `tests/unit/README.md`):

```bash
poetry run pytest ./tests/unit
poetry run pytest ./tests/unit/test_llm_fncall_converter.py::test_convert_tool_call_to_string
```

## Runtime tests (`tests/runtime/`)

These tests start real sandboxes. Everything is driven by `tests/runtime/conftest.py`.

### Environment knobs

| Variable | Default | Effect |
|---|---|---|
| `TEST_RUNTIME` | `docker` | `get_runtime_classes()` selects `DockerRuntime` (`docker`/`eventstream`), `LocalRuntime` (`local`), `RemoteRuntime` (`remote`), or `CLIRuntime` (`cli`) |
| `RUN_AS_OPENHANDS` | `True` | Parametrises the `run_as_openhands` fixture (sandbox user `openhands` vs root) |
| `TEST_IN_CI` | `False` | CI-specific behaviour in the fixtures |
| `SANDBOX_BASE_CONTAINER_IMAGE` | — | Used by the `base_container_image` fixture |
| `SANDBOX_RUNTIME_CONTAINER_IMAGE` | — | Uses a pre-built runtime image (CI passes the freshly built GHCR image) |

### Fixtures and helpers

| Name | Scope | Purpose |
|---|---|---|
| `runtime_cls` | module, parametrised by `get_runtime_classes()` | The runtime class under test |
| `run_as_openhands` | module | Sandbox user toggle |
| `base_container_image` | module | Base image override |
| `temp_dir` | function | Temporary workspace, cleaned up afterwards |
| `_load_runtime(temp_dir, runtime_cls, run_as_openhands, enable_auto_lint, base_container_image, browsergym_eval_env, use_workspace, force_rebuild_runtime, runtime_startup_env_vars, docker_runtime_kwargs, override_mcp_config, enable_browser)` | helper | Builds an `OpenHandsConfig` via `load_openhands_config()`, creates `EventStream` + `LLMRegistry`, and starts a runtime with `AgentSkillsRequirement()` and `JupyterRequirement()` plugins (AgentSkills first). Returns `(runtime, config)` |
| `_close_test_runtime(runtime)` | helper | Closes the runtime. For `DockerRuntime`, uses `rm_all_containers=False` |

```mermaid
sequenceDiagram
    participant T as "test_bash.py"
    participant C as "conftest._load_runtime()"
    participant R as "Runtime (Docker/Local/CLI/Remote)"
    participant S as "Sandbox action server"
    T->>C: temp_dir, runtime_cls, run_as_openhands
    C->>C: load_openhands_config() + overrides
    C->>R: runtime_cls(config, event_stream, llm_registry, sid, plugins)
    C->>R: connect()
    R->>S: start container / process
    T->>R: run(CmdRunAction(...))
    R->>S: POST /execute_action
    S-->>R: CmdOutputObservation
    R-->>T: observation (assert)
    T->>C: _close_test_runtime(runtime)
```

### Files

`test_bash.py`, `test_aci_edit.py`, `test_llm_based_edit.py`, `test_ipython.py`, `test_browsing.py`, `test_browsergym_envs.py`, `test_glob_and_grep.py`, `test_env_vars.py`, `test_mcp_action.py`, `test_microagent.py`, `test_replay.py` (replays trajectories from `tests/runtime/trajs/`), `test_setup.py`, `test_runtime_resource.py`, `test_docker_images.py`, `test_port_locking_fix.py`, and `test_stress_remote_runtime.py`.

## End-to-end tests (`tests/e2e/`)

These tests use Playwright through `pytest-playwright` against a running app at `--base-url` (default `http://localhost:12000`). `tests/e2e/conftest.py` adds `--headless`/`--no-headless` and `--slow-mo`, and maps them into `browser_type_launch_args`. `check_playwright.py` verifies that Chromium is installed. The tests are `test_settings.py`, `test_conversation.py`, `test_browsing_catchphrase.py`, `test_multi_conversation_resume.py`, and `test_local_runtime.py`. They need `GITHUB_TOKEN`, `LLM_MODEL`, `LLM_API_KEY`, and optionally `LLM_BASE_URL`.

## Frontend tests

| Command (`frontend/package.json`) | What it does |
|---|---|
| `npm run test` | `vitest run` (also used by `make test` / `make test-frontend`) |
| `npm run test:coverage` | `make-i18n` then `vitest run --coverage` (`@vitest/coverage-v8`) |
| `npm run test:e2e` | `playwright test` |
| `npm run lint` | `typecheck` + ESLint + Prettier check |
| `npm run typecheck` | `react-router typegen && tsc` |

Vitest is configured in `frontend/vite.config.ts`: `environment: "jsdom"`, `setupFiles: ["vitest.setup.ts"]`, and the Playwright `tests` folder is excluded. `frontend/vitest.setup.ts` does the following:

- Stubs `HTMLCanvasElement.getContext`, `scrollTo`, and `ResizeObserver`.
- Mocks `react-i18next`, so `t(key)` returns `key`.
- Starts the MSW node server from `#/mocks/node` (`setupServer(...handlers)`) with `onUnhandledRequest: "bypass"` and resets handlers after each test.

The MSW handlers in `frontend/src/mocks/` (`handlers.ts`, `handlers.ws.ts`, `git-repository-handlers.ts`, `secrets-handlers.ts`, `billing-handlers.ts`, ...) are also used by `npm run dev:mock` (`VITE_MOCK_API=true`) and `dev:mock:saas`. `frontend/playwright.config.ts` starts `npm run dev:mock -- --port 3001` as its `webServer`, uses `baseURL: http://localhost:3001/`, and defines chromium/firefox/webkit projects. On CI it uses 2 retries and 1 worker. See [Frontend](16-Frontend.md).

## Linting

`.github/workflows/lint.yml` has four jobs:

| Job | Steps |
|---|---|
| `lint-frontend` | `npm install --frozen-lockfile`, `npm run lint`, `npm run make-i18n && tsc`, `npm run check-translation-completeness` |
| `lint-python` | `pre-commit run --all-files --config ./dev_config/python/.pre-commit-config.yaml` |
| `lint-enterprise-python` | the same, run in `./enterprise` with its own config |
| `check-version-consistency` | `.github/scripts/check_version_consistency.py` |

The Python pre-commit config runs these hooks:

- `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `debug-statements`
- `pyproject-fmt` and `validate-pyproject`
- `ruff check --config dev_config/python/ruff.toml --fix` and `ruff format`, both excluding `third_party/` and `enterprise/`
- `mypy --config-file dev_config/python/mypy.ini openhands/`

Locally, `make lint` runs `lint-frontend` and `lint-backend`. Adding the `lint-fix` label to a PR runs `lint-fix.yml`, which auto-commits fixes.

## GitHub Actions workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `py-tests.yml` | push `main`, all PRs | **Linux:** `make build`, unit tests, then `TEST_RUNTIME=cli pytest tests/runtime/test_bash.py`. **Windows:** `tests/unit/runtime/utils/test_windows_bash.py` and `TEST_RUNTIME=local` `test_bash.py`. **Enterprise:** `enterprise/tests/unit` |
| `fe-unit-tests.yml` | push `main`, PRs touching `frontend/**` | `npm ci`, `npm run build`, `npm run test:coverage` (Node 22) |
| `lint.yml` | push `main`, all PRs | See above |
| `ghcr-build.yml` ("Docker") | push `main`, tags, PRs, manual | Builds app/runtime/enterprise images, runs runtime tests, updates the PR description |
| `e2e-tests.yml` | PR labelled `end-to-end`, manual | `make build`, `FRONTEND_PORT=12000 make run`, Playwright E2E, uploads `playwright-report` |
| `integration-runner.yml` | label `integration-test`, manual, nightly cron `30 22 * * *` | Runs `evaluation/integration_tests` with several LLMs and agents (e.g. `CodeActAgent`, `VisualBrowsingAgent` for `t05`/`t06`), and comments the reports |
| `run-eval.yml` | labels `run-eval-1/2/50/100`, release published, manual | Triggers SWE-bench-style evaluation (see [Evaluation Framework](18-Evaluation-Framework.md)) |
| `lint-fix.yml` | label `lint-fix` | Auto-fixes frontend and Python lint |
| `mdx-lint.yml` | `docs/**/*.mdx` | Docs lint |
| `ui-build.yml` / `npm-publish-ui.yml` | `openhands-ui/**` | Bun build and npm publish of `@openhands/ui` (see [OpenHands UI Component Library](16.2-OpenHands-UI-Component-Library.md)) |
| `vscode-extension-build.yml` | `openhands/integrations/vscode/**`, `build_vscode.py`, tags `ext-v*` | Builds the VS Code extension |
| `pypi-release.yml` | manual | `./build.sh` (`poetry build -v`) then `poetry publish` |
| `enterprise-preview.yml` | PR labelled `deploy` | Triggers an enterprise preview deploy |
| `openhands-resolver.yml` | `workflow_call` | Reusable issue resolver (see [Issue Resolver](17-Issue-Resolver.md)) |
| `dispatch-to-docs.yml` | push `main` on `docs/**` | Dispatches to the docs repo |
| `stale.yml`, `clean-up.yml`, `welcome-good-first-issue.yml` | cron / manual / issue label | Repository housekeeping |

Most jobs run on Blacksmith runners (`blacksmith-4vcpu-ubuntu-2204`, `blacksmith-8vcpu-ubuntu-2204`). The E2E job uses `ubuntu-latest`, and the Windows job uses `windows-latest`.

### The Docker workflow and runtime tests

```mermaid
flowchart LR
    DM["define-matrix<br/>nikolaik + ubuntu:24.04"] --> BR["ghcr_build_runtime (per base image)"]
    BA["ghcr_build_app<br/>containers/build.sh -i openhands --push"] --> BE["ghcr_build_enterprise<br/>enterprise/Dockerfile"]
    BE --> PV["enterprise-preview (label 'deploy')"]
    BR --> TR["test_runtime_root<br/>RUN_AS_OPENHANDS=false"]
    BR --> TO["test_runtime_oh<br/>RUN_AS_OPENHANDS=true"]
    TR --> CHK["All Runtime Tests Passed"]
    TO --> CHK
    BR --> UPD["update_pr_description"]
```

1. `define-matrix` emits the base images `nikolaik/python-nodejs:python3.12-nodejs22` (tag `nikolaik`) and `ubuntu:24.04` (tag `ubuntu`).
2. `ghcr_build_runtime` runs `openhands/runtime/utils/runtime_build.py --base_image <image> --build_folder containers/runtime --force_rebuild` to generate the Dockerfile and source distribution. It then runs `containers/build.sh -i runtime -o <owner> -t <tag> --dry` to compute tags, platform, and build args, and builds and pushes with `useblacksmith/build-push-action`. For forks, the image is built without pushing, and `containers/runtime` is uploaded as an artifact.
3. `test_runtime_root` and `test_runtime_oh` run the full runtime suite against `ghcr.io/<owner>/runtime:<sha>-<tag>`:

   ```bash
   TEST_RUNTIME=docker SANDBOX_USER_ID=$(id -u) \
   SANDBOX_RUNTIME_CONTAINER_IMAGE=$image_name TEST_IN_CI=true \
   RUN_AS_OPENHANDS=<false|true> \
   poetry run pytest -n 0 -raRs --reruns 2 --reruns-delay 5 -s ./tests/runtime \
     --ignore=tests/runtime/test_browsergym_envs.py --durations=10
   ```

   The `--reruns 2 --reruns-delay 5` flags retry flaky sandbox tests up to twice.
4. The two jobs named "All Runtime Tests Passed" (success and failure variants) combine the results into a single required status.
5. `update_pr_description` runs `.github/scripts/update_pr_description.sh` to add Docker/uvx commands for trying out the PR build.

### E2E workflow flow

```mermaid
sequenceDiagram
    participant GH as "e2e-tests.yml"
    participant MK as "Makefile"
    participant APP as "OpenHands (make run)"
    participant PW as "pytest + Playwright"
    GH->>MK: make build
    GH->>GH: playwright install chromium-headless-shell
    GH->>MK: FRONTEND_PORT=12000 make run &
    loop up to 15 attempts
        GH->>APP: nc -z localhost 12000 + curl for html
    end
    GH->>PW: pytest test_settings / test_conversation / test_browsing_catchphrase / test_multi_conversation_resume --timeout=900
    PW->>APP: drive UI
    GH->>GH: upload tests/e2e/test-results
```

## Running tests locally (summary)

| Goal | Command |
|---|---|
| All Python unit tests | `poetry run pytest ./tests/unit` |
| Runtime tests on Docker | `poetry run pytest ./tests/runtime/test_bash.py` |
| Runtime tests without Docker | `TEST_RUNTIME=cli poetry run pytest tests/runtime/test_bash.py` |
| Frontend unit tests | `make test` or `cd frontend && npm run test` |
| Frontend Playwright | `cd frontend && npm run test:e2e` |
| Lint everything | `make lint` |
| E2E suite | start the app on 12000, then `cd tests/e2e && poetry run python -m pytest ...` |

## Key source files

| File | Role |
|---|---|
| `pytest.ini` | Root pytest options (`asyncio_mode = auto`) |
| `tests/unit/` | Python unit tests |
| `tests/runtime/conftest.py` | Runtime fixtures, `_load_runtime`, `TEST_RUNTIME` |
| `tests/e2e/conftest.py`, `tests/e2e/pytest.ini` | Playwright options |
| `frontend/vite.config.ts`, `frontend/vitest.setup.ts` | Vitest + MSW setup |
| `frontend/playwright.config.ts` | Frontend Playwright config |
| `frontend/src/mocks/` | MSW handlers |
| `dev_config/python/.pre-commit-config.yaml` | Ruff / mypy hooks |
| `.github/workflows/py-tests.yml` | Python test CI |
| `.github/workflows/ghcr-build.yml` | Image builds + runtime tests |
| `.github/workflows/e2e-tests.yml` | E2E CI |
| `.github/workflows/integration-runner.yml` | LLM integration tests |
| `evaluation/integration_tests/` | Agent integration test cases |
