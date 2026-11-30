11-Evaluation Harness
# Evaluation Harness

`evaluation/` runs OpenHands agents headlessly against benchmarks. Docs: `evaluation/README.md`, `docs/usage/how-to/evaluation-harness.mdx`. Each benchmark lives in `evaluation/benchmarks/<name>/` and reuses the shared helpers in `evaluation/utils/shared.py`.

## Benchmarks

| Category | Benchmarks (`evaluation/benchmarks/`) |
|---|---|
| Software engineering | `swe_bench` (SWE-bench, Verified, Lite, Multimodal, Live, SWE-Gym, SWE-rebench, interactive), `multi_swe_bench`, `nocode_bench`, `visual_swe_bench`, `humanevalfix`, `bird`, `biocoder`, `ml_bench`, `aider_bench`, `commit0`, `testgeneval`, `lca_ci_build_repair`, `algotune`, `terminal_bench`, `versicode` |
| Web browsing | `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation` |
| Misc. assistance | `gaia`, `gpqa`, `gorilla`, `toolqa`, `agent_bench`, `mint`, `logic_reasoning`, `EDA`, `discoverybench`, `scienceagentbench` |
| Real world | `the_agent_company` |

## Instance pipeline

```mermaid
flowchart TD
    A["run_infer.sh <llm.name> <commit> <Agent> <eval_limit> <max_iter> <num_workers> <dataset> <split> [condenser]"] --> B["run_infer.py"]
    B --> C["get_llm_config_arg(llm.name) / get_condenser_config_arg"]
    C --> D["make_metadata -> EvalMetadata, output dir + metadata.json"]
    D --> E["prepare_dataset: filter done ids, eval_limit, eval_ids"]
    E --> F["run_evaluation(dataset, metadata, output.jsonl, num_workers, process_instance)"]
    F --> G["process_instance: get_openhands_config_for_eval -> create_runtime -> initialize_runtime"]
    G --> H["run_controller(config, initial_user_action, runtime, fake_user_response_fn)"]
    H --> I["complete_runtime: collect git patch / answer"]
    I --> J["EvalOutput -> output.jsonl"]
    J --> K["eval_infer.sh: benchmark-specific scoring (e.g. SWE-bench docker harness)"]
```

- **Configuration**: per the README, evaluation uses only the `[llm.<name>]` groups of `config.toml`; everything else is set in code by `get_openhands_config_for_eval()` and `get_default_sandbox_config_for_eval()` (e.g. `runtime` from `RUNTIME` env, default `docker`; `remote` with `ALLHANDS_API_KEY` and `SANDBOX_REMOTE_RUNTIME_API_URL` for scale; per-instance `base_container_image`). `get_default_sandbox_config_for_eval()` sets `timeout=300`, `use_host_network=False`, `keep_runtime_alive=False`, `remote_runtime_init_timeout=3600`, `remote_runtime_api_timeout=120`, `remote_runtime_enable_retries=True`, `remote_runtime_class='sysbox'` and `NO_CHANGE_TIMEOUT_SECONDS=30`. Optional `[condenser.<name>]` groups are passed as the last positional argument. `[llm.draft_editor]` enables the LLM editor.
- **`EvalMetadata`**: `agent_class`, `llm_config`, `agent_config`, `max_iterations`, `eval_output_dir`, `start_time`, `git_commit`, `dataset`, `data_split`, `details`, `condenser_config`, `instruction_template_name`.
- **`EvalOutput`**: `instance_id`, `instruction`, `instance`, `test_result`, `metadata`, `history`, `metrics` (from `get_metrics(state)`: accumulated cost, token usage, condenser metadata), `error`.
- **Parallelism and robustness**: `run_evaluation` uses a multiprocessing pool when `num_workers > 1`; `_process_instance_wrapper` retries an instance up to `max_retries` (5) on runtime errors (`is_fatal_runtime_error`), applies `timeout_seconds` (`EvalTimeoutException`), and `check_maximum_retries_exceeded` / `log_skipped_maximum_retries_exceeded` record skipped instances. Completed ids in `output.jsonl` are skipped on restart.
- **Simulated user**: `fake_user_response_fn` such as `codeact_user_response` replies "Please continue working on the task..." (and tells the agent to finish) whenever the agent asks for input, because there is no human (`evaluation-harness.mdx` → "Understanding the user_response_fn").
- **Completions logging**: `update_llm_config_for_completions_logging` turns on `log_completions` into `<output_dir>/llm_completions/<instance_id>`.
- **Utilities**: `evaluation/utils/version_control.sh` checks out the evaluated commit; `evaluation/utils/scripts/` and per-benchmark `scripts/` convert outputs and summarize results; results can be visualized in the OpenHands evaluation Hugging Face space.

## Adding a benchmark

Following `evaluation-harness.mdx` → "How to create an evaluation workflow": create `evaluation/benchmarks/<name>/run_infer.py` with `get_config`, `initialize_runtime`, `process_instance` and `complete_runtime`, a dataset loader, an instruction template, a `fake_user_response_fn`, and `scripts/run_infer.sh`; reuse `make_metadata`, `prepare_dataset`, `run_evaluation` and `run_controller` (`openhands/core/main.py`).
