7-Evaluation Harness
# Evaluation Harness

`evaluation/` runs OpenHands agents against benchmarks headlessly and scores the results. Every benchmark follows the same pattern built on [`run_controller`](6.3-CLI-and-Headless-Mode.md) and `evaluation/utils/shared.py`.

```mermaid
flowchart LR
    DS["Dataset (HF / local)"] --> PD["prepare_dataset() (limit, filter, skip finished)"]
    PD --> RE["run_evaluation(dataset, metadata, output_file, num_workers, process_instance)"]
    RE -->|"per instance (multiprocessing)"| PI["process_instance()"]
    PI --> RT["create_runtime + initialize_runtime()"]
    PI --> RC["run_controller(config, MessageAction(instruction), fake_user_response_fn)"]
    PI --> CR["complete_runtime() (e.g. git diff)"]
    PI --> EO["EvalOutput (instance_id, test_result, history, metrics, error)"]
    EO --> OUT["output.jsonl"]
    OUT --> EV["benchmark-specific eval (e.g. eval_infer.py)"]
    EV --> REP["report / scores"]
```

## Shared utilities (`evaluation/utils/shared.py`)

| Symbol | Purpose |
| --- | --- |
| `EvalMetadata` | `agent_class`, `llm_config`, `agent_config`, `max_iterations`, `eval_output_dir`, `start_time`, `git_commit`, `dataset`, `data_split`, `details`, `condenser_config`, `instruction_template_name` |
| `EvalOutput` | `instance_id`, `test_result`, `instruction`, `metadata`, `history`, `metrics`, `error`, `instance` |
| `make_metadata()` | Builds metadata and the output directory (`<benchmark>/<model>/<agent>_maxiter_<n>_<note>`) |
| `prepare_dataset()` | Applies `--eval-n-limit` / `--eval-ids`, skips instances already in `output.jsonl` |
| `run_evaluation()` | Runs instances with a process pool, retries (`max_retries=5`), timeouts, progress, and appends to `output.jsonl` |
| `codeact_user_response()` | Fake user reply that tells the agent to continue or finish |
| `is_fatal_evaluation_error()`, `is_fatal_runtime_error()` | Decide whether to retry an instance |
| `get_metrics()`, `get_default_sandbox_config_for_eval()`, `get_openhands_config_for_eval()` | Shared config/metrics helpers |

Benchmarks usually run with `RemoteRuntime` or Docker and pick LLM configs by name from `config.toml` (`[llm.<name>]`).

## Benchmarks (`evaluation/benchmarks/`)

`EDA`, `agent_bench`, `aider_bench`, `algotune`, `biocoder`, `bird`, `browsing_delegation`, `commit0`, `discoverybench`, `gaia`, `gorilla`, `gpqa`, `humanevalfix`, `lca_ci_build_repair`, `logic_reasoning`, `miniwob`, `mint`, `ml_bench`, `multi_swe_bench`, `nocode_bench`, `scienceagentbench`, `swe_bench`, `terminal_bench`, `testgeneval`, `the_agent_company`, `toolqa`, `versicode`, `visual_swe_bench`, `visualwebarena`, `webarena`.

## Subpages

- [7.1 SWE-Bench Pipeline](7.1-SWE-Bench-Pipeline.md)
- [7.2 Other Benchmarks & Shared Utilities](7.2-Other-Benchmarks-and-Shared-Utilities.md)
- [7.3 Integration Tests Suite](7.3-Integration-Tests-Suite.md)
