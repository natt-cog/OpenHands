19-Evaluation and Testing

# Evaluation and Testing

OpenHands has two kinds of quality checks:

1. **Evaluation** (`evaluation/`) runs agents against benchmarks (SWE-bench, GAIA, WebArena and others) and a small set of LLM-driven integration tests, using the headless agent loop. It measures how well the agent performs.
2. **Testing** checks that the code is correct. Python tests are in `tests/unit`, `tests/runtime` and `tests/e2e`, plus `enterprise/tests/unit`. Frontend tests use Vitest and Playwright in `frontend/`.

Related pages: [Core Agent Loop](2.1-Core-Agent-Loop.md), [Entry Points and Running Modes](1.2-Entry-Points-and-Running-Modes.md), [Runtime Implementations](8.3-Runtime-Implementations.md), [Frontend](16-Frontend.md).

## Evaluation harness

### Layout

| Path | Purpose |
|------|---------|
| `evaluation/README.md` | Setup, LLM and condenser configuration, list of benchmarks |
| `evaluation/utils/shared.py` | Shared harness: `EvalMetadata`, `EvalOutput`, `make_metadata`, `prepare_dataset`, `run_evaluation`, `codeact_user_response`, `get_openhands_config_for_eval`, `get_default_sandbox_config_for_eval`, `get_metrics`, `is_fatal_evaluation_error`, `reset_logger_for_multiprocessing`, `update_llm_config_for_completions_logging` |
| `evaluation/utils/version_control.sh` | Checks out a specific git commit for reproducible runs |
| `evaluation/utils/scripts/` | `aggregate_token_usage.py`, `cleanup_remote_runtime.sh` |
| `evaluation/benchmarks/<name>/` | One folder per benchmark: `run_infer.py`, `scripts/run_infer.sh`, often `eval_infer.py` and a README |
| `evaluation/integration_tests/` | Agent-level integration tests (`run_infer.py`, `tests/t0*.py`, `scripts/run_infer.sh`) |
| `evaluation/static/` | Images used by the docs |

### Benchmarks

`evaluation/benchmarks/` contains: `EDA`, `agent_bench`, `aider_bench`, `algotune`, `biocoder`, `bird`, `browsing_delegation`, `commit0`, `discoverybench`, `gaia`, `gorilla`, `gpqa`, `humanevalfix`, `lca_ci_build_repair`, `logic_reasoning`, `miniwob`, `mint`, `ml_bench`, `multi_swe_bench`, `nocode_bench`, `scienceagentbench`, `swe_bench`, `terminal_bench`, `testgeneval`, `the_agent_company`, `toolqa`, `versicode`, `visual_swe_bench`, `visualwebarena` and `webarena`.

`swe_bench` is the largest. It contains `run_infer.py` (functions `get_instruction`, `get_instance_docker_image`, `get_config`, `initialize_runtime`, `complete_runtime`, `process_instance`, `filter_dataset`), `eval_infer.py` (scores the patches), `run_infer_interact.py`, `run_localize.py` / `loc_eval`, `binary_patch_utils.py`, `live_utils.py`, prompt templates, and scripts for SWE-Gym, SWE-bench-Live, SWE-rebench, SWT-bench and Multimodal. It has its own docs (`SWE-Gym.md`, `SWE-Interact.md`, `SWE-bench-Live.md`, `SWE-rebench.md`).

### The `run_infer.py` pattern

Every benchmark follows the same structure on top of `evaluation/utils/shared.py`:

```mermaid
flowchart TD
    A["get_evaluation_parser().parse_args()"] --> B["get_llm_config_arg(--llm-config)"]
    B --> C["make_metadata(...) writes metadata.json"]
    C --> D["load dataset into pandas DataFrame"]
    D --> E["prepare_dataset(df, output.jsonl, eval_n_limit, eval_ids)"]
    E --> F["run_evaluation(df, metadata, output_file, num_workers, process_instance)"]
    F --> G["process_instance(instance, metadata)"]
    G --> H["get_config: get_openhands_config_for_eval"]
    H --> I["create_runtime + initialize_runtime"]
    I --> J["run_controller(initial MessageAction, fake_user_response_fn)"]
    J --> K["complete_runtime: collect result, e.g. git diff"]
    K --> L["EvalOutput appended to output.jsonl"]
    L --> M["eval_infer.py / scoring script"]
```

- **Arguments.** `get_evaluation_parser()` in `openhands/core/config/arg_utils.py` adds `--agent-cls`, `--llm-config`, `--max-iterations`, `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids` and `--config-file` to the common arguments. Only the `[llm.*]` sections of `config.toml` are used. Condensers can be chosen with `EVAL_CONDENSER=<name>` pointing to a `[condenser.<name>]` section (see [Condensers](7.2-Condensers.md)).
- **`make_metadata`** builds the output folder `<eval_output_dir>/<dataset>/<agent>/<model>_maxiter_<n>[_N_<note>]`, creates a `logs/` subfolder, records the git commit, and writes `metadata.json`.
- **`prepare_dataset`** requires an `instance_id` column. It skips IDs already in `output.jsonl` (so runs can resume), then applies `eval_ids`, `eval_n_limit` and `skip_num`.
- **`run_evaluation`** uses a `multiprocessing.Pool` when `num_workers > 1`. Each instance goes through `_process_instance_wrapper`, which retries up to `max_retries` times (default 5), handles timeouts (`EvalTimeoutException`), and resets the logger per process. Results are appended to `output.jsonl` by `update_progress`. `check_maximum_retries_exceeded` and `log_skipped_maximum_retries_exceeded` record instances that kept failing.
- **`EvalOutput`** fields: `instance_id`, `test_result` (benchmark-specific), `instruction`, `metadata`, `history`, `metrics`, `error`, `instance`.
- **`get_openhands_config_for_eval`** builds a standard `OpenHandsConfig`: runtime from `RUNTIME` (default `docker`), agent and max iterations taken from metadata, browser off by default. **`get_default_sandbox_config_for_eval`** sets `timeout=300`, `use_host_network=False`, `remote_runtime_api_url` from `SANDBOX_REMOTE_RUNTIME_API_URL`, `api_key` from `ALLHANDS_API_KEY`, `keep_runtime_alive=False`, `remote_runtime_class='sysbox'`, and `runtime_startup_env_vars={'NO_CHANGE_TIMEOUT_SECONDS': '30'}`. Large runs therefore usually use the remote runtime (see [Runtime Implementations](8.3-Runtime-Implementations.md)).
- **`codeact_user_response`** is the default `fake_user_response_fn`. It tells the agent to keep working without human help, and can stop early when a `try_parse` callback finds an answer. The [Issue Resolver](14-Issue-Resolver.md) uses a copy of it.
- **`update_llm_config_for_completions_logging`** enables `log_completions` and sets a folder per instance, so raw LLM calls can be inspected.

### Integration tests (`evaluation/integration_tests/`)

These tests check end-to-end agent behavior with a real LLM:

- `tests/base.py` defines `BaseIntegrationTest` (with an `INSTRUCTION` class attribute, and the class methods `initialize_runtime(runtime)` and `verify_result(runtime, histories) -> TestResult(success, reason)`).
- Test cases: `t01_fix_simple_typo`, `t02_add_bash_hello`, `t03_jupyter_write_file`, `t04_git_staging`, `t05_simple_browsing`, `t06_github_pr_browsing`, `t07_interactive_commands`.
- `run_infer.py`: `load_integration_tests()` collects the test modules into a DataFrame, and `process_instance` creates a runtime, calls `initialize_runtime`, runs `run_controller`, then calls `verify_result`. A `report.md` is written to the output folder.
- `scripts/run_infer.sh MODEL_CONFIG COMMIT AGENT EVAL_LIMIT MAX_ITER NUM_WORKERS EVAL_IDS EVAL_NOTE`. CI (`.github/workflows/integration-runner.yml`) runs it for CodeActAgent with several models and for `VisualBrowsingAgent` on the browsing tests.

`.github/workflows/run-eval.yml` starts larger benchmark runs from CI.

## Python test suites

### Configuration

- `pytest.ini` (repository root): `addopts = -p no:warnings`, `asyncio_mode = auto`, `asyncio_default_fixture_loop_scope = function`.
- `tests/e2e/pytest.ini`: `testpaths = tests/e2e`, `timeout = 300`.
- Dependencies come from the Poetry `test` and `dev` groups. `make install-python-dependencies` runs `poetry install --with dev,test,runtime`.
- CI (`.github/workflows/py-tests.yml`) runs `PYTHONPATH=".:$PYTHONPATH" poetry run pytest --forked -n auto -svv ./tests/unit` (pytest-xdist and pytest-forked), plus `TEST_RUNTIME=cli pytest tests/runtime/test_bash.py`, and Windows jobs (`tests/unit/runtime/utils/test_windows_bash.py`, and `TEST_RUNTIME=local` for `test_bash.py`). Enterprise unit tests also run in this workflow.

### `tests/unit/`

Fast, isolated tests. The folders mirror the package layout:

| Folder | Covers |
|--------|--------|
| `agenthub/` | Agents, function calling, prompt caching, browsing agent |
| `cli/` | CLI commands, TUI, settings, setup flow, aliases, pause/resume, vi mode, VS Code extension (see [CLI](15-CLI.md)) |
| `controller/` | `AgentController`, delegation, stuck detection, state |
| `core/` | Config loading, logger, message, schema |
| `events/` | Action/observation serialization, `EventStream`, nested event store |
| `integrations/` | GitHub, GitLab and Bitbucket services, provider immutability |
| `llm/` | `LLM`, async completion, retries, function-calling converter, model features |
| `mcp/` | MCP clients, timeouts, error collector |
| `memory/` | Conversation memory, condensers, `View` |
| `microagent/` | Microagent loading |
| `resolver/` | Issue handler factory, patch application, `resolve_issue`, GitHub and GitLab handlers |
| `runtime/` | Builder, runtime implementations, plugins, git hooks and tokens, utils (including Windows bash) |
| `security/` | Security analyzers |
| `server/` | Conversation managers, routes, sessions, middleware, socket events, OpenAPI schema |
| `storage/` | Conversation/settings stores, batched web hook file store |
| `utils/` | Async utils, import utils, prompt manager, shutdown listener, circular imports |
| `frontend/test_translation_completeness.py` | Checks that every i18n key in `frontend/src/i18n/translation.json` has all languages |
| `evaluation/` | Eval file store path |
| top level | `test_llm_registry.py`, `test_conversation_stats.py`, `test_conversation_summary.py`, `test_state_metrics_exposure.py` |

### `tests/runtime/`

These tests start real sandboxes. The runtime is chosen by `TEST_RUNTIME` in `tests/runtime/conftest.py` (`get_runtime_classes`):

| `TEST_RUNTIME` | Runtime class |
|----------------|---------------|
| `docker` / `eventstream` (default) | `DockerRuntime` |
| `local` | `LocalRuntime` |
| `remote` | `RemoteRuntime` |
| `cli` | `CLIRuntime` |

Other variables: `RUN_AS_OPENHANDS` (default true), `SANDBOX_USER_ID`, `SANDBOX_BASE_CONTAINER_IMAGE` / runtime image. `_load_runtime(temp_dir, runtime_cls, run_as_openhands, enable_auto_lint, base_container_image, browsergym_eval_env, use_workspace, force_rebuild_runtime, runtime_startup_env_vars, docker_runtime_kwargs, ...)` builds a config and connects the runtime. `_close_test_runtime` tears it down.

Test files: `test_bash.py`, `test_ipython.py`, `test_aci_edit.py` (file editor), `test_llm_based_edit.py`, `test_browsing.py`, `test_browsergym_envs.py`, `test_mcp_action.py`, `test_microagent.py`, `test_env_vars.py`, `test_setup.py`, `test_replay.py` (with trajectories in `trajs/`), `test_runtime_resource.py`, `test_docker_images.py`, `test_glob_and_grep.py`, `test_port_locking_fix.py`, `test_stress_remote_runtime.py`. CI runs them in `.github/workflows/ghcr-build.yml` against the newly built runtime images, using `pytest-xdist` and `pytest-rerunfailures`. See [Action Execution Server](8.2-Action-Execution-Server.md) and [Runtime Plugins](8.5-Runtime-Plugins.md) for the code under test.

### `tests/e2e/`

These are browser-level tests of the full app, written with Playwright for Python (`pytest-playwright`). Files: `test_conversation.py`, `test_settings.py`, `test_browsing_catchphrase.py`, `test_multi_conversation_resume.py`, `test_local_runtime.py`, plus `check_playwright.py` and `conftest.py`. The options `--base-url` (default `http://localhost:12000`), `--headless`/`--no-headless` and `--slow-mo` are available. They require `GITHUB_TOKEN`, `LLM_MODEL` and `LLM_API_KEY`. CI: `.github/workflows/e2e-tests.yml`.

### Other Python tests

- `tests/test_fileops.py`: file operation helpers.
- `enterprise/tests/unit/`: SaaS components (conversation managers, `SaasUserAuth`, stores, token manager, billing and Stripe, callback processors, integrations, solvability). See [Enterprise Server](18-Enterprise-Server.md).

## Frontend tests

| Command | Tool | Location |
|---------|------|----------|
| `npm test` (`vitest run`) | Vitest + jsdom + Testing Library | `frontend/__tests__/` (`api`, `components`, `context`, `hooks`, `routes`, `services`, `utils`, `i18n`) and `frontend/src/**/__tests__` |
| `npm run test:coverage` | Vitest with v8 coverage | Reports in `frontend/coverage/` |
| `npm run test:e2e` | Playwright (`frontend/playwright.config.ts`) | `frontend/tests/*.spec.ts` |

`vite.config.ts` configures Vitest (`environment: "jsdom"`, `setupFiles: ["vitest.setup.ts"]`, and `tests/` excluded). `frontend/test-utils.tsx` provides render helpers with the Redux store, a `QueryClient` and the router. API calls are mocked with MSW (`src/mocks/node.ts`). CI: `.github/workflows/fe-unit-tests.yml`. `openhands-ui/` has its own Vitest and Storybook setup.

## Makefile targets

| Target | Action |
|--------|--------|
| `make build` | Checks dependencies, installs Python and frontend dependencies, installs pre-commit hooks, builds the frontend |
| `make install-python-dependencies` | `poetry install --with dev,test,runtime` (plus Playwright unless `INSTALL_PLAYWRIGHT=0`) |
| `make lint`, `lint-backend`, `lint-frontend` | pre-commit (ruff, mypy) and frontend lint |
| `make test` | Runs `make test-frontend` (`cd frontend && npm run test`) |
| `make start-backend`, `start-frontend`, `run` | Development servers |

Python tests are run directly with `poetry run pytest ...`. The Makefile has no target for them.

## Writing tests and adding benchmarks

- **New benchmark:** create `evaluation/benchmarks/<name>/run_infer.py`. Load the dataset into a DataFrame with an `instance_id` column, and write `process_instance(instance, metadata, reset_logger) -> EvalOutput` using `get_openhands_config_for_eval`, `create_runtime` and `run_controller`. Call `make_metadata`, `prepare_dataset` and `run_evaluation`. Add `scripts/run_infer.sh` and a scoring script.
- **New integration test:** add `evaluation/integration_tests/tests/tNN_<name>.py` with a `Test` class that subclasses `BaseIntegrationTest`.
- **New agent:** register it in `openhands/agenthub` (see [Agents](5-Agents.md)) and pass `--agent-cls`.
