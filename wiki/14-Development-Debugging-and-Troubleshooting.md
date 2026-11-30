14-Development, Debugging and Troubleshooting
# Development, Debugging and Troubleshooting

## Repository layout

| Path | Purpose |
|---|---|
| `openhands/` | Python package `openhands-ai` (Poetry, `pyproject.toml`): `agenthub`, `controller`, `core`, `events`, `llm`, `memory`, `microagent`, `mcp`, `runtime`, `security`, `server`, `storage`, `integrations`, `resolver`, `cli`, `critic`, `experiments`, `io`, `linter`, `utils`. |
| `frontend/` | React SPA ([9.3-Frontend]). |
| `openhands-ui/` | Shared UI component library. |
| `microagents/` | Public (global) microagents shipped with the package. |
| `containers/` | `app/` (server image: `Dockerfile`, `entrypoint.sh`), `runtime/` (runtime image README), `dev/` (dev container, `dev.sh`), `build.sh`. |
| `third_party/runtime/impl/` | E2B, Runloop, Daytona, Modal runtimes. |
| `enterprise/` | SaaS server ([10-SaaS and Enterprise]). |
| `evaluation/` | Benchmarks ([11-Evaluation Harness]). |
| `tests/` | `unit/`, `runtime/` (runtime integration tests, `TEST_RUNTIME=docker|local|remote|...`), `e2e/` (Playwright GUI tests). |
| `docs/` | Mintlify docs (`docs.json`). |
| `dev_config/python/` | `.pre-commit-config.yaml`, `mypy.ini`, ruff config. |

## Developer workflow (`Development.md`, `docs/usage/how-to/development-overview.mdx`, `docs/usage/local-setup.mdx`)

`make build` checks prerequisites (Python 3.12, Node ≥ 22, Poetry ≥ 1.8, Docker), installs Python/Node dependencies and pre-commit hooks; `make setup-config` interactively writes `config.toml`; `make run` starts backend (`BACKEND_HOST`/`BACKEND_PORT`, default 3000) and frontend (`FRONTEND_PORT`, 3001); `make start-backend` / `make start-frontend` run them separately; `make docker-dev` / `make docker-run` use the dev container; `make kind` creates a local Kubernetes cluster; `make openhands-cloud-run` runs against OpenHands Cloud. Linting: `make lint` = `lint-backend` (pre-commit with `dev_config/python/.pre-commit-config.yaml`: ruff, ruff-format, mypy) + `lint-frontend`. Tests: `make test` / `poetry run pytest tests/unit`, `make test-frontend`.

## Debugging (`docs/usage/how-to/debugging.mdx`)

- `DEBUG=1` enables debug logging and LLM prompt/response file logs under `LOG_DIR` (`openhands/core/logger.py`: `llm_prompt_logger`, `llm_response_logger`); `LOG_LEVEL`, `LOG_TO_FILE`, `LOG_JSON`, `LOG_ALL_EVENTS` tune output.
- `DEBUG_RUNTIME=1` streams runtime container logs (`LogStreamer`, `openhands/runtime/utils/log_streamer.py`).
- VS Code launch configs in the docs attach to `uvicorn openhands.server.listen:app` or `openhands.core.main`.
- `keep_runtime_alive=true` keeps sandboxes for inspection; `docker exec -it openhands-runtime-<sid> bash` enters one.

## Troubleshooting map (`docs/usage/troubleshooting/troubleshooting.mdx`)

| Symptom | Source-level cause | Fix |
|---|---|---|
| "Launch docker client failed" | `docker.from_env()` in `DockerRuntime` cannot reach the daemon | Start Docker / set `DOCKER_HOST`; on Docker Desktop enable the default socket. |
| Permission error on `~/.openhands` or workspace | Files created by another uid | Set `SANDBOX_USER_ID=$(id -u)`, fix ownership, or `run_as_openhands`. |
| Linux `ConnectTimeout` | Backend in Docker cannot reach published runtime ports | Use `--add-host host.docker.internal:host-gateway` or `use_host_network`. |
| "Ports are not available" | Fixed ranges collide (`EXECUTION_SERVER_PORT_RANGE` etc.) | Free ports or restart Docker (Windows excluded ranges). |
| VS Code tab via local IP fails | `runtime_binding_address`/`vscode_port` | Set `SANDBOX_VSCODE_PORT` and publish it; set binding address. |
| Windows CLI CoreCLR / `System.Management.Automation` errors | `WindowsPowershellSession` loads PowerShell via pythonnet | Install .NET SDK and PowerShell 7 (`windows-without-wsl.mdx`). |

## Extension points summary

| Extension | Mechanism |
|---|---|
| New agent | Subclass `Agent`, `Agent.register`, or `[agent.<Name>] classpath` |
| New runtime | Subclass `Runtime`/`ActionExecutionClient`, set `runtime = "module.Class"` or add a `third_party/runtime/impl/<name>` package |
| New security analyzer | Subclass `SecurityAnalyzer`, add to `SecurityAnalyzers` |
| New condenser | Subclass `Condenser` and register a config with `Condenser.register_config` |
| New tools | MCP servers (`[mcp]`), microagent `mcp_tools`, or agent tool definitions |
| Knowledge | Microagents (global, user, org repo, repo `.openhands/microagents`) |
| Server behaviour | `OPENHANDS_CONFIG_CLS` → `ServerConfig` subclass (stores, managers, auth, monitoring) |
| Conversation validation | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |
| LLM | Any LiteLLM provider, named `[llm.<name>]` groups, `[model_routing]` routers |
| Storage mirroring | `file_store_web_hook_url`, S3/GCS file stores |
| Experiments | `openhands/experiments/experiment_manager.py` (`ExperimentManagerImpl` via `OPENHANDS_EXPERIMENT_MANAGER_CLS`) |
