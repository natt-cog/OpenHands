19-Evaluation
# Evaluation

`evaluation/` holds the benchmarking framework that measures OpenHands agents and LLMs. It uses the same headless core as the CLI and resolver (`create_runtime`, `run_controller`). It usually runs on `RemoteRuntime` for large parallel runs, or on Docker locally.

## Layout

| Path | Content |
|------|---------|
| `evaluation/utils/shared.py` | Shared harness: `EvalMetadata`, `EvalOutput`, `make_metadata`, `prepare_dataset`, `run_evaluation`, `codeact_user_response`, timeouts, retries, per-process logging, `get_default_sandbox_config_for_eval`, `get_openhands_config_for_eval`, `get_metrics`, error classification |
| `evaluation/benchmarks/<name>/` | One folder per benchmark, usually `run_infer.py`, an `eval_infer.py` or scoring scripts, `scripts/run_infer.sh`, and a README |
| `evaluation/integration_tests/` | End-to-end agent sanity tests (`t01_fix_simple_typo`, `t02_add_bash_hello`, `t03_jupyter_write_file`, `t04_git_staging`, `t05_simple_browsing`, `t06_github_pr_browsing`, `t07_interactive_commands`) run through `run_infer.py` |
| `evaluation/static/` | Static assets for reports |

## Benchmarks included

Software engineering: `swe_bench` (SWE-bench Lite / Verified / Live / Gym / rebench, plus SWT-bench and localization), `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `commit0`, `humanevalfix`, `aider_bench`, `lca_ci_build_repair`, `testgeneval`, `versicode`, `biocoder`, `ml_bench`, `algotune`, `terminal_bench`.

Web and browsing: `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation`.

General assistant and reasoning: `gaia`, `gpqa`, `mint`, `agent_bench`, `toolqa`, `gorilla`, `bird` (text-to-SQL), `logic_reasoning`, `discoverybench`, `scienceagentbench`, `EDA`, `the_agent_company`.

## Harness flow

```mermaid
flowchart TD
    A[run_infer.py args:<br/>-c agent, -l llm config, -i max iterations,<br/>--eval-n-limit, --eval-num-workers, --eval-note, --eval-ids] --> B[get_llm_config_arg / get_condenser_config_arg]
    B --> C[make_metadata → EvalMetadata<br/>output dir named by agent, model, iterations, note]
    C --> D[prepare_dataset<br/>skip finished instance IDs in output.jsonl]
    D --> E[run_evaluation<br/>multiprocessing Pool, retries, timeout]
    E --> F[process_instance per row]
    F --> G[get_openhands_config_for_eval<br/>sandbox image per instance]
    G --> H[create_runtime + connect]
    H --> I[initialize_runtime<br/>copy files, checkout commit, env]
    I --> J[run_controller<br/>fake_user_response_fn=codeact_user_response]
    J --> K[complete_runtime<br/>collect git diff / answer]
    K --> L[EvalOutput → output.jsonl]
    L --> M[eval_infer.py / official harness<br/>score results]
```

* **`EvalMetadata`**: agent class, LLM config, agent config, max iterations, output dir, start time, git commit, dataset and split, condenser config, instruction template, details.
* **`EvalOutput`**: instance ID, `test_result` (patch or answer), instruction, metadata, history (serialized events), metrics, error, instance.
* **Retries**: `_process_instance_wrapper` retries an instance up to `max_retries` times on exceptions and passes `runtime_failure_count` to `process_instance` functions that accept it (some benchmarks use it to request more resources). `is_fatal_evaluation_error` / `is_fatal_runtime_error` classify errors in the output.
* **Fake user**: `codeact_user_response` tells the agent to keep working and never ask a human, optionally requiring a `<solution>` tag.
* **Completion logging**: `update_llm_config_for_completions_logging` turns on `log_completions` per instance for later analysis.
* **Critics**: `openhands/critic/` (`BaseCritic`, `AgentFinishedCritic`) score a trajectory, for example "did the agent finish and produce a non-empty patch", for best-of-N style evaluation.

## Example (SWE-bench)

```bash
# run_infer.sh [model_config] [git-version] [agent] [eval_limit] [max_iter] [num_workers] [dataset] [dataset_split]
./evaluation/benchmarks/swe_bench/scripts/run_infer.sh llm.eval_gpt4_1106_preview HEAD CodeActAgent 500 100 1 princeton-nlp/SWE-bench_Verified test
```

Only the LLM sections of `config.toml` are used for evaluation. Each benchmark builds its own `OpenHandsConfig` (usually with `get_openhands_config_for_eval`), with benchmark-specific sandbox images and `RemoteRuntime` settings (`SANDBOX_REMOTE_RUNTIME_API_URL`, `ALLHANDS_API_KEY`).
