19-Enterprise and Evaluation
# Enterprise and Evaluation

# Enterprise (`enterprise/`)

`enterprise/` contains the hosted (SaaS) server built on top of the open-source package, with its own license (`enterprise/LICENSE`), `pyproject.toml` and Dockerfile. It does not fork the core; it reuses `openhands.server.app` and plugs implementations in through the extension points in 18.

```mermaid
flowchart TB
    SAAS[saas_server.py] -->|imports base_app, sio| CORE[openhands.server]
    SAAS --> ROUTES[server/routes<br/>auth, billing, api_keys, email,<br/>user, integrations, event_webhook,<br/>github_proxy, readiness, mcp_patch]
    SAAS --> MW[SetAuthCookieMiddleware, rate limit]
    CFG[server/config.py<br/>SaaS ServerConfig] --> CORE
    CORE --> CCM[ClusteredConversationManager /<br/>SaasNestedConversationManager]
    CORE --> AUTH[SaasUserAuth + Keycloak]
    CORE --> STORE[(SQL stores via SQLAlchemy<br/>Alembic migrations)]
    INT[integrations/<br/>GitHub, GitLab, Bitbucket, Jira,<br/>Jira DC, Linear, Slack] --> CORE
    EXP[experiments/] --> CORE
```

| Area | Contents |
|---|---|
| `saas_server.py` | Adds SaaS routers and middleware to `openhands.server.app.app`, mounts `/internal/metrics` |
| `server/config.py` | SaaS `ServerConfig` (app mode `saas`, SQL stores, SaaS auth, conversation manager) |
| `server/clustered_conversation_manager.py`, `saas_nested_conversation_manager.py`, `legacy_conversation_manager.py` | Multi-replica conversation management using Redis and nested runtimes |
| `server/auth/` | Keycloak-based `SaasUserAuth`, token manager, GitHub/GitLab helpers |
| `server/routes/` | Auth/OAuth, billing (Stripe), API keys, email, user, Jira/Jira DC/Linear/Slack/GitHub integrations, event webhooks, GitHub proxy, readiness |
| `server/conversation_callback_processor/`, `maintenance_task_processor/` | Post-conversation callbacks (e.g. reporting results back to issues) and maintenance tasks (`run_maintenance_tasks.py`) |
| `storage/` + `migrations/` | SQLAlchemy models and stores (API keys, auth tokens, billing, conversation work, feedback, GitHub App installations, GitLab webhooks, Jira/Linear/Slack data, experiment assignments) with Alembic migrations |
| `integrations/` | Event-driven managers that start conversations from GitHub/GitLab/Bitbucket comments and labels, Jira, Linear and Slack, plus solvability analysis |
| `experiments/` | Enterprise `ExperimentManager` with versioned experiments |
| `sync/` | Synchronization jobs |

Typical integration flow: a webhook (e.g. a GitHub issue comment or label) reaches an integration manager, which creates a conversation with `ConversationTrigger.RESOLVER` / `SLACK` / `JIRA` / `LINEAR`, starts the agent through the conversation manager and, via callback processors, posts results (comments, PR links) back to the source system.

# Evaluation (`evaluation/`)

`evaluation/` runs OpenHands agents on benchmarks using the headless API (`openhands.core.main.run_controller`) and remote or Docker runtimes.

| Directory | Contents |
|---|---|
| `benchmarks/` | One folder per benchmark: `swe_bench` (including SWE-bench variants), `multi_swe_bench`, `visual_swe_bench`, `nocode_bench`, `commit0`, `testgeneval`, `lca_ci_build_repair`, `aider_bench`, `humanevalfix`, `biocoder`, `ml_bench`, `scienceagentbench`, `discoverybench`, `algotune`, `terminal_bench`, `the_agent_company`, `agent_bench`, `mint`, `gaia`, `gpqa`, `toolqa`, `logic_reasoning`, `EDA`, `bird`, `gorilla`, `versicode`, `browsing_delegation`, `webarena`, `visualwebarena`, `miniwob` |
| `integration_tests/` | End-to-end agent tasks used as regression tests |
| `utils/` | Shared harness (`shared.py`: `EvalMetadata`, `make_metadata`, `prepare_dataset`, `run_evaluation` with multiprocessing, `EvalOutput`, retries) |
| `static/` | Assets for documentation |

```mermaid
sequenceDiagram
    participant S as run_infer.py (benchmark)
    participant U as evaluation/utils/shared.py
    participant RT as Runtime (docker / remote)
    participant C as run_controller
    S->>U: make_metadata, prepare_dataset
    U->>S: process_instance(instance) in worker pool
    S->>RT: create_runtime + benchmark-specific setup
    S->>C: run_controller(config, initial MessageAction, runtime, fake_user_response_fn)
    C-->>S: final State
    S->>RT: collect patch / answer
    S->>U: EvalOutput → output.jsonl
```

Benchmarks typically configure `CodeActAgent` (or `BrowsingAgent`/`VisualBrowsingAgent` for web tasks via `browsergym_eval_env`) and use `fake_user_response_fn` to answer agent questions automatically, since there is no human in the loop.
