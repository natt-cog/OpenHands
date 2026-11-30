19-Deployment, Enterprise and Evaluation

# Deployment, Enterprise and Evaluation

## Running OpenHands

| Mode | How | Runtime |
|---|---|---|
| Docker app | `containers/app/Dockerfile` image; `docker-compose.yml` runs it on port 3000 with `/var/run/docker.sock`, `~/.openhands` and the workspace mounted | `DockerRuntime` starts sibling sandbox containers |
| `openhands serve` | `openhands/cli/gui_launcher.py` pulls and runs the app and runtime images | Docker |
| Development | `make build` then `make run` (`start-backend`: uvicorn on port 3000; `start-frontend`: Vite dev server) | Docker or local |
| Dev container | `containers/dev/` (`compose.yml`, `dev.sh`), `make docker-dev` | Docker |
| Kubernetes (local) | `make kind` with manifests in `kind/` | `KubernetesRuntime` |
| CLI | `openhands` | `CLIRuntime` |
| Headless | `python -m openhands.core.main -t ...` | any |

`containers/app/entrypoint.sh` prepares the user and Docker socket permissions before starting the server. Images are built and published by `.github/workflows/ghcr-build.yml`; `pypi-release.yml` publishes the Python package, `npm-publish-ui.yml` the UI library, `vscode-extension-build.yml` the VS Code extension.

## Enterprise server

`enterprise/` (separate license) is the server behind OpenHands Cloud. It does not fork the core; it plugs into the extension points:

```mermaid
flowchart LR
    subgraph OSS[openhands]
        SC[ServerConfig]
        CM[ConversationManager]
        UA[UserAuth]
        ST[Settings / Secrets / Conversation stores]
        ML[MonitoringListener]
        GS[Git services]
    end
    subgraph ENT[enterprise]
        SSC[SaaSServerConfig app_mode=SAAS]
        CCM[ClusteredConversationManager<br/>SaasNestedConversationManager]
        SUA[SaasUserAuth Keycloak]
        SST[Saas*Store on SQL database]
        SML[SaaSMonitoringListener]
        INT[integrations: GitHub app, GitLab, Bitbucket, Jira, Jira DC, Linear, Slack, Stripe]
    end
    SSC -.replaces.-> SC
    CCM -.replaces.-> CM
    SUA -.replaces.-> UA
    SST -.replaces.-> ST
    SML -.replaces.-> ML
    INT -.extends.-> GS
```

- `saas_server.py` builds the app on top of `openhands.server.app`, adding routes in `enterprise/server/routes/` (auth, billing, API keys, user, email, event webhooks, GitHub proxy, integration webhooks, readiness).
- `enterprise/storage/` holds SQLAlchemy models and stores (users, API keys, tokens, billing, conversation callbacks, integration workspaces); migrations use Alembic (`enterprise/migrations/`).
- `enterprise/integrations/` turns events from GitHub, GitLab, Jira, Linear and Slack into conversations and posts results back (resolver templates in `openhands/integrations/templates/resolver/`).
- `enterprise/experiments/` provides `OPENHANDS_EXPERIMENT_MANAGER_CLS` for A/B experiments on conversation config.

## Evaluation

`evaluation/` runs OpenHands on benchmarks.

| Part | Content |
|---|---|
| `evaluation/benchmarks/` | One folder per benchmark, for example `swe_bench`, `multi_swe_bench`, `webarena`, `visualwebarena`, `miniwob`, `gaia`, `aider_bench`, `humanevalfix`, `the_agent_company`, `terminal_bench`, `commit0`, `ml_bench`, `scienceagentbench` |
| `run_infer.py` per benchmark | Builds a sandbox config per instance, `create_runtime`, initializes the instance, calls `run_controller`, then collects results (for SWE-bench a git patch) |
| `evaluation/utils/shared.py` | `make_metadata`, `prepare_dataset`, `run_evaluation` (multiprocessing, retries), `codeact_user_response` (fake user), `get_metrics`, `get_default_sandbox_config_for_eval`, `get_openhands_config_for_eval` |
| `evaluation/integration_tests/` | Small end-to-end tasks used in CI (`integration-runner.yml`) |

Only the `[llm]` sections of `config.toml` are used in evaluation; other settings come from the evaluation scripts.

## Tests

- `tests/unit/`: pytest unit tests (`py-tests.yml`).
- `tests/runtime/`: tests that run against real runtimes.
- `tests/e2e/`: browser end-to-end tests (`e2e-tests.yml`).
- `frontend/__tests__` and `frontend/tests`: Vitest and Playwright.
