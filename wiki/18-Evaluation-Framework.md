18-Evaluation Framework

# Evaluation Framework

The `evaluation/` tree is the OpenHands benchmark harness. It runs an agent on a dataset of tasks, one sandbox per instance, records the full trajectory and metrics as JSONL, and scores the results. Benchmarks are kept separate from the product code: each one lives in its own folder under `evaluation/benchmarks/` and reuses a small shared library, `evaluation/utils/shared.py`. That library handles metadata, dataset slicing, multiprocessing, retries, timeouts, and output files.

The harness drives the same core loop as the headless CLI and the [Issue Resolver](17-Issue-Resolver.md): `create_runtime()` and `run_controller()` from `openhands/core/main.py` (see [Core Execution Loop](2.1-Core-Execution-Loop.md)). It never goes through the web [Server](10-Server.md).

## Architecture overview

```mermaid
flowchart TD
    SH["benchmarks/<name>/scripts/run_infer.sh"] --> VC["utils/version_control.sh (checkout_eval_branch, get_openhands_version)"]
    SH --> PY["benchmarks/<name>/run_infer.py"]
    PY --> ARGS["get_evaluation_parser() / parse_arguments() (openhands/core/config)"]
    PY --> MM["make_metadata() -> EvalMetadata + metadata.json"]
    PY --> PD["prepare_dataset() (resume, sample, filter)"]
    PY --> RE["run_evaluation()"]
    RE --> W["_process_instance_wrapper() (retries, timeout)"]
    W --> PI["process_instance() (benchmark-specific)"]
    PI --> CFG["get_config() -> get_openhands_config_for_eval()"]
    PI --> RT["create_runtime() + runtime.connect()"]
    PI --> RC["run_controller(fake_user_response_fn)"]
    PI --> EO["EvalOutput"]
    EO --> OUT[("<eval_output_dir>/output.jsonl")]
    OUT --> EV["eval_infer.py / scripts/eval/* (scoring)"]
```

## Directory layout

| Path | Contents |
|---|---|
| `evaluation/README.md` | User guide: setup, `config.toml` LLM groups, condenser configs (`EVAL_CONDENSER`), `ENABLE_LLM_EDITOR`, benchmark list. |
| `evaluation/utils/shared.py` | Shared harness: `EvalMetadata`, `EvalOutput`, `make_metadata`, `prepare_dataset`, `run_evaluation`, `codeact_user_response`, `get_metrics`, `get_openhands_config_for_eval`, etc. |
| `evaluation/utils/version_control.sh` | Bash helpers `checkout_eval_branch`, `checkout_original_branch`, `get_openhands_version`. |
| `evaluation/utils/scripts/aggregate_token_usage.py` | Adds up token usage and cost from LLM completion log files. |
| `evaluation/utils/scripts/cleanup_remote_runtime.sh` | Lists and stops remote runtimes at `https://runtime.eval.all-hands.dev`, authenticated with `ALLHANDS_API_KEY`. |
| `evaluation/integration_tests/` | Small agent-level smoke tests (`t01`…`t07`) run through the harness. |
| `evaluation/benchmarks/<name>/` | One folder per benchmark, each with its own `run_infer.py`, `scripts/`, and README. |
| `evaluation/static/` | Images used in docs. |

### Benchmarks present

The folders under `evaluation/benchmarks/` are listed below, grouped the way `evaluation/README.md` groups them where it covers them. Folders the README does not mention are under "Other".

| Category | Folders |
|---|---|
| Software engineering | `swe_bench`, `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `humanevalfix`, `bird`, `biocoder`, `ml_bench`, `gorilla`, `toolqa`, `aider_bench`, `commit0`, `discoverybench`, `terminal_bench`, `testgeneval`, `lca_ci_build_repair`, `versicode`, `algotune` |
| Web browsing | `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation` |
| Misc. assistance | `gaia`, `gpqa`, `agent_bench`, `mint`, `EDA`, `logic_reasoning`, `scienceagentbench` |
| Real world | `the_agent_company` |

The README links Commit0 as `./benchmarks/commit0_bench/`, but the folder in the tree is `evaluation/benchmarks/commit0`.

## Core data model (`evaluation/utils/shared.py`)

```mermaid
classDiagram
    class EvalMetadata {
        +str agent_class
        +LLMConfig llm_config
        +AgentConfig agent_config
        +int max_iterations
        +str eval_output_dir
        +str start_time
        +str git_commit
        +str dataset
        +str data_split
        +dict details
        +CondenserConfig condenser_config
        +str instruction_template_name
    }
    class EvalOutput {
        +str instance_id
        +dict test_result
        +str instruction
        +EvalMetadata metadata
        +list history
        +dict metrics
        +str error
        +dict instance
    }
    class EvalException
    class EvalTimeoutException
    EvalOutput --> EvalMetadata
```

- `make_metadata(llm_config, dataset_name, agent_class, max_iterations, eval_note, eval_output_dir, data_split, details, agent_config, condenser_config)` builds the output path `<eval_output_dir>/<dataset_name>/<agent_class>/<model>_maxiter_<N>[_N_<eval_note>]`, where `:`/`@` in the model name are replaced. It creates a `logs/` subfolder and writes `metadata.json`. `git_commit` comes from `git rev-parse HEAD`. If no condenser is given, the default is `NoOpCondenserConfig()`. `instruction_template_name` is read from the `INSTRUCTION_TEMPLATE_NAME` env var.
- `EvalOutput` is the record written per instance. `test_result` is free-form: for example, SWE-bench stores `{'git_patch': ...}` at inference time and adds `report` during scoring, while integration tests store `TestResult.model_dump()`.

## Execution flow

```mermaid
sequenceDiagram
    participant Main as run_infer.py __main__
    participant Shared as utils/shared.py
    participant Pool as mp.Pool / loop
    participant PI as process_instance()
    participant RT as Runtime
    participant Ctl as run_controller()
    Main->>Shared: make_metadata(...)
    Main->>Shared: prepare_dataset(df, output_file, eval_n_limit, eval_ids, skip_num)
    Main->>Shared: run_evaluation(instances, metadata, output_file, num_workers, process_instance, max_retries, timeout_seconds)
    Shared->>Pool: imap_unordered(_process_instance_wrapper_mp) if num_workers > 1
    Pool->>PI: process_instance(instance, metadata, use_mp[, runtime_failure_count])
    PI->>PI: get_config() / reset_logger_for_multiprocessing()
    PI->>RT: create_runtime(config) + runtime.connect()
    PI->>RT: initialize_runtime() (benchmark setup)
    PI->>Ctl: run_controller(config, MessageAction(instruction), runtime, fake_user_response_fn)
    Ctl-->>PI: State
    PI->>RT: complete_runtime() / verify (benchmark-specific)
    PI->>RT: runtime.close()
    PI-->>Shared: EvalOutput
    Shared->>Shared: update_progress(): append JSON line, tqdm
    Shared->>Shared: check_maximum_retries_exceeded()
```

### Dataset preparation and resume

`prepare_dataset()` requires an `instance_id` column. Any IDs already in `output_file` are skipped, so you can resume an interrupted run by re-running the same command. Instances are selected in this order of precedence:

1. `eval_ids`: an explicit list. Each ID is cast to the dtype of the `instance_id` column.
2. `skip_num`: drop the first N rows, then optionally sample.
3. `eval_n_limit`: a random sample without replacement using `random_state=42`, so the same subset comes out every time.

NumPy arrays and `pd.Timestamp` values in each row are converted so they can be serialized to JSON.

### Retries, timeouts, fatal errors

`_process_instance_wrapper()` runs `process_instance_func` up to `max_retries` times (default 5). It sleeps 5 seconds between attempts.

| Mechanism | Behavior |
|---|---|
| `timeout(seconds)` context manager | Uses `SIGALRM` to raise `EvalTimeoutException`. The wrapper returns an `EvalOutput` with `error='Timeout after N seconds'` and does not retry. |
| `runtime_failure_count` | Passed to `process_instance_func` only if its signature has that parameter. It goes up when `is_fatal_runtime_error()` matches the error string (`AgentRuntimeTimeoutError`, `AgentRuntimeUnavailableError`, `AgentRuntimeDisconnectedError`, `AgentRuntimeNotFoundError`). SWE-bench uses it to multiply `remote_runtime_resource_factor` by `2**runtime_failure_count`, capped at 8. |
| `is_fatal_evaluation_error()` | Checks `state.last_error` for runtime and connection exception names. Benchmarks raise `EvalException` on a match so the wrapper retries. |
| `EVAL_SKIP_MAXIMUM_RETRIES_EXCEEDED` | If `true`, an instance that runs out of retries is logged with `log_skipped_maximum_retries_exceeded()` and skipped. Otherwise the wrapper raises `RuntimeError` and the evaluation stops. `check_maximum_retries_exceeded()` lists skipped instances at the end of the run. |

`KeyboardInterrupt` triggers `cleanup()`, which terminates the child processes.

### Simulated user

`codeact_user_response(state, encapsulate_solution=False, try_parse=None)` is the standard `fake_user_response_fn`. When the agent sends a message and waits for input, this function replies by telling it to keep working, finish when done, and never ask for human help. It can also ask for the answer inside `<solution>` tags. If `try_parse` finds an answer in the last action, it returns `/exit`. Once two or more user messages exist, it adds instructions for how to give up. Benchmarks map agent classes to response functions, for example `AGENT_CLS_TO_FAKE_USER_RESPONSE_FN = {'CodeActAgent': codeact_user_response}` in SWE-bench, or `FAKE_RESPONSES` in the integration tests. See [Agent Controller](4-Agent-Controller.md) for how the controller calls this function.

### Configuration helpers

`get_default_sandbox_config_for_eval()` returns a `SandboxConfig` tuned for remote or batch use:

| Field | Value |
|---|---|
| `use_host_network` | `False` |
| `timeout` | `300` |
| `api_key` | env `ALLHANDS_API_KEY` |
| `remote_runtime_api_url` | env `SANDBOX_REMOTE_RUNTIME_API_URL` |
| `runtime_startup_env_vars` | `{'NO_CHANGE_TIMEOUT_SECONDS': '30'}` |
| `keep_runtime_alive` | `False` |
| `remote_runtime_init_timeout` / `remote_runtime_api_timeout` | `3600` / `120` |
| `remote_runtime_enable_retries` | `True` |
| `remote_runtime_class` | `'sysbox'` |

`get_openhands_config_for_eval(metadata, sandbox_config, runtime, max_iterations, default_agent, enable_browser, workspace_base, workspace_mount_path)` builds an `OpenHandsConfig` with these values:

- `runtime`: env `RUNTIME`, default `docker`
- `default_agent`: from metadata, else `CodeActAgent`
- `max_iterations`: from metadata, else 50
- `run_as_openhands=False`
- `file_store='local'`
- `file_store_path`: `<cwd>/.eval_sessions`

The other helpers are listed below. See [Configuration System](3-Configuration-System.md) and [LLM Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md) for the underlying classes.

| Helper | Purpose |
|---|---|
| `update_llm_config_for_completions_logging()` | If `llm_config.log_completions` is set, points `log_completions_folder` at `<eval_output_dir>/llm_completions/<instance_id>`. |
| `get_metrics(state)` | Prefers `state.conversation_stats.get_combined_metrics()` and falls back to `state.metrics`. Adds `metrics['condenser'] = get_condensation_metadata(state)`. See [Function Calling, Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md) and [Memory and Context Condensation](8-Memory-and-Context-Condensation.md). |
| `compatibility_for_eval_history_pairs()` | Rebuilds `(action, observation)` dict pairs from the event history for older output formats. |
| `reset_logger_for_multiprocessing()` | Sends each instance's log to `infer_logs/instance_<id>.log`. The console shows only warnings and above. |
| `assert_and_raise()` | Raises `EvalException` when a condition fails. |

### Command-line arguments

Benchmarks call `get_evaluation_parser()` (`openhands/core/config/arg_utils.py`) or `parse_arguments()` (`openhands/core/config/utils.py`). Both include the common headless flags (`--llm-config`, `--agent-config`, `--config-file`, …) and add the evaluation arguments:

| Flag | Default |
|---|---|
| `--eval-output-dir` | `evaluation/evaluation_outputs/outputs` |
| `--eval-n-limit` | `None` |
| `--eval-num-workers` | `4` |
| `--eval-note` | `None` |
| `--eval-ids` | `None` (comma-separated) |
| `--agent-cls`, `--max-iterations`, `--max-budget-per-task` | `None` |

`--llm-config` names a `[llm.<group>]` section in `config.toml`. The README states that only the LLM section of `config.toml` is used during evaluation. Each benchmark's `get_config()` sets everything else.

### Version pinning (`version_control.sh`)

`run_infer.sh` scripts take a `COMMIT_HASH` argument. `checkout_eval_branch` checks out that OpenHands revision but restores the current `evaluation/` folder with `git checkout $current_branch -- evaluation`. A `trap ... EXIT` switches back to the original branch afterwards. The script aborts if there are uncommitted changes. `get_openhands_version` sets `OPENHANDS_VERSION=v<openhands.get_version()>`. Scripts usually pass this as `--eval-note`, so the output folder name records the agent version.

## Case study: SWE-bench (`evaluation/benchmarks/swe_bench`)

SWE-bench is the most fully developed benchmark in the tree. Inference (`run_infer.py`) and scoring (`eval_infer.py`) are separate steps, because the agent may have changed the environment or the test cases during inference.

```mermaid
flowchart LR
    A["scripts/run_infer.sh MODEL_CONFIG COMMIT AGENT LIMIT MAX_ITER WORKERS DATASET SPLIT N_RUNS MODE"] --> B["run_infer.py"]
    B --> C["load_dataset(--dataset, --split)"]
    C --> D["set_dataset_type(): SWE-bench / SWE-Gym / SWE-bench-Live / SWE-rebench / Multimodal"]
    D --> E["filter_dataset(): config.toml selected_ids, SKIP_IDS"]
    E --> F["process_instance(): per-instance image, run agent, complete_runtime() -> git_patch"]
    F --> G[("output.jsonl (test_result.git_patch)")]
    G --> H["scripts/eval_infer.sh -> eval_infer.py"]
    H --> I["swebench.harness make_test_spec / get_eval_report"]
    I --> J[("test_result.report.resolved")]
```

Notable details from `run_infer.py`:

- **Per-instance image:** `get_instance_docker_image()` picks an image name for each instance. For datasets other than SWE-Gym it uses the official images (`docker.io/swebench/`, `docker.io/starryzhang/` for SWE-bench-Live, `docker.io/swerebench/` for SWE-rebench). Otherwise it uses `EVAL_DOCKER_IMAGE_PREFIX`, default `docker.io/xingyaoww/`. The image is set as `sandbox.base_container_image`, so the runtime builder layers the OpenHands runtime on top ([Runtime Image Builder](9.3-Runtime-Image-Builder.md)).
- **Agent config:** `enable_jupyter=False`, `enable_browsing=RUN_WITH_BROWSING`, `enable_llm_editor=ENABLE_LLM_EDITOR`, `enable_mcp=False`, `enable_prompt_extensions=False`, plus `condenser` and `model_routing` (from `get_model_routing_config_arg()`). An optional `draft_editor` LLM config is loaded too.
- **LLM config:** `log_completions=True` and `modify_params=False`, so results are reproducible.
- **Modes:** `--mode` is `swe`, `swt`, or `swt-ci` (the `BenchMode` literal). It is recorded in `metadata.details`.
- **Per-instance timeout:** 8 hours. `max_retries=5`.
- **Iterative mode:** when `ITERATIVE_EVAL_MODE=true`, the run repeats up to `ITERATIVE_EVAL_MODE_MAX_ATTEMPTS` times (default 3). After each attempt, `AgentFinishedCritic` (`openhands/critic/finish_critic.py`) decides which instances failed, and only those run again. Each attempt writes `output.critic_attempt_<k>.jsonl`. If temperature is 0, attempts after the first set it to 0.1.

| Env var | Effect |
|---|---|
| `USE_HINT_TEXT` | Include the dataset hint text in the instruction. |
| `RUN_WITH_BROWSING` | Enable the browser and browsing tools. |
| `ENABLE_LLM_EDITOR` | Use the LLM-based draft editor (`[llm.draft_editor]`). |
| `EVAL_CONDENSER` | Name of a `[condenser.<name>]` config. The default is NoOp. |
| `EVAL_DOCKER_IMAGE_PREFIX` | Image registry prefix for non-official images. |
| `SKIP_IDS` | Comma-separated instance IDs to exclude. |
| `ITERATIVE_EVAL_MODE`, `ITERATIVE_EVAL_MODE_MAX_ATTEMPTS` | Critic-driven reruns. |
| `RUNTIME` | Runtime type (`docker`, `remote`, …). See [Runtime Implementations](9.1-Runtime-Implementations.md). |

`eval_infer.py` reads `--input-file` (an `output.jsonl`) and uses the fields `instance_id`, `model_patch`, and `test_result`. It imports the grading functions from `swebench.harness`, or from `swegym.harness` when the dataset is SWE-Gym. For each instance it copies the generated `eval.sh` into a runtime, applies the patch, runs the tests in the background with a 30-minute limit, and fills in `test_result['report']` (`resolved`, `failed_apply_patch`, `test_timeout`, `error_eval`, `empty_generation`). Other helpers under `scripts/eval/` include `summarize_outputs.py`, `convert_oh_output_to_swe_json.py`, and `update_output_with_eval.py`.

## Integration tests (`evaluation/integration_tests`)

According to its README, this suite used to run in CI. It was moved to nightly evaluation once LLM-based editing meant the tests needed real LLM access.

```mermaid
classDiagram
    class BaseIntegrationTest {
        <<abstract>>
        +str INSTRUCTION
        +initialize_runtime(runtime)$
        +verify_result(runtime, histories)$ TestResult
    }
    class TestResult {
        +bool success
        +str reason
    }
    BaseIntegrationTest <|-- t01_fix_simple_typo_Test
    BaseIntegrationTest <|-- t05_simple_browsing_Test
    BaseIntegrationTest ..> TestResult
```

- Each test is a file `tests/tXX_name.py` that defines a class named `Test`, subclassing `BaseIntegrationTest` (`tests/base.py`). `load_integration_tests()` picks up files that start with `t` and end with `.py`. `process_instance` loads each one with `importlib`.
- Current tests: `t01_fix_simple_typo`, `t02_add_bash_hello`, `t03_jupyter_write_file`, `t04_git_staging`, `t05_simple_browsing`, `t06_github_pr_browsing`, `t07_interactive_commands`.
- `get_config()` turns on `enable_jupyter` and `enable_browsing`, sets `sandbox.platform='linux/amd64'` and `debug=True`, and runs the agent from the `INSTRUCTION` string.
- After the run, `run_infer.py` logs the success rate, sums cost from `metrics['costs']`, and writes `report.md` to the output directory.
- To run: `./evaluation/integration_tests/scripts/run_infer.sh [model_config] [git-version] [agent] [eval_limit] [max_iterations] [num_workers] [eval_ids]`. The script calls `poetry run python evaluation/integration_tests/run_infer.py --agent-cls ... --llm-config ... --max-iterations ${MAX_ITERATIONS:-10} ...`. The README's usage line lists `[eval-num-workers]` as the fifth positional argument, but the script reads `$5` as `MAX_ITERATIONS` and `$6` as `NUM_WORKERS`.

## Adding a benchmark (extension points)

The pattern below is how existing benchmarks are written, and what the harness expects:

1. Create `evaluation/benchmarks/<name>/run_infer.py`. Load the data into a `pd.DataFrame` that has a unique `instance_id` column.
2. Write `get_config(instance, metadata)` using `get_default_sandbox_config_for_eval()` and `get_openhands_config_for_eval()`. Set `base_container_image` if the task needs a custom environment.
3. Write `process_instance(instance, metadata, reset_logger=True[, runtime_failure_count=0]) -> EvalOutput`. It should: create the runtime, set it up, call `run_controller` with a `fake_user_response_fn`, collect results (a patch, a parsed answer from the last `MessageAction`, or a check run inside the runtime), close the runtime, and return an `EvalOutput`.
4. In `__main__`: parse args with `get_evaluation_parser()`, get the LLM config with `get_llm_config_arg()`, then call `make_metadata()`, `prepare_dataset()`, and `run_evaluation()`.
5. Add `scripts/run_infer.sh` that sources `evaluation/utils/version_control.sh`, plus a README.
6. To evaluate a new agent, register it in `openhands/agenthub` ([Agents](6-Agents.md)) and pass its name with `--agent-cls`. SWE-bench resolves it with `openhands.agenthub.Agent.get_cls(args.agent_cls)`.

Per the README, raw data and run outputs are not stored in the repository. Results are published to the Hugging Face space `OpenHands/evaluation`.

## Key source files

| File | Key symbols |
|---|---|
| `evaluation/utils/shared.py` | `EvalMetadata`, `EvalOutput`, `EvalException`, `make_metadata`, `prepare_dataset`, `run_evaluation`, `_process_instance_wrapper`, `codeact_user_response`, `get_metrics`, `get_default_sandbox_config_for_eval`, `get_openhands_config_for_eval`, `is_fatal_evaluation_error` |
| `evaluation/utils/version_control.sh` | `checkout_eval_branch`, `get_openhands_version` |
| `evaluation/integration_tests/run_infer.py` | `get_config`, `process_instance`, `load_integration_tests` |
| `evaluation/integration_tests/tests/base.py` | `BaseIntegrationTest`, `TestResult` |
| `evaluation/benchmarks/swe_bench/run_infer.py` | `get_instance_docker_image`, `get_config`, `initialize_runtime`, `complete_runtime`, `process_instance`, `filter_dataset` |
| `evaluation/benchmarks/swe_bench/eval_infer.py` | `process_instance` (scoring), `process_git_patch` |
| `openhands/core/config/arg_utils.py` | `get_evaluation_parser` |
| `openhands/critic/finish_critic.py` | `AgentFinishedCritic` |
| `evaluation/README.md` | Benchmark catalogue and config guide |
