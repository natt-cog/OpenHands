20-Extension Points
# Extension Points

OpenHands is meant to be extended without forking. Most extension points use one of three mechanisms:

1. **Registries**: classes register themselves under a name (agents, condensers, routers, security analyzers, runtimes, plugins).
2. **`get_impl(BaseClass, "fully.qualified.Name")`** (`openhands/utils/import_utils.py`): imports a class by dotted path and checks that it subclasses the expected base. The path comes from config, `ServerConfig`, or an environment variable.
3. **Content files**: microagents, prompt templates, `.openhands/setup.sh`, MCP server configs.

```mermaid
flowchart LR
    subgraph Registries
        AR[Agent._registry]
        CR[CONDENSER_REGISTRY]
        RR[ROUTER_LLM_REGISTRY]
        SR[SecurityAnalyzers]
        PR[ALL_PLUGINS]
        RTR[_DEFAULT_RUNTIME_CLASSES<br/>+ third_party]
    end
    subgraph get_impl["get_impl class paths"]
        SC[ServerConfig.*_class]
        ENV[OPENHANDS_*_CLS env vars]
        CFG[config.toml: runtime, agent classpath]
    end
    subgraph Content
        MA[microagents]
        PT[prompt templates]
        MCP[MCP servers]
        HOOK[.openhands/setup.sh, pre-commit.sh]
    end
```

## Catalog

| Extension point | Base class / interface | How to plug in | Page |
|-----------------|------------------------|----------------|------|
| Agent | `openhands.controller.agent.Agent` | `Agent.register(name, cls)` in `openhands/agenthub`, or `[agent.Name] classpath = "pkg.Cls"` | [Agents](6-Agents.md) |
| Agent config model | `AgentConfig` subclass | Override `Agent.config_model` | [Agents](6-Agents.md) |
| Agent tools | OpenAI tool schemas + `response_to_actions` | Add to an agent's `_get_tools()` and function-calling mapping, or expose as an MCP tool | [CodeAct Agent](6.1-CodeAct-Agent.md) |
| System prompt | Jinja templates | `[agent] system_prompt_filename = "my_prompt.j2"` (in the agent's `prompts/` dir) | [Prompt Construction](8.3-Prompt-Construction.md) |
| Runtime | `openhands.runtime.base.Runtime` / `ActionExecutionClient` | `runtime = "pkg.MyRuntime"`, or drop a package into `third_party/runtime/impl/<name>/` | [Runtime Implementations](9.2-Runtime-Implementations.md) |
| Sandbox plugin | `Plugin`, `PluginRequirement` | Add to `ALL_PLUGINS` and the agent's `sandbox_plugins` | [Plugins, Shell and Browser](9.4-Plugins-Shell-and-Browser.md) |
| Runtime image | `sandbox.base_container_image`, `runtime_extra_deps`, `runtime_container_image` | Config | [Runtime Image Build](9.3-Runtime-Image-Build.md) |
| Condenser | `Condenser` / `RollingCondenser` + Pydantic config | `Condenser.register_config(MyConfig)`, add config to the `CondenserConfig` union | [Condensers](8.2-Condensers.md) |
| Model router | `RouterLLM` | `ROUTER_LLM_REGISTRY[name] = cls`, `[model_routing] router_name` | [Model Routing and Metrics](7.2-Model-Routing-and-Metrics.md) |
| Security analyzer | `SecurityAnalyzer` | Add to `security/options.py::SecurityAnalyzers`, `[security] security_analyzer` | [Security](11-Security.md) |
| Microagents | Markdown + frontmatter | `microagents/`, `~/.openhands/microagents/`, `<repo>/.openhands/microagents/`, org `.openhands` repo | [Microagents](8.1-Microagents.md) |
| MCP tools | MCP servers (SSE / SHTTP / stdio) | `[mcp]`, user settings, repo microagent `mcp_tools` | [MCP Integration](10-MCP-Integration.md) |
| Default MCP servers | `OpenHandsMCPConfig` | `OPENHANDS_MCP_CONFIG_CLS` | [MCP Integration](10-MCP-Integration.md) |
| Workspace setup | Shell scripts | `.openhands/setup.sh` (runs after clone), `.openhands/pre-commit.sh` (installed as a git hook) | [Runtime](9-Runtime.md) |
| File store | `FileStore` | `file_store = local | s3 | google_cloud | memory`, webhook wrappers | [Storage](13-Storage.md) |
| Server config | `ServerConfig` | `OPENHANDS_CONFIG_CLS` | [Server](12-Server.md) |
| Conversation manager | `ConversationManager` | `ServerConfig.conversation_manager_class` or `CONVERSATION_MANAGER_CLASS` | [Conversation Managers and Sessions](12.1-Conversation-Managers-and-Sessions.md) |
| User auth | `UserAuth` | `ServerConfig.user_auth_class` | [Authentication and User Data](12.3-Authentication-and-User-Data.md) |
| Settings / secrets / conversation stores | `SettingsStore`, `SecretsStore`, `ConversationStore` | `ServerConfig.settings_store_class`, `secret_store_class`, `conversation_store_class` | same |
| Conversation validator | `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | same |
| Monitoring | `MonitoringListener` | `ServerConfig.monitoring_listener_class` | [Server](12-Server.md) |
| Git services | `GitHubService`, `GitLabService`, `BitBucketService` | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` | [Git Provider Integrations](14-Git-Provider-Integrations.md) |
| Experiments | `ExperimentManager` (`run_conversation_variant_test`, `run_config_variant_test`) | `OPENHANDS_EXPERIMENT_MANAGER_CLS`, per-conversation `exp_config.json` | below |
| Extra config | `ExtendedConfig` | `[extended]` section, `AgentConfig.extended` | [Configuration](3-Configuration.md) |
| Critics | `BaseCritic` | Implement `evaluate(events, git_patch)` | [Evaluation](19-Evaluation.md) |
| Event subscribers | `EventStream.subscribe` | Subscribe a callback with a unique `callback_id` | [Event Stream and Persistence](4.2-Event-Stream-and-Persistence.md) |

## Experiments

`openhands/experiments/experiment_manager.py`:
* `run_conversation_variant_test(user_id, conversation_id, conversation_settings)` is called in `start_conversation` and may change the `ConversationInitData`.
* `run_config_variant_test(user_id, conversation_id, config)` applies `exp_config.json` overrides (written by `POST /api/conversations/{id}/exp-config`) to the agent config. `WebSession.__init__` and `DockerNestedConversationManager._create_runtime` call it.

The enterprise build replaces this with versioned experiments (model, system prompt, condenser size) assigned per user.

## Example: a custom runtime and agent with no code changes in the repo

```toml
[core]
runtime = "my_company.sandbox.FirecrackerRuntime"
default_agent = "MyAgent"

[agent.MyAgent]
classpath = "my_company.agents.MyAgent"
llm_config = "fast"

[llm.fast]
model = "anthropic/claude-sonnet-4-20250514"
```
