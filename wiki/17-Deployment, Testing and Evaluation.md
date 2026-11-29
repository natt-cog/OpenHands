17-Deployment, Testing and Evaluation
# Deployment, Testing and Evaluation

## Deployment topology

```mermaid
flowchart LR
    B["Browser"] -- "HTTP + Socket.IO :3000" --> APP
    subgraph APP["openhands app container"]
        UV["uvicorn openhands.server.listen:app"]
        FE["frontend/build (static)"]
        FSV["FILE_STORE_PATH=/.openhands"]
    end
    APP -- "/var/run/docker.sock" --> D["Docker daemon"]
    D --> RC["runtime container per conversation (ghcr.io/all-hands-ai/runtime)"]
    APP -- "HTTP action API" --> RC
    APP -- "HTTPS" --> LLMP["LLM provider"]
    APP -- "HTTPS" --> GIT["GitHub / GitLab / Bitbucket"]
```

### Application image (`containers/app/Dockerfile`)

- Stage 1 builds the frontend with Node 24 (`npm ci`, `npm run build`).
- Stage 2 installs the backend on `python:3.12.10-slim` with Poetry and copies `openhands/`, `microagents/`, `pyproject.toml` and the frontend build.
- Defaults: `RUN_AS_OPENHANDS=true`, `OPENHANDS_USER_ID=42420`, `SANDBOX_LOCAL_RUNTIME_URL=http://host.docker.internal`, `USE_HOST_NETWORK=false`, `WORKSPACE_BASE=/opt/workspace_base`, `FILE_STORE=local`, `FILE_STORE_PATH=/.openhands`, `INIT_GIT_IN_EMPTY_WORKSPACE=1`.
- `entrypoint.sh` runs as root when `SANDBOX_USER_ID=0`, otherwise creates an `enduser` account with that UID, then runs `uvicorn openhands.server.listen:app --host 0.0.0.0 --port 3000`.

`docker-compose.yml`, `make docker-run`, `openhands serve` and the documented `docker run` command all start this image with the Docker socket mounted so the backend can create runtime containers.

### Runtime image

Built on demand by the runtime builder from `SANDBOX_BASE_CONTAINER_IMAGE` or pulled pre-built (`containers/runtime/`, `containers/build.sh`). See [Runtime Image Building](8.3-Runtime%20Image%20Building.md).

### Other deployment options

| Option | Mechanism |
|---|---|
| Development | `make build` then `make run` (backend on port 3000 via `make start-backend`, Vite frontend via `make start-frontend`); `containers/dev/` provides a dev container |
| Kubernetes | `runtime = "kubernetes"` with `[kubernetes]` config; `make kind` and `kind/` set up a local cluster |
| Remote sandboxes | `runtime = "remote"` with `SANDBOX_REMOTE_RUNTIME_API_URL` and API key |
| Nested conversations | `CONVERSATION_MANAGER_CLASS=...DockerNestedConversationManager` runs each conversation's agent loop in its own container |
| Horizontal scaling | `REDIS_HOST` enables a Redis Socket.IO manager across server processes |
| Enterprise | `enterprise/` contains a separately licensed server that plugs in its own stores, auth and conversation manager through the extension points |

### Release workflows

| Workflow | Purpose |
|---|---|
| `ghcr-build.yml` | Builds and pushes app and runtime images to GHCR, runs runtime tests against them |
| `pypi-release.yml` | Publishes `openhands-ai` to PyPI |
| `npm-publish-ui.yml` | Publishes `openhands-ui` |
| `vscode-extension-build.yml` | Builds the VS Code extension used by the CLI |
| `openhands-resolver.yml` | Reusable issue resolver workflow |

## Testing architecture

```mermaid
flowchart TB
    PC["pre-commit: ruff, ruff-format, mypy (dev_config/python)"] --> L["lint.yml, lint-fix.yml"]
    U["tests/unit (pytest, no sandbox)"] --> PY["py-tests.yml (Linux + Windows)"]
    R["tests/runtime (real sandbox: docker, local, cli)"] --> GH["ghcr-build.yml"]
    E["tests/e2e (Playwright against running app)"] --> E2E["e2e-tests.yml"]
    F["frontend: Vitest + MSW, Playwright"] --> FEU["fe-unit-tests.yml"]
    I["evaluation/integration_tests (LLM tasks)"] --> IR["integration-runner.yml"]
```

- **Unit tests** (`tests/unit/`) mock LLMs and runtimes; they cover agents, controller, events, memory, server routes, storage, integrations, resolver and CLI. Run with `poetry run pytest ./tests/unit`.
- **Runtime tests** (`tests/runtime/`) start a real sandbox selected by `TEST_RUNTIME` and verify bash, file editing, browsing, Jupyter, MCP, environment variables and mounts.
- **End-to-end tests** (`tests/e2e/`) drive the UI with Playwright.
- **Frontend tests** use Vitest with MSW mocks (`frontend/__tests__`, `frontend/src/mocks`) and `npm run lint`, `npm run typecheck`.
- **Integration tests** (`evaluation/integration_tests/`) run small real tasks with an LLM.
- `make lint` and `make test` wrap the backend and frontend checks.

## Evaluation framework

`evaluation/` benchmarks agents with the same `run_controller` API used by headless mode.

```mermaid
sequenceDiagram
    participant RI as benchmarks/X/run_infer.py
    participant SH as evaluation/utils/shared.py
    participant RT as Runtime
    participant RC as run_controller
    RI->>SH: make_metadata(llm_config, dataset, agent, max_iterations)
    RI->>SH: prepare_dataset (skip finished ids in output.jsonl)
    RI->>SH: run_evaluation(instances, metadata, output_file, num_workers, process_instance)
    loop each instance (multiprocessing, timeouts, retries)
        SH->>RI: process_instance(instance, metadata)
        RI->>RT: create_runtime, initialize_runtime (copy repo or data)
        RI->>RC: run_controller(config, task MessageAction, fake_user_response_fn)
        RC-->>RI: final State
        RI->>RT: complete_runtime (collect patch or answer)
        RI-->>SH: EvalOutput (history, metrics, test_result)
    end
    SH->>SH: append to output.jsonl
```

- `EvalMetadata` and `EvalOutput` define experiment metadata and per-instance results; `update_llm_config_for_completions_logging` can log raw completions.
- `codeact_user_response` is the standard automatic user reply that tells the agent to continue or finish.
- `openhands/critic/` provides `BaseCritic` and `AgentFinishedCritic` to score trajectories.
- Benchmarks include `swe_bench`, `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `webarena`, `visualwebarena`, `miniwob`, `gaia`, `gpqa`, `humanevalfix`, `terminal_bench`, `the_agent_company`, `commit0`, `aider_bench`, `ml_bench`, `scienceagentbench`, `testgeneval` and more; each has its own `run_infer.py` and scoring scripts.
- `run-eval.yml` triggers evaluation runs from CI.
