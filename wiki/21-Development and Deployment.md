21-Development and Deployment
# Development and Deployment

## Prerequisites

From `Development.md`: Linux, macOS, or WSL; Docker; Python 3.12 (`pyproject.toml` requires `^3.12,<3.14`); Node.js >= 22; Poetry >= 1.8; `tmux` (used by the bash session). A dev container (`.devcontainer/`) is available.

## Build and run locally

| Command | What it does |
|---------|--------------|
| `make build` | Checks dependencies, installs Python deps (Poetry) and frontend deps (npm), installs pre-commit hooks, builds the frontend |
| `make setup-config` | Interactive creation of `config.toml` (LLM model, API key, workspace) |
| `make run` | Starts the backend (`uvicorn openhands.server.listen:app`) and then the frontend dev server |
| `make start-backend` | Backend only, with `--reload` |
| `make start-frontend` | Frontend dev server (`VITE_BACKEND_HOST` → backend) |
| `make docker-run` | `docker compose up` with `WORKSPACE_BASE` and `SANDBOX_USER_ID` set |
| `make docker-dev` | Development inside a container |
| `make kind` | Local Kubernetes via kind + mirrord (`kind/` manifests) |
| `make lint`, `make lint-backend`, `make lint-frontend` | Pre-commit (ruff, mypy) and ESLint/Prettier |
| `make test` / `make test-frontend` | Frontend tests |
| `poetry run pytest ./tests/unit` | Backend unit tests (CI runs them with `--forked -n auto`) |
| `TEST_RUNTIME=cli poetry run pytest tests/runtime/test_bash.py` | Runtime tests against a specific runtime |

## Packaging

- **PyPI package** `openhands-ai`: the `openhands/` and `third_party/` packages, `microagents/`, and the bundled VSCode extension. `build_vscode.py` runs during the Poetry build. Optional extra `third_party_runtimes` = `e2b-code-interpreter`, `modal`, `runloop-api-client`, `daytona`.
- **Application image** (`containers/app/Dockerfile`): a multi-stage build:
  1. `node:24` builds the frontend;
  2. `python:3.12-slim` installs Poetry dependencies;
  3. the final image copies the source and `frontend/build`, creates an `openhands` user, and runs `entrypoint.sh` (which sets up the user and SANDBOX_USER_ID handling, and can install third-party runtimes) followed by `uvicorn openhands.server.listen:app --host 0.0.0.0 --port 3000`.
- **Runtime (sandbox) image**: generated from `openhands/runtime/utils/runtime_templates/Dockerfile.j2` on top of a base image (default `nikolaik/python-nodejs:python3.12-nodejs22`). Published as `ghcr.io/all-hands-ai/runtime` / `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik`. `containers/runtime/README.md` documents building it manually.

## Deployment topologies

```mermaid
flowchart TB
    subgraph A["Single host (docker compose / openhands serve)"]
        APP["openhands app container :3000"] -- "/var/run/docker.sock" --> D1["runtime container per conversation"]
        APP -- "~/.openhands volume" --> FS1[("local file store")]
    end
    subgraph B["Kubernetes"]
        APP2["openhands app"] -- "K8s API" --> POD["runtime Pod + PVC + Service + Ingress per conversation"]
    end
    subgraph C["Cloud / remote runtimes"]
        APP3["openhands server replicas"] -- "Runtime API" --> RR["remote sandboxes"]
        APP3 --- REDIS[("Redis (Socket.IO / clustering)")]
        APP3 --- OBJ[("S3 / GCS file store")]
    end
    subgraph E["Local / CI without containers"]
        CLI["openhands CLI or main.py"] --> LR["LocalRuntime / CLIRuntime"]
    end
```

`docker-compose.yml` mounts the Docker socket, `~/.openhands` (as `/.openhands`), and the workspace. It sets `SANDBOX_RUNTIME_CONTAINER_IMAGE` and adds `host.docker.internal` so sandboxes can reach the host.

## CI workflows (`.github/workflows/`)

| Workflow | Purpose |
|----------|---------|
| `py-tests.yml` | Python unit tests and a runtime smoke test, on Linux and Windows |
| `fe-unit-tests.yml`, `ui-build.yml`, `e2e-tests.yml` | Frontend unit tests, UI build, Playwright e2e |
| `lint.yml`, `lint-fix.yml`, `mdx-lint.yml` | Linting |
| `ghcr-build.yml` | Build and publish the app and runtime images |
| `pypi-release.yml`, `npm-publish-ui.yml`, `vscode-extension-build.yml` | Release artifacts |
| `openhands-resolver.yml` | Runs the issue resolver on this repository (`fix-me` label / `@openhands-agent`) |
| `integration-runner.yml`, `run-eval.yml` | Nightly integration tests and evaluations |
| `enterprise-preview.yml` | Enterprise preview deployments |

## Logging and debugging

`core/logger.py` configures `openhands_logger`:
- `LOG_LEVEL` / `DEBUG=true` for verbosity;
- `LOG_JSON=true` for structured logs;
- `LOG_ALL_EVENTS=true` to log every action and observation at INFO;
- `DEBUG_RUNTIME=true` to stream sandbox container logs (`LogStreamer`);
- `log_completions = true` in `[llm]` to dump every prompt and response to `log_completions_folder`.

Logs are written to `logs/`. Secrets are redacted by a sensitive-data filter. `save_trajectory_path` (or `/api/conversations/{id}/trajectory`) exports full trajectories, which can be replayed with `replay_trajectory_path`.

## Repository conventions

- The `.openhands/microagents/repo.md` file in this repository describes contribution conventions for agents working on OpenHands itself. `.openhands/setup.sh` and `.openhands/pre-commit.sh` set up the environment and lint hooks.
- `CONTRIBUTING.md` and `Development.md` cover the contribution workflow. `config.template.toml` is the authoritative annotated config reference.
