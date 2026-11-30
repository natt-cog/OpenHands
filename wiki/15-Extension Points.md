15-Extension Points

# Extension Points

Most OpenHands components are replaceable by configuration, usually through `get_impl(BaseClass, "fully.qualified.ClassName")` (`openhands/utils/import_utils.py`), which imports the class and checks it subclasses the base.

| What | How to extend | Where it is resolved |
|------|---------------|----------------------|
| Agent | Subclass `Agent`, `Agent.register(name, cls)`; or `[agent.<Name>] classpath = "pkg.MyAgent"` | `openhands/controller/agent.py`, `register_custom_agents` |
| Agent tools | `AgentConfig.enable_*` flags; MCP servers; microagent `mcp_tools` | [2.3-Agents](2.3-Agents.md), [7-Model Context Protocol](7-Model%20Context%20Protocol.md) |
| Prompts | `AgentConfig.system_prompt_filename`; Jinja templates in `prompts/` | `PromptManager` |
| Knowledge | Microagents in `microagents/`, `~/.openhands/microagents/`, `.openhands/microagents/`, org `.openhands` repo | [8-Microagents](8-Microagents.md) |
| Repository hooks | `.openhands/setup.sh`, `.openhands/pre-commit.sh` | [8.1-The .openhands Folder](8.1-The%20.openhands%20Folder.md) |
| LLM provider | Any LiteLLM model string, `base_url`, `custom_llm_provider` | [3.1-LLM Providers](3.1-LLM%20Providers.md) |
| Model routing | Subclass `RouterLLM`, add to `ROUTER_LLM_REGISTRY`, `[model_routing] router_name` | [3.3-Named LLM Configs and Model Routing](3.3-Named%20LLM%20Configs%20and%20Model%20Routing.md) |
| Condenser | Subclass `Condenser`/`RollingCondenser` with a config class registered via `Condenser.register_config` | [2.4-Memory and Condensers](2.4-Memory%20and%20Condensers.md) |
| Security analyzer | Subclass `SecurityAnalyzer`, add to `SecurityAnalyzers` in `openhands/security/options.py` | [6.1-Security Analyzers](6.1-Security%20Analyzers.md) |
| Runtime | `runtime = "pkg.MyRuntime"` (subclass `Runtime`/`ActionExecutionClient`) or a package in `third_party/runtime/impl/<name>/<name>_runtime.py` | `get_runtime_cls` |
| Runtime plugins | Subclass `Plugin` + `PluginRequirement`, add to `ALL_PLUGINS`, declare in `Agent.sandbox_plugins` | [4.7-Runtime Plugins](4.7-Runtime%20Plugins.md) |
| Sandbox image | `sandbox.base_container_image`, `runtime_container_image`, `runtime_extra_deps` | [4.8-Runtime Image Building](4.8-Runtime%20Image%20Building.md) |
| File storage | `[core] file_store`, web hooks | [9.3-Storage](9.3-Storage.md) |
| Server classes | `ServerConfig` subclass via `OPENHANDS_CONFIG_CLS`; `settings_store_class`, `secret_store_class`, `conversation_store_class`, `conversation_manager_class` (`CONVERSATION_MANAGER_CLASS`), `user_auth_class`, `monitoring_listener_class` | [9-Web Server](9-Web%20Server.md) |
| Conversation validation | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `openhands/storage/conversation/conversation_validator.py` |
| Git services | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` | [10-Git Provider Integrations](10-Git%20Provider%20Integrations.md) |
| Built-in MCP config | `OPENHANDS_MCP_CONFIG_CLS` (subclass `OpenHandsMCPConfig`) | [7-Model Context Protocol](7-Model%20Context%20Protocol.md) |
| Integrations (SaaS) | New `Manager` + view + `ConversationCallbackProcessor` | [12.2-Git Provider Webhooks](12.2-Git%20Provider%20Webhooks.md) |
| Benchmarks | New folder in `evaluation/benchmarks/` using `run_evaluation` | [13-Evaluation Harness](13-Evaluation%20Harness.md) |

```mermaid
flowchart LR
    CFG[config.toml / env] --> GI[get_impl]
    GI --> A[Agent]
    GI --> R[Runtime]
    GI --> S[Stores]
    GI --> CM[ConversationManager]
    GI --> UA[UserAuth]
    GI --> GS[Git services]
    REG[Registries] --> SA[SecurityAnalyzers]
    REG --> PL[ALL_PLUGINS]
    REG --> RL[ROUTER_LLM_REGISTRY]
    REG --> CD[Condenser configs]
```
