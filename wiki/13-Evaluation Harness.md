13-Evaluation Harness

# Evaluation Harness

Directory: `evaluation/`. It runs OpenHands agents headlessly over benchmark datasets and scores the results.

## Layout

| Path | Content |
|------|---------|
| `evaluation/utils/shared.py` | Shared harness: `EvalMetadata`, `EvalOutput`, `make_metadata`, `prepare_dataset`, `run_evaluation`, `codeact_user_response`, `get_metrics`, `get_default_sandbox_config_for_eval`, `get_openhands_config_for_eval`, `update_llm_config_for_completions_logging`, `is_fatal_evaluation_error`, `is_fatal_runtime_error` |
| `evaluation/benchmarks/<name>/` | One folder per benchmark with `run_infer.py`, optional `eval_infer.py`, `scripts/run_infer.sh` and a README |
| `evaluation/integration_tests/` | Small end-to-end tasks (`tests/t01_fix_simple_typo.py` ... `t07_interactive_commands.py`) run by `run_infer.py` / `scripts/run_infer.sh` |
| `evaluation/utils/scripts/`, `version_control.sh` | Helper scripts (checking out an agent version) |
| `.github/workflows/run-eval.yml`, `integration-runner.yml` | CI triggers |

Benchmarks in `evaluation/benchmarks/`: `swe_bench` (SWE-bench, SWE-Gym, SWE-bench-Live, SWE-rebench, interactive and localization variants), `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `commit0`, `testgeneval`, `lca_ci_build_repair`, `humanevalfix`, `aider_bench`, `bird`, `biocoder`, `ml_bench`, `gorilla`, `toolqa`, `discoverybench`, `terminal_bench`, `algotune`, `versicode`, `scienceagentbench`, `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation`, `gaia`, `gpqa`, `agent_bench`, `mint`, `EDA`, `logic_reasoning`, `the_agent_company`.

## Pipeline

```mermaid
flowchart TD
    A[run_infer.sh llm.config commit agent max_iter n_limit workers dataset] --> B[run_infer.py]
    B --> C[parse_arguments / get_evaluation_parser]
    C --> D[get_llm_config_arg: named llm.X from config.toml]
    D --> E[make_metadata -> EvalMetadata, output dir]
    E --> F[prepare_dataset: skip done ids, eval_n_limit, eval_ids]
    F --> G[run_evaluation: mp.Pool num_workers, max_retries, timeout]
    G --> H[process_instance]
    H --> H1[get_openhands_config_for_eval + sandbox image per instance]
    H1 --> H2[create_runtime, initialize_runtime]
    H2 --> H3[run_controller with fake_user_response_fn]
    H3 --> H4[complete_runtime: collect git patch / answers]
    H4 --> I[EvalOutput appended to output.jsonl]
    I --> J[eval_infer.py / scoring scripts]
```

- **Named LLM configs**: scripts take a config name such as `llm.eval_gpt4_1106_preview`, resolved by `get_llm_config_arg` from `[llm.<name>]` ([3.3-Named LLM Configs and Model Routing](3.3-Named%20LLM%20Configs%20and%20Model%20Routing.md)). Evaluation sets `modify_params = False` for reproducibility.
- **CLI flags**: `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids`, `--agent-cls`, `--max-iterations`, `--llm-config`, `--config-file` (`openhands/core/config/arg_utils.py`).
- **Runtime**: `get_default_sandbox_config_for_eval()` returns the `SandboxConfig` used for batch runs (`use_host_network=False`, `timeout=300`, `api_key` from `ALLHANDS_API_KEY`, `remote_runtime_api_url` from `SANDBOX_REMOTE_RUNTIME_API_URL`, `keep_runtime_alive=False`, `remote_runtime_init_timeout=3600`, `remote_runtime_api_timeout=120`, `remote_runtime_enable_retries=True`, `remote_runtime_class='sysbox'`); `RUNTIME=remote` with `SANDBOX_REMOTE_RUNTIME_API_URL` scales out to many instances ([4.3-Remote Runtime](4.3-Remote%20Runtime.md)).
- **User simulation**: `codeact_user_response` is passed as `fake_user_response_fn` so the agent is told to continue (or give up) instead of waiting for a human (`AGENT_CLS_TO_FAKE_USER_RESPONSE_FN` in each `run_infer.py`).
- **Robustness**: `_process_instance_wrapper` retries each instance up to `max_retries` (default 5) on runtime failures (`is_fatal_runtime_error`), with optional per-instance timeout; `log_skipped_maximum_retries_exceeded` and `check_maximum_retries_exceeded` record instances that never succeeded.
- **Output**: `EvalOutput` (`instance_id`, `instruction`, `test_result`, `metadata`, `history`, `metrics`, `error`, ...) per line in `output.jsonl`; `metadata.json` holds `EvalMetadata` (`agent_class`, `llm_config`, `agent_config`, `max_iterations`, `eval_output_dir`, `start_time`, `git_commit`, `dataset`, `data_split`, `details`, `condenser_config`, `instruction_template_name`). `get_metrics(state)` stores costs and token usage ([3.4-Cost Control and Metrics](3.4-Cost%20Control%20and%20Metrics.md)); `update_llm_config_for_completions_logging` enables `log_completions` into the output folder.
- **Condensers**: evaluation runs can choose a condenser config (`condenser_config` in metadata), see [2.4-Memory and Condensers](2.4-Memory%20and%20Condensers.md).
