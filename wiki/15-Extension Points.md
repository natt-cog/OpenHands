15-Extension Points
# Extension Points

OpenHands is designed to be extended without forking. Most extension points use one of three mechanisms:

1. **Registries** keyed by name (agents, condensers, routers, security analyzers, runtimes).
2. **Class paths** resolved with `openhands.utils.import_utils.get_impl(BaseClass, "pkg.module.Class")`, usually selected by config or an environment variable.
3. **Content and configuration** (microagents, MCP servers, prompts, setup scripts).

```mermaid
flowchart TB
    subgraph Registries
        AG[Agent.register]
        CO[Condenser.register_config]
        RO[ROUTER_LLM_REGISTRY]
        SA[SecurityAnalyzers]
        RT[get_runtime_cls]
    end
    subgraph ClassPaths[get_impl class paths]
        SC[ServerConfig *_class]
        ENV[OPENHANDS_*_CLS env vars]
        AC[AgentConfig.classpath]
    end
    subgraph Content
        MA[Microagents]
        MCP[MCP servers]
        PR[Prompt templates]
        SH[.openhands/setup.sh, pre-commit.sh]
    end
```

# Agents

- Subclass `openhands.controller.agent.Agent`, implement `step(state) -> Action`, optionally `reset()`, declare `sandbox_plugins`, and register: `Agent.register('MyAgent', MyAgent)`.
- Or, without touching `agenthub`, point a TOML section at the class:

```toml
[agent.MyAgent]
classpath = "my_package.agents.MyAgent"
```

`register_custom_agents()` imports and registers it; select it with `default_agent = "MyAgent"` or `-c MyAgent`.
- Tune built-in agents via `AgentConfig` tool flags and `system_prompt_filename` (custom Jinja templates in the agent's `prompts/` directory).

# Tools

- **MCP** is the preferred way to add tools: configure `[mcp]` servers, add them in UI settings, or declare `mcp_tools` in a microagent. Tools become `MCPAction`s automatically. See [7-MCP Integration](7-MCP%20Integration.md).
- New native tools require a tool definition (`ChatCompletionToolParam`), a mapping in the agent's `function_calling.py`, and, if they need a new action type, an `Action`/`Observation` pair plus runtime support.

# Runtimes

- Built-in names or any `Runtime` subclass by class path: `runtime = "my_package.MyRuntime"`.
- Third-party packages under `third_party/runtime/impl/<name>/<name>_runtime.py` are discovered automatically.
- Most custom runtimes should subclass `ActionExecutionClient` and only implement provisioning (`connect`, `close`, `action_execution_server_url`), reusing the in-sandbox action execution server.

# Sandbox plugins

Implement `Plugin` and `PluginRequirement` (`openhands/runtime/plugins/requirement.py`), add the plugin to `ALL_PLUGINS`, and list the requirement in an agent's `sandbox_plugins`.

# Condensers

Create a Pydantic config with a unique `type` literal and a `Condenser` subclass with `from_config()`, then call `MyCondenser.register_config(MyCondenserConfig)`. Add it to the `CondenserConfig` union to configure it from TOML.

# LLM routing

Subclass `RouterLLM`, implement `_select_llm(messages) -> str`, register it in `ROUTER_LLM_REGISTRY`, and select it with `[model_routing] router_name`.

# Security analyzers

Subclass `SecurityAnalyzer` (`security_risk`, optionally `handle_api_request`, `close`) and register it in `SecurityAnalyzers` (`openhands/security/options.py`).

# Microagents

Add Markdown files to:

- `microagents/` in this repository (global, shipped with OpenHands),
- `~/.openhands/microagents/` (user),
- `.openhands/microagents/` in a target repository, or `AGENTS.md` / `.cursorrules` (repository),
- a `.openhands` repository in an org/user account (organization-wide).

See [5.2-Microagents](5.2-Microagents.md).

# Repository hooks

- `.openhands/setup.sh` runs after cloning (install dependencies, etc.).
- `.openhands/pre-commit.sh` is installed as a git pre-commit hook in the sandbox.

# Server services (class paths)

| Extension | How to override |
|---|---|
| Server configuration | `OPENHANDS_CONFIG_CLS` → subclass of `ServerConfig` |
| Conversation manager | `ServerConfig.conversation_manager_class` / `CONVERSATION_MANAGER_CLASS` |
| Settings store | `ServerConfig.settings_store_class` |
| Secrets store | `ServerConfig.secret_store_class` |
| Conversation store | `ServerConfig.conversation_store_class` |
| User authentication | `ServerConfig.user_auth_class` (subclass `UserAuth`) |
| Monitoring | `ServerConfig.monitoring_listener_class` (subclass `MonitoringListener`) |
| Conversation access validation | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |
| Git services | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` |
| Default MCP config | `OPENHANDS_MCP_CONFIG_CLS` |
| Experiments | `OPENHANDS_EXPERIMENT_MANAGER_CLS` (subclass `ExperimentManager`: `run_conversation_variant_test`, `run_config_variant_test`) |
| File storage | `file_store` type and web hook wrapping |

The `enterprise/` directory is a working example: it supplies a `SaasServerConfig`, database-backed stores, its own user auth and additional middleware on top of the OSS server through these hooks.

# Critics

`openhands/critic/` defines `BaseCritic.evaluate(events, git_patch) -> CriticResult(score, message)` with `AgentFinishedCritic` as a simple implementation; custom critics can score trajectories (e.g. in evaluation).
