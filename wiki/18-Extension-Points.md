18-Extension Points
# Extension Points

Most extension points are a registry or a class path loaded with `openhands.utils.import_utils.get_impl(base_class, class_path)`.

| What | How to extend | Where |
|---|---|---|
| Agent | Subclass `Agent`, `Agent.register(name, cls)` or `[agent.<Name>] classpath = "pkg.mod.Cls"` | `controller/agent.py`, `core/config/utils.py` |
| Agent tools | Add a tool definition and map it in `function_calling.response_to_actions` | `agenthub/codeact_agent/tools/` |
| Prompts | `system_prompt_filename`, or Jinja templates in the agent's `prompts/` | `utils/prompt.py` |
| Microagents | Markdown files in `microagents/`, `~/.openhands/microagents/`, `.openhands/microagents/`, or an org `.openhands` repo | 6.2 |
| MCP tools | `[mcp]` config, UI settings, microagent `mcp_tools`, or `OPENHANDS_MCP_CONFIG_CLS` | 8 |
| Runtime | `runtime = "pkg.mod.MyRuntime"` (subclass of `Runtime` / `ActionExecutionClient`), or a package in `third_party/runtime/impl/` | `runtime/__init__.py` |
| Sandbox plugin | `Plugin` + `PluginRequirement`, add to `ALL_PLUGINS` | `runtime/plugins/` |
| Runtime image | `sandbox.base_container_image`, `runtime_extra_deps`, `runtime_extra_build_args`, or a prebuilt `runtime_container_image` | 7.3 |
| Condenser | Subclass `Condenser` / `RollingCondenser`, a config model, `register_config` | `memory/condenser/` |
| Model router | Subclass `RouterLLM`, add to `ROUTER_LLM_REGISTRY` | `llm/router/` |
| Security analyzer | Subclass `SecurityAnalyzer`, add to `SecurityAnalyzers` | `security/options.py` |
| Git provider service | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, ... | `integrations/*/` |
| Server stores | `server_config.settings_store_class`, `secret_store_class`, `conversation_store_class` | `server/config/server_config.py` |
| Conversation manager | `server_config.conversation_manager_class` / `CONVERSATION_MANAGER_CLASS` | 9.3 |
| User auth | `server_config.user_auth_class` | `server/user_auth/` |
| Monitoring | `server_config.monitoring_listener_class` | `server/monitoring.py` |
| Server config | `OPENHANDS_CONFIG_CLS` (subclass of `ServerConfig`) | `server/config/server_config.py` |
| File store | `file_store` (`local`, `s3`, `google_cloud`, `memory`) and web hooks | 10 |
| Experiments | `ExperimentManager` (`run_conversation_variant_test`, `run_config_variant_test`); replace with `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `experiments/experiment_manager.py` |
| Critic | Subclass `BaseCritic` | `critic/` |

```mermaid
flowchart LR
    CP[class path string in config or env] --> GI[get_impl base_class, path]
    GI --> CHK{subclass of base?}
    CHK -- yes --> CLS[implementation class]
    CHK -- no --> ERR[error]
    REG[registry dicts: Agent._registry, ROUTER_LLM_REGISTRY, SecurityAnalyzers, ALL_PLUGINS, condenser registry] --> CLS
```
