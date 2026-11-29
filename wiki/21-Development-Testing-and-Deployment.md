21-Development, Testing and Deployment
# Development, Testing and Deployment

## Local development

Requirements (from `Development.md` and `Makefile` checks): Linux, macOS or WSL; Python 3.12; Node.js 22+; Poetry 1.8+; Docker; tmux (for local runtimes).

```bash
make build          # check deps, poetry install, npm install, pre-commit hooks, build frontend
make setup-config   # interactive config.toml (LLM model, key, workspace)
make run            # uvicorn backend on :3000 + Vite frontend on :3001
```

Or run the parts on their own:

```bash
make start-backend   # poetry run uvicorn openhands.server.listen:app --reload --port 3000
```

```bash
make start-frontend  # VITE_BACKEND_HOST=... npm run dev
```

Other targets: `make lint` (`lint-backend` uses pre-commit with ruff, ruff-format and mypy configured in `dev_config/python/`; `lint-frontend` uses ESLint, Prettier and tsc), `make test` (frontend tests), `make docker-run` / `make docker-dev` (run inside containers), `make kind` (local Kubernetes cluster for `KubernetesRuntime`), `make clean`.

A dev container is defined in `containers/dev/` (`compose.yml`, `dev.sh`).

## Tests

| Suite | Location | Run with | Scope |
|-------|----------|----------|-------|
| Python unit tests | `tests/unit/` (subfolders per package: `agenthub`, `controller`, `events`, `llm`, `memory`, `runtime`, `server`, `storage`, `resolver`, `mcp`, `cli`, …) | `poetry run pytest ./tests/unit` | Isolated component tests with mocks |
| Runtime tests | `tests/runtime/` | `TEST_RUNTIME=docker poetry run pytest tests/runtime` | Real sandbox: bash, IPython, ACI edits, browsing, env vars, MCP actions, microagents, replays (`trajs/`), port locking, setup scripts |
| End-to-end | `tests/e2e/` | Playwright against a running app | Conversation creation, settings, browsing, multi-conversation resume, local runtime |
| Frontend unit | `frontend/__tests__/` | `npm run test` (Vitest + RTL + MSW) | Components, hooks, services |
| Frontend e2e | `frontend/tests/` | `npm run test:e2e` (Playwright) | UI flows against mocks |
| Agent integration | `evaluation/integration_tests/` | `run_infer.py` | Real LLM end-to-end sanity tasks |
| Enterprise | `enterprise/tests/` | pytest | SaaS-specific modules |

`DummyAgent` and the `test` event-stream subscriber make deterministic pipeline tests possible without an LLM.

## CI (`.github/workflows/`)

| Workflow | Purpose |
|----------|---------|
| `py-tests.yml` | Python unit tests (and runtime tests where configured) |
| `fe-unit-tests.yml` | Frontend tests |
| `lint.yml`, `lint-fix.yml`, `mdx-lint.yml` | Linting, plus automatic lint fixes on request |
| `ghcr-build.yml` | Build and push the app and runtime images to GHCR, run runtime tests against them |
| `e2e-tests.yml` | Playwright end-to-end tests |
| `integration-runner.yml`, `run-eval.yml` | Agent integration tests and evaluation runs |
| `openhands-resolver.yml` | Runs the [Issue Resolver](16-Issue-Resolver.md) on this repository's issues |
| `pypi-release.yml` | Publish the `openhands-ai` package |
| `npm-publish-ui.yml`, `ui-build.yml` | Build and publish `@openhands/ui` |
| `vscode-extension-build.yml` | Build the VS Code extension |
| `enterprise-preview.yml` | Enterprise preview deployments |
| `dispatch-to-docs.yml`, `stale.yml`, `welcome-good-first-issue.yml`, `clean-up.yml` | Housekeeping |

## Deployment options

```mermaid
flowchart LR
    subgraph Local
        A1[openhands CLI<br/>CLIRuntime, no Docker]
        A2[openhands serve<br/>app container + Docker runtime]
        A3[docker compose up<br/>docker-compose.yml]
    end
    subgraph Server
        B1[App image<br/>containers/app/Dockerfile]
        B2[Runtime images<br/>ghcr.io/all-hands-ai/runtime]
        B3[Kubernetes<br/>KubernetesRuntime / RemoteRuntime]
        B4[OpenHands Cloud<br/>enterprise/ + Remote Runtime API]
    end
    A2 --> B1
    A3 --> B1
    B1 --> B2
    B1 --> B3
```

### App image (`containers/app/Dockerfile`)

Multi-stage build:
1. `frontend-builder` (Node 24): `npm ci && npm run build`.
2. `backend-builder` (Python 3.12): Poetry installs the dependencies into a venv.
3. `openhands-app`: copies the venv, the `openhands/` source, `microagents/`, `pyproject.toml` and the built frontend. `entrypoint.sh` sets up the sandbox user and Docker socket group permissions, then the default command runs `uvicorn openhands.server.listen:app --host 0.0.0.0 --port 3000`.

### `docker-compose.yml`

Runs the app image on port 3000 with `/var/run/docker.sock` mounted (so it can start runtime containers), `~/.openhands` mounted for persistence, the workspace mounted, and `SANDBOX_RUNTIME_CONTAINER_IMAGE` pointing to a pre-built runtime image.

### Production considerations

* Set `SESSION_API_KEY` and use a real `UserAuth` and `ConversationValidator` for multi-user setups.
* Use `REDIS_HOST` for multiple server replicas (Socket.IO) and a shared `FileStore` (S3 or GCS).
* Prefer `RemoteRuntime` or `KubernetesRuntime` over mounting the Docker socket.
* Tune `max_concurrent_conversations`, `sandbox.close_delay`, `sandbox.keep_runtime_alive` and `pause_closed_runtimes` for resource use.
