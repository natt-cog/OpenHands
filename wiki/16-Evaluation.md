16-Evaluation
# Evaluation

`evaluation/` runs OpenHands agents on benchmarks. Each benchmark calls `run_controller` (see 3) once per task instance, with its own runtime.

# Shared harness (`evaluation/utils/shared.py`)

```mermaid
flowchart LR
    DS[dataset] --> PREP[prepare_dataset: skip finished ids, sample, shard]
    PREP --> RUN[run_evaluation: process pool]
    RUN --> PI[process_instance per benchmark]
    PI --> CFG[get_openhands_config_for_eval + get_default_sandbox_config_for_eval]
    PI --> RC[run_controller with fake_user_response_fn e.g. codeact_user_response]
    RC --> OUT[EvalOutput: history, metrics, test_result]
    OUT --> JSONL[(output.jsonl)]
    JSONL --> SCORE[benchmark-specific eval scripts]
```

- `make_metadata(...)` records the LLM config, agent, max iterations and dataset into `metadata.json`.
- `_process_instance_wrapper` retries an instance on runtime errors (`is_fatal_runtime_error`) up to a limit and logs skipped instances.
- `update_llm_config_for_completions_logging` turns on `log_completions` per instance.
- `get_metrics(state)` collects cost and token usage from the state.
- `codeact_user_response` is the default fake user. It tells the agent to keep going and, after several attempts, to give up and finish.

# Benchmarks (`evaluation/benchmarks/`)

Software engineering: `swe_bench` (including SWE-bench Live and multimodal variants), `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `commit0`, `testgeneval`, `lca_ci_build_repair`, `aider_bench`, `humanevalfix`, `biocoder`, `versicode`, `terminal_bench`, `algotune`, `ml_bench`.
Web: `webarena`, `visualwebarena`, `miniwob`, `browsing_delegation`.
Agents and reasoning: `gaia`, `gpqa`, `agent_bench`, `mint`, `toolqa`, `gorilla`, `bird`, `discoverybench`, `scienceagentbench`, `logic_reasoning`, `EDA`, `the_agent_company`.

`evaluation/integration_tests/` holds small end-to-end tasks used in CI.

# Critics

`openhands/critic` scores finished trajectories. `BaseCritic.evaluate(events, git_patch) -> CriticResult(score, message)`. `AgentFinishedCritic` passes when the last action is `AgentFinishAction` and, if given, the patch is not empty. Evaluations can use critics to pick between several attempts.
