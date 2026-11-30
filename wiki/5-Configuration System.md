5-Configuration System

# Configuration System

OpenHands is configured through a single Pydantic model tree rooted at `OpenHandsConfig` (`openhands/core/config/openhands_config.py`). Every entry point (headless `openhands/core/main.py`, the CLI in `openhands/cli/main.py`, the web server in `openhands/server/`, evaluation scripts and the resolver) builds an `OpenHandsConfig` instance and passes it down to the agent, LLM, runtime and security layers.

## Module map

| File | Model | Purpose |
|------|-------|---------|
| `openhands_config.py` | `OpenHandsConfig` | Root/application config (`[core]` section) and containers for all sub-configs |
| `llm_config.py` | `LLMConfig` | One LLM endpoint (`[llm]`, `[llm.<name>]`) |
| `agent_config.py` | `AgentConfig` | Agent tool switches and per-agent overrides (`[agent]`, `[agent.<AgentName>]`) |
| `sandbox_config.py` | `SandboxConfig` | Runtime/sandbox container settings (`[sandbox]`) |
| `security_config.py` | `SecurityConfig` | Confirmation mode and security analyzer (`[security]`) |
| `condenser_config.py` | `NoOpCondenserConfig`, `LLMSummarizingCondenserConfig`, ... | Memory condenser selection (`[condenser]`) |
| `mcp_config.py` | `MCPConfig`, `MCPSSEServerConfig`, `MCPSHTTPServerConfig`, `MCPStdioServerConfig`, `OpenHandsMCPConfig` | MCP servers (`[mcp]`) |
| `kubernetes_config.py` | `KubernetesConfig` | Kubernetes runtime (`[kubernetes]`) |
| `model_routing_config.py` | `ModelRoutingConfig` | Model router (`[model_routing]`) |
| `extended_config.py` | `ExtendedConfig` | Free-form `[extended]` dictionary for extensions |
| `cli_config.py` | `CLIConfig` | CLI-only options (`vi_mode`) |
| `config_utils.py` | `OH_DEFAULT_AGENT = 'CodeActAgent'`, `OH_MAX_ITERATIONS = 500`, `model_defaults_to_dict` | Constants and helpers |
| `arg_utils.py` | `get_headless_parser`, `get_evaluation_parser`, ... | Command-line arguments |
| `utils.py` | `load_from_toml`, `load_from_env`, `finalize_config`, `load_openhands_config`, `setup_config_from_args`, `get_llm_config_arg`, `get_agent_config_arg`, `get_condenser_config_arg`, `get_model_routing_config_arg`, `register_custom_agents` | Loading pipeline |

```mermaid
classDiagram
    class OpenHandsConfig {
      llms: dict~str, LLMConfig~
      agents: dict~str, AgentConfig~
      default_agent: str
      sandbox: SandboxConfig
      security: SecurityConfig
      mcp: MCPConfig
      kubernetes: KubernetesConfig
      cli: CLIConfig
      extended: ExtendedConfig
      runtime: str
      file_store: str
      max_iterations: int
      max_budget_per_task: float
      get_llm_config(name)
      get_agent_config(name)
      get_llm_config_from_agent(name)
    }
    class AgentConfig {
      llm_config: str
      condenser: CondenserConfig
      model_routing: ModelRoutingConfig
      enable_* switches
    }
    OpenHandsConfig --> LLMConfig
    OpenHandsConfig --> AgentConfig
    OpenHandsConfig --> SandboxConfig
    OpenHandsConfig --> SecurityConfig
    OpenHandsConfig --> MCPConfig
    OpenHandsConfig --> KubernetesConfig
    AgentConfig --> CondenserConfig
    AgentConfig --> ModelRoutingConfig
```

## Named groups for LLMs and agents

`OpenHandsConfig.llms` and `OpenHandsConfig.agents` are dictionaries. The default entries are stored under the keys `'llm'` and `'agent'`; other keys come from TOML sub-tables such as `[llm.gpt4o-mini]` or `[agent.RepoExplorerAgent]`.

- `get_llm_config(name='llm')` returns the named LLM config (falling back to the default).
- `get_agent_config(name='agent')` returns the named agent config.
- `get_llm_config_from_agent(name)` resolves `AgentConfig.llm_config` (a *name* of an LLM group) to the `LLMConfig` object, enabling per-agent models.
- `get_agent_to_llm_config_map()` returns that mapping for every agent.

`LLMConfig.from_toml_section` and `AgentConfig.from_toml_section` both build a base config from non-table keys and then create each named sub-table as `{**base.model_dump(), **overrides}`, so named groups inherit everything from the base section. For agents, if a sub-table sets `classpath`, the class is imported with `get_impl(Agent, classpath)` and its `config_model` is used to validate the merged values. `register_custom_agents()` registers such agents in the `Agent` registry at load time.

## Server-side configuration classes

The web server has a second, deployment-level configuration object, `ServerConfig` (`openhands/server/config/server_config.py`). It is selected by the `OPENHANDS_CONFIG_CLS` environment variable and holds the class paths of pluggable components (`settings_store_class`, `secret_store_class`, `conversation_store_class`, `conversation_manager_class` (also via `CONVERSATION_MANAGER_CLASS`), `monitoring_listener_class`, `user_auth_class`), the `app_mode` (`AppMode.OSS` or SaaS), `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING` and `HIDE_LLM_SETTINGS`. `get_config()` exposes `APP_MODE`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY` and `FEATURE_FLAGS` to the frontend through `/api/options/config`. See [15-Extension Points](15-Extension%20Points.md).

## Per-user settings

In the web UI and CLI, users also have persisted `Settings` (`openhands/storage/data_models/settings.py`) such as `llm_model`, `llm_api_key`, `llm_base_url`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `max_budget_per_task`, `mcp_config`, `search_api_key`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `enable_default_condenser`, `condenser_max_size`, `git_user_name`, `git_user_email`, `user_consents_to_analytics` and others. They are stored by a `SettingsStore` (default `FileSettingsStore` writing `settings.json`). How settings are layered on top of `config.toml` is described in [5.1-Configuration Precedence](5.1-Configuration%20Precedence.md); the TOML keys are listed in [5.2-config.toml Reference](5.2-config.toml%20Reference.md).
