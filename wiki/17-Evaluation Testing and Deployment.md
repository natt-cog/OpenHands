17-Evaluation Testing and Deployment
# Evaluation, Testing and Deployment

# Evaluation framework

`evaluation/` runs OpenHands agents on benchmarks. Each benchmark in `evaluation/benchmarks/` (e.g. `swe_bench`, `multi_swe_bench`, `visual_swe_bench`, `webarena`, `visualwebarena`, `miniwob`, `gaia`, `gpqa`, `humanevalfix`, `aider_bench`, `commit0`, `terminal_bench`, `the_agent_company`, `ml_bench`, `biocoder`, `bird`, `toolqa`, `testgeneval`, `nocode_bench`, `algotune`, ...) typically provides a `run_infer.py` and evaluation scripts.

```mermaid
flowchart LR
    DS[Dataset instances] --> PREP[prepare_dataset: skip finished, eval_ids, n_limit]
    PREP --> RUN[run_evaluation: multiprocessing workers]
    RUN --> PI[process_instance per benchmark]
    PI --> CFG[get_openhands_config_for_eval + get_default_sandbox_config_for_eval]
    PI --> RC[run_controller with fake_user_response_fn=codeact_user_response]
    RC --> OUT[EvalOutput: history, metrics, test_result]
    OUT --> JSONL[output.jsonl in eval_output_dir]
    JSONL --> SCORE[benchmark-specific scoring]
```

`evaluation/utils/shared.py` provides `EvalMetadata`, `EvalOutput`, `make_metadata`, `prepare_dataset`, `run_evaluation` (with retries, timeouts and fatal-error detection), `codeact_user_response` (auto-continue prompts), `get_metrics(state)` and config helpers. Remote runtimes (`runtime = "remote"`) are commonly used for parallel evaluation. `evaluation/integration_tests/` contains agent-level integration tests run by `integration-runner.yml`.

# Test suites

| Suite | Location | Scope |
|---|---|---|
| Unit tests | `tests/unit/` (subfolders `agenthub`, `cli`, `controller`, `core`, `events`, `integrations`, `llm`, `mcp`, `memory`, `microagent`, `resolver`, `runtime`, `security`, `server`, `storage`, `utils`, ...) | Pure Python logic with mocks |
| Runtime tests | `tests/runtime/` (`test_bash.py`, `test_ipython.py`, `test_aci_edit.py`, `test_browsing.py`, `test_env_vars.py`, `test_docker_images.py`, ...) | Real runtimes executing actions |
| End-to-end tests | `tests/e2e/` (`test_conversation.py`, `test_settings.py`, `test_local_runtime.py`, `test_multi_conversation_resume.py`, ...) | Full app via Playwright |
| Frontend tests | `frontend/` (Vitest, MSW mocks) | Components, hooks, API wrappers |

CI workflows in `.github/workflows/` include `py-tests.yml`, `fe-unit-tests.yml`, `e2e-tests.yml`, `lint.yml`, `ghcr-build.yml` (app and runtime images), `pypi-release.yml`, `npm-publish-ui.yml`, `vscode-extension-build.yml`, `run-eval.yml` and `openhands-resolver.yml`.

# Development workflow

The `Makefile` provides `make build` (check dependencies, install Python and frontend dependencies, pre-commit hooks, build frontend), `make setup-config`, `make run` (backend + frontend), `make start-backend`, `make start-frontend`, `make lint`, `make test`, `make docker-run`, `make docker-dev` and `make kind` (local Kubernetes).

# Deployment topologies

```mermaid
flowchart TB
    subgraph Local[Single host: docker compose / openhands serve]
        APPC["openhands-app container<br/>uvicorn openhands.server.listen:app :3000<br/>+ frontend build"]
        SOCK[/var/run/docker.sock/]
        RTC1["openhands-runtime-<sid> containers"]
        APPC --> SOCK --> RTC1
        VOL["~/.openhands (file store, settings)"] --- APPC
    end
    subgraph Scaled[Scaled / hosted]
        LB[Load balancer] --> APP1[Server instance 1]
        LB --> APP2[Server instance 2]
        APP1 & APP2 --- REDIS[(Redis: Socket.IO fan-out)]
        APP1 & APP2 --- OBJ[(S3 / GCS file store)]
        APP1 & APP2 --> RAPI[Remote Runtime API or Kubernetes]
        RAPI --> SBX[Sandboxes]
    end
    CLI[openhands CLI on a laptop] --> CLIRT[CLIRuntime in the current directory]
```

- **App image** (`containers/app/Dockerfile`): multi-stage build — Node stage runs `npm run build` for the frontend; Python 3.12 stage installs the backend with Poetry; the final image runs `uvicorn openhands.server.listen:app --host 0.0.0.0 --port 3000` through `entrypoint.sh`.
- **docker-compose.yml**: builds/runs the app image, maps port 3000, mounts the Docker socket, `~/.openhands` and the workspace, and sets `SANDBOX_RUNTIME_CONTAINER_IMAGE` (e.g. `docker.all-hands.dev/all-hands-ai/runtime:0.56-nikolaik`).
- **Runtime image** (`containers/runtime/`): built from `runtime_build.py`'s Dockerfile template and published to `ghcr.io/all-hands-ai/runtime`.
- **Development container**: `containers/dev/` (`compose.yml`, `dev.sh`).
- **Enterprise / SaaS** (`enterprise/`, PolyForm Free Trial license): `saas_server.py` and `server/` extend the OSS app with authentication and token management (`server/auth/`), a clustered conversation manager, database storage (`storage/`, Alembic `migrations/`), integrations (`integrations/`: GitHub, GitLab, Bitbucket, Slack, Jira, Jira DC, Linear, solvability analysis, Stripe billing) and maintenance tasks; it plugs into the OSS server via `OPENHANDS_CONFIG_CLS` and the other class overrides.
