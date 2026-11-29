19-Evaluation
# Evaluation

Directory: `evaluation/`

The evaluation framework measures agents and LLMs on public benchmarks. It drives the core library programmatically: each benchmark instance gets its own runtime and a headless `run_controller` run, with configuration and trajectories captured.

## Benchmarks

`evaluation/benchmarks/` contains about 30 harnesses, including:

| Domain | Benchmarks |
|--------|-----------|
| Software engineering | `swe_bench` (SWE-bench, SWE-Gym, SWE-bench-Live, SWE-rebench, interactive variants), `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `commit0`, `testgeneval`, `lca_ci_build_repair`, `humanevalfix`, `aider_bench`, `biocoder`, `versicode`, `algotune` |
| Web browsing | `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation` |
| General assistance | `gaia`, `gpqa`, `mint`, `agent_bench`, `the_agent_company`, `toolqa`, `EDA`, `logic_reasoning`, `discoverybench`, `scienceagentbench`, `ml_bench`, `bird`, `gorilla`, `terminal_bench` |

Each benchmark typically provides `run_infer.py` (inference), `eval_infer.py` (scoring), `scripts/run_infer.sh`, and a README.

## Harness architecture

```mermaid
flowchart TD
    S["scripts/run_infer.sh MODEL_CONFIG COMMIT AGENT LIMIT MAX_ITER WORKERS DATASET SPLIT"] --> RI["run_infer.py"]
    RI --> MD["make_metadata(llm_config, dataset, agent, max_iter, condenser) -> EvalMetadata"]
    RI --> PD["prepare_dataset(): filter done / selected IDs"]
    PD --> RE["run_evaluation(dataset, metadata, output_file, num_workers, process_instance)"]
    RE --> PI["process_instance(instance) (per worker, retries)"]
    PI --> CFG["get_openhands_config_for_eval(sandbox image per instance)"]
    CFG --> CR["create_runtime(config) + connect"]
    CR --> INIT["initialize_runtime(): copy repo/data, env setup"]
    INIT --> RC["run_controller(config, MessageAction(instruction), runtime, fake_user_response_fn)"]
    RC --> CMP["complete_runtime(): collect git patch / answers"]
    CMP --> OUT["EvalOutput -> output.jsonl"]
    OUT --> EV["eval_infer.py: score"]
```

Shared utilities live in `evaluation/utils/shared.py`:
- `EvalMetadata` (agent class, LLM config, agent config, max iterations, output dir, git commit, dataset, condenser config, ...) and `EvalOutput` (instance ID, test result, instruction, history, metrics, error).
- `make_metadata`, `prepare_dataset`, `run_evaluation` (multiprocess with progress and retries), `reset_logger_for_multiprocessing`.
- `codeact_user_response`: a fake user that tells the agent to continue or finish. The resolver reuses it.
- `get_default_sandbox_config_for_eval`, `get_openhands_config_for_eval`, `get_metrics(state)`, `is_fatal_evaluation_error`.

## Configuring evaluation

- Only the `[llm.*]` sections of `config.toml` are used. The harness passes the LLM config name, for example `llm.eval_gpt4_1106_preview`.
- Condensers can be selected by name (`EVAL_CONDENSER=summarizer_for_eval`), referring to `[condenser.<name>]` sections.
- Most benchmarks support `RUNTIME=remote` for scaling with the remote runtime API.
- `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, and `--eval-ids` come from the shared argument parser (`core/config/arg_utils.py`).

## Integration tests

`evaluation/integration_tests/` holds end-to-end agent tests (`t01_fix_simple_typo`, `t02_add_bash_hello`, `t03_jupyter_write_file`, `t04_git_staging`, `t05_simple_browsing`, `t06_github_pr_browsing`, `t07_interactive_commands`). Each subclasses `BaseIntegrationTest` with `INSTRUCTION`, `initialize_runtime(runtime)`, and `verify_result(runtime, histories) -> TestResult`. They run as nightly evaluations because they need a real LLM.

## Unit and runtime tests

Repository tests live in `tests/`:
- `tests/unit/`: fast tests for config, controller, events, LLM, memory, server, and more.
- `tests/runtime/`: tests against real runtimes (bash, IPython, ACI edit, browsing, MCP, microagents, env vars, replay with trajectories in `tests/runtime/trajs`).
- `tests/e2e/`: Playwright-driven UI tests (conversation, settings, multi-conversation resume, local runtime).
