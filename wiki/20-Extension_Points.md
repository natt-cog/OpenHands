20-Extension Points

# Extension Points

OpenHands loads most pluggable parts by name with `get_impl(BaseClass, "fully.qualified.Name")` (`openhands/utils/import_utils.py`), so new behavior can usually be added without changing core code.

```mermaid
flowchart TB
    subgraph Agent side
        AG[Custom Agent<br/>Agent.register / agent.classpath]
        TL[Tools in CodeActAgent]
        MA[Microagents .md]
        MC[MCP servers]
        CO[Condensers]
        RO[LLM routers]
        PR[Prompt templates]
    end
    subgraph Execution side
        RT[Runtime class<br/>runtime = name or classpath]
        PL[Sandbox plugins]
        IMG[Base images / setup.sh]
        SA[Security analyzers]
    end
    subgraph Server side
        SC[ServerConfig classes]
        CM[ConversationManager]
        ST[Stores and FileStore]
        UA[UserAuth / ConversationValidator]
        GS[Git services]
    end
```

## Agent and LLM

| Extension | How | Page |
|---|---|---|
| New agent | Subclass `Agent`, implement `step(state) -> Action`, call `Agent.register(name, cls)` in `openhands/agenthub/__init__.py`; or set `classpath = "pkg.module.MyAgent"` in `[agent.MyAgent]` (registered by `register_custom_agents`) | [6-Agents](6-Agents.md) |
| System prompt | `system_prompt_filename` in `[agent]`, or a different template folder (`prompt_dir` passed to `PromptManager`, as `CodeActAgent` does) | [6-Agents](6-Agents.md) |
| Tools | Enable or disable with `enable_*` flags; add a tool by adding a `ChatCompletionToolParam` in `codeact_agent/tools/`, and its mapping in `function_calling.response_to_actions` to an `Action` | [6.1-CodeActAgent and Tools](6.1-CodeActAgent_and_Tools.md) |
| Condenser | Subclass `Condenser` or `RollingCondenser`, define a config model, and register with `Condenser.register_config` | [8.1-Condensers](8.1-Condensers.md) |
| LLM router | Subclass `BaseRouter`, implement `set_active_llm()`, add it to `ROUTER_LLM_REGISTRY` (`openhands/llm/router/base.py`); select with `[model_routing] router_name` | [7-LLM Layer](7-LLM_Layer.md) |
| LLM providers | Any LiteLLM model string; `custom_llm_provider`, `base_url`, cost overrides | [7-LLM Layer](7-LLM_Layer.md) |

## Knowledge and tools without code

| Extension | How | Page |
|---|---|---|
| Repository instructions | `.openhands/microagents/repo.md`, `AGENTS.md`, `.cursorrules` in the repo | [9-Microagents](9-Microagents.md) |
| Keyword knowledge | Knowledge microagent with `triggers` in `.openhands/microagents/`, `~/.openhands/microagents/`, the organization `.openhands` repo, or `microagents/` in OpenHands | [9-Microagents](9-Microagents.md) |
| Slash-command tasks | Task microagent with `inputs` and `${var}` placeholders | [9-Microagents](9-Microagents.md) |
| External tools | `[mcp]` servers, UI MCP settings, or `mcp_tools` in microagent frontmatter | [11-MCP Integration](11-MCP_Integration.md) |
| Workspace setup | `.openhands/setup.sh` and `.openhands/pre-commit.sh` | [10-Runtime](10-Runtime.md) |

## Execution

| Extension | How | Page |
|---|---|---|
| Runtime | Subclass `Runtime` (usually `ActionExecutionClient`); set `runtime` to a built-in name, a `third_party/runtime/impl/<name>` folder, or a fully qualified class name | [10.2-Runtime Implementations](10.2-Runtime_Implementations.md) |
| Sandbox image | `sandbox.base_container_image` (OpenHands builds a runtime image on it) or a prebuilt `runtime_container_image`; `runtime_extra_deps` | [10.3-Runtime Images and Plugins](10.3-Runtime_Images_and_Plugins.md) |
| Plugin | `Plugin` and `PluginRequirement` subclasses added to `ALL_PLUGINS`, requested by an agent's `sandbox_plugins` | [10.3-Runtime Images and Plugins](10.3-Runtime_Images_and_Plugins.md) |
| Security analyzer | Subclass `SecurityAnalyzer`, add to `SecurityAnalyzers` in `security/options.py` | [12-Security Analysis](12-Security_Analysis.md) |

## Server

| Extension | Setting |
|---|---|
| Server config | `OPENHANDS_CONFIG_CLS` → subclass of `ServerConfig` |
| Conversation manager | `ServerConfig.conversation_manager_class` or `CONVERSATION_MANAGER_CLASS` |
| Settings, secrets, conversation stores | `settings_store_class`, `secret_store_class`, `conversation_store_class` |
| Authentication | `user_auth_class` (`UserAuth`), `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |
| Monitoring | `monitoring_listener_class` (`MonitoringListener`) |
| File storage | `file_store` = `local`, `s3`, `google_cloud`, plus webhooks |
| Git providers | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` |
| Default MCP servers | `OPENHANDS_MCP_CONFIG_CLS` |
| Experiments | `OPENHANDS_EXPERIMENT_MANAGER_CLS` |
| Extra config values | `[extended]` sections in `OpenHandsConfig` and `AgentConfig` |

The enterprise server is the main example of these mechanisms in use ([19-Deployment, Enterprise and Evaluation](19-Deployment_Enterprise_and_Evaluation.md)).
