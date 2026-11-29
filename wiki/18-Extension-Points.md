18-Extension Points
# Extension Points

OpenHands is designed to be extended without forking. Most extension points use `openhands.utils.import_utils.get_impl(base_cls, class_path)`, which imports a fully qualified class name and checks that it subclasses the expected base.

# Overview

```mermaid
flowchart TB
    subgraph Agent side
        AG[Custom Agent<br/>AgentConfig.classpath / Agent.register]
        TL[Tools<br/>agent tools or MCP servers]
        MA[Microagents<br/>Markdown files]
        CD[Condensers<br/>Condenser.register_config]
        RO[LLM routers<br/>ROUTER_LLM_REGISTRY]
        SA[Security analyzers<br/>SecurityAnalyzers]
    end
    subgraph Platform side
        RT[Runtime<br/>config.runtime = class path]
        CM[ConversationManager]
        ST[Settings / Secrets / Conversation stores]
        UA[UserAuth]
        MON[MonitoringListener]
        GS[Git services]
        VAL[ConversationValidator]
        EXP[ExperimentManager]
        SC[ServerConfig]
        MCPC[OpenHandsMCPConfig]
    end
```

# Agent-side extension points

| Extension | How | Reference |
|---|---|---|
| New agent | Subclass `Agent`, implement `step(state)`, call `Agent.register(name, cls)`; or configure `[agent.MyAgent] classpath = "pkg.module.MyAgent"` (`register_custom_agents`) | 5 |
| New tool for CodeAct | Add a `ChatCompletionToolParam`, enable it in `_get_tools`, map it in `function_calling.py` | 5.3 |
| External tools | Add MCP servers in `[mcp]`, user settings, or microagent `mcp_tools` | 9 |
| Knowledge / instructions | Add microagents in `microagents/`, `~/.openhands/microagents/`, a repository's `.openhands/microagents/`, `.cursorrules` or `AGENTS.md` | 7.1 |
| Prompt changes | `system_prompt_filename` in `AgentConfig`, or new Jinja templates in the agent's `prompts/` | 5.1 |
| Condenser | Implement `Condenser` / `RollingCondenser`, define a config model and call `Condenser.register_config(config_cls)` | 7.2 |
| LLM router | Subclass `RouterLLM`, implement `_select_llm`, add to `ROUTER_LLM_REGISTRY`, set `[model_routing] router_name` | 6.1 |
| Security analyzer | Subclass `SecurityAnalyzer`, implement `security_risk`, register in `security/options.py` | 12 |
| New action/observation | Add types in `core/schema`, classes in `events/action|observation`, serialization mappings and a runtime handler | 3.1 |

# Platform-side extension points

| Component | Base class | Selected by | Default |
|---|---|---|---|
| Runtime | `Runtime` | `config.runtime` (name or class path) | `DockerRuntime` |
| Server config | `ServerConfig` | `OPENHANDS_CONFIG_CLS` | `ServerConfig` |
| Conversation manager | `ConversationManager` | `CONVERSATION_MANAGER_CLASS` / `ServerConfig.conversation_manager_class` | `StandaloneConversationManager` |
| Settings store | `SettingsStore` | `ServerConfig.settings_store_class` | `FileSettingsStore` |
| Secrets store | `SecretsStore` | `ServerConfig.secret_store_class` | `FileSecretsStore` |
| Conversation store | `ConversationStore` | `ServerConfig.conversation_store_class` | `FileConversationStore` |
| User auth | `UserAuth` | `ServerConfig.user_auth_class` | `DefaultUserAuth` |
| Monitoring | `MonitoringListener` | `ServerConfig.monitoring_listener_class` | `MonitoringListener` (no-op hooks) |
| Conversation validator | `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `ConversationValidator` |
| Experiment manager | `ExperimentManager` | `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `openhands.experiments.experiment_manager.ExperimentManager` |
| Default MCP servers | `OpenHandsMCPConfig` | `OPENHANDS_MCP_CONFIG_CLS` | `OpenHandsMCPConfig` |
| GitHub / GitLab / Bitbucket services | `GitHubService`, `GitLabService`, `BitBucketService` | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` | Built-in services |
| File storage | `FileStore` | `file_store` (`local`, `s3`, `google_cloud`, `memory`) + optional web hook | `LocalFileStore` |

The enterprise server (19) is the main consumer of these hooks: it swaps in SQL stores, SaaS auth, clustered conversation managers, monitoring and Git services with GitHub App support.

# Experiments

`openhands/experiments/experiment_manager.py` defines `ExperimentManager` with `run_conversation_variant_test(user_id, conversation_id, conversation_settings)` and `run_config_variant_test(user_id, conversation_id, config)`. The default implementation applies `ExperimentConfig` loaded from `exp_config.json` (written by `POST /api/conversations/{id}/exp-config`) to agent configuration attributes; the enterprise `experiments/` package implements A/B assignment.

# Other hooks

- **Third-party runtimes** in `third_party/runtime/impl/<name>/` are discovered by name (8.2).
- **Event subscribers**: any component can subscribe to an `EventStream` with a unique `EventStreamSubscriber` id and callback id (3.2).
- **Status callbacks** and **`MonitoringListener`** methods (`on_session_event`, `on_agent_session_start`, `on_create_conversation`) allow metrics collection.
- **`[extended]`** config section: arbitrary values for extensions, available as `config.extended`.
- **Setup scripts and git hooks**: a repository's `.openhands/setup.sh` runs after cloning (`maybe_run_setup_script`) and `.openhands/pre-commit.sh` is installed as a git hook (`maybe_setup_git_hooks`).
