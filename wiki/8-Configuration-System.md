8-Configuration System
# Configuration System

OpenHands is configured through a single Pydantic model tree rooted at `OpenHandsConfig` (`openhands/core/config/openhands_config.py`). Every entry point (GUI server, CLI, headless `openhands.core.main`, resolver, evaluation harness) builds an `OpenHandsConfig`, and in server mode it is further overlaid with the per-user `Settings` model (`openhands/storage/data_models/settings.py`).

## The configuration model tree

```mermaid
classDiagram
    class OpenHandsConfig {
      llms: dict[str, LLMConfig]
      agents: dict[str, AgentConfig]
      default_agent = "CodeActAgent"
      sandbox: SandboxConfig
      security: SecurityConfig
      mcp: MCPConfig
      kubernetes: KubernetesConfig
      cli: CLIConfig
      extended: ExtendedConfig
      runtime = "docker"
      file_store = "local"
      max_iterations = 500
      max_budget_per_task
    }
    class AgentConfig {
      llm_config
      classpath
      condenser: CondenserConfig
      model_routing: ModelRoutingConfig
    }
    class ModelRoutingConfig {
      router_name = "noop_router"
      llms_for_routing
    }
    OpenHandsConfig --> LLMConfig
    OpenHandsConfig --> AgentConfig
    OpenHandsConfig --> SandboxConfig
    OpenHandsConfig --> SecurityConfig
    OpenHandsConfig --> MCPConfig
    OpenHandsConfig --> KubernetesConfig
    OpenHandsConfig --> CLIConfig
    OpenHandsConfig --> ExtendedConfig
    AgentConfig --> CondenserConfig
    AgentConfig --> ModelRoutingConfig
```

| Module (`openhands/core/config/`) | Class | TOML section |
|---|---|---|
| `openhands_config.py` | `OpenHandsConfig` | `[core]` (fields are top-level attributes) |
| `llm_config.py` | `LLMConfig` | `[llm]`, `[llm.<name>]` |
| `agent_config.py` | `AgentConfig` | `[agent]`, `[agent.<AgentName>]` |
| `sandbox_config.py` | `SandboxConfig` | `[sandbox]` |
| `security_config.py` | `SecurityConfig` | `[security]` |
| `condenser_config.py` | `NoOpCondenserConfig`, `LLMSummarizingCondenserConfig`, ... | `[condenser]` |
| `mcp_config.py` | `MCPConfig`, `MCPSSEServerConfig`, `MCPSHTTPServerConfig`, `MCPStdioServerConfig` | `[mcp]` |
| `kubernetes_config.py` | `KubernetesConfig` | `[kubernetes]` |
| `model_routing_config.py` | `ModelRoutingConfig` | `[model_routing]` |
| `cli_config.py` | `CLIConfig` (`vi_mode`) | `[cli]` |
| `extended_config.py` | `ExtendedConfig` (free-form `RootModel[dict]`) | `[extended]` |

All models use `ConfigDict(extra='forbid')` (except `ExtendedConfig`), so an unknown key inside a known section causes a validation error for that section, which `load_from_toml` logs as a warning and skips. Unknown *sections* produce `Unknown section [x] in config.toml`.

## Loading pipeline and precedence

`load_openhands_config()` in `openhands/core/config/utils.py` is the canonical loader:

```mermaid
flowchart LR
    A["OpenHandsConfig() defaults"] --> B["load_from_toml(config.toml)"]
    B --> C["load_from_env(os.environ)"]
    C --> D["finalize_config()"]
    D --> E["register_custom_agents()"]
    E --> F["setup_config_from_args(): CLI flags"]
    F --> G["Server only: Session overlays user Settings"]
```

1. **Defaults** from the Pydantic field defaults (constants `OH_DEFAULT_AGENT='CodeActAgent'`, `OH_MAX_ITERATIONS=500`, `DEFAULT_WORKSPACE_MOUNT_PATH_IN_SANDBOX='/workspace'` in `config_utils.py`).
2. **`config.toml`** (path from `--config-file`, default `./config.toml`) via `load_from_toml`.
3. **Environment variables** via `load_from_env`. Because env is applied after TOML, an env var overrides the same TOML key. Naming rule (`set_attr_from_env`): `(prefix + field_name).upper()`; nested models recurse with `field_name + '_'` as prefix. So `[core] max_iterations` → `MAX_ITERATIONS`, `[sandbox] timeout` → `SANDBOX_TIMEOUT`, `[security] confirmation_mode` → `SECURITY_CONFIRMATION_MODE`, `[kubernetes] namespace` → `KUBERNETES_NAMESPACE`. The default LLM config is filled with prefix `LLM_` (e.g. `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_NUM_RETRIES`) and the default agent config with `AGENT_` (e.g. `AGENT_ENABLE_BROWSING`). Booleans accept `true`/`1`; lists and dicts are parsed with `ast.literal_eval` (e.g. `SANDBOX_RUNTIME_STARTUP_ENV_VARS`, `SANDBOX_RUNTIME_EXTRA_BUILD_ARGS`, `MCP_SHTTP_SERVERS`). Empty values are ignored. Named configs (`[llm.foo]`) cannot be set from env.
4. **`finalize_config`**: parses `sandbox.volumes` (`host:container[:mode]`, comma-separated) and derives `workspace_base`/`workspace_mount_path` from a mount that targets `/workspace`; warns on deprecated `WORKSPACE_BASE`/`WORKSPACE_MOUNT_PATH`; applies `workspace_mount_rewrite`; makes `log_completions_folder` absolute; creates `cache_dir`; generates/persists `jwt_secret` through the file store (`get_or_create_jwt_secret`); and when `runtime == 'cli'` disables `enable_jupyter` and `enable_browsing` on every agent.
5. **`register_custom_agents`**: for each `[agent.<Name>]` with `classpath`, imports the class with `get_impl` and calls `Agent.register(name, cls)`.
6. **CLI arguments** (`setup_config_from_args`), documented precedence: "1. CLI parameters (e.g., -l for LLM config) 2. config.toml in current directory (or --config-file) 3. ~/.openhands/settings.json and ~/.openhands/config.toml". `-l/--llm-config` looks up a named LLM config first in the loaded config, then in the `--config-file`, then in `~/.openhands/config.toml`, and installs it as the default `llm`. `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task` and `--selected-repo` override `default_agent`, `max_iterations`, `max_budget_per_task` and `sandbox.selected_repo`.
7. **Server mode**: the web server stores per-user `Settings` (`settings.json` under the file store via `FileSettingsStore`). When a conversation starts, `Session.initialize_agent` (`openhands/server/session/session.py`) copies settings onto a per-session copy of the config: `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`/`llm_api_key`/`llm_base_url`, `sandbox_*_container_image`, `remote_runtime_resource_factor`, `mcp_config`, `search_api_key`, `max_budget_per_task`, `enable_default_condenser`/`condenser_max_size`, `git_user_name`/`git_user_email`. A value left `None` in Settings keeps the config value. `Settings.from_config()` seeds settings from `config.toml` only when an LLM API key is configured.

## Helper loaders used by other subsystems

| Function | Purpose |
|---|---|
| `get_llm_config_arg(name, toml_file)` | Load one `[llm.<name>]` group (used by `-l` and evaluation `run_infer.py`). |
| `get_agent_config_arg(name, toml_file)` | Load one `[agent.<name>]` group. |
| `get_condenser_config_arg(name, toml_file)` | Load a named `[condenser.<name>]` group for evaluation. |
| `get_model_routing_config_arg` / `get_llms_for_routing_config` | Load `[model_routing]` and the LLMs flagged `for_routing = true`. |
| `parse_arguments` / `get_headless_parser` (`arg_utils.py`) | Argument parsers for headless and CLI. |

## Derived defaults applied while loading TOML

- `[condenser]` present → parsed with `condenser_config_from_toml_section` and assigned to the default agent's `condenser`. `type = "llm"` or `"llm_attention"` may reference a named LLM group with `llm_config = "name"`; unknown names fall back to `[llm]`. Invalid sections fall back to `NoOpCondenserConfig`.
- No `[condenser]` and `enable_default_condenser = true` (default) → an `LLMSummarizingCondenserConfig` using the default LLM is assigned. The `AgentConfig.condenser` field default is `ConversationWindowCondenserConfig` (used when the agent config is built outside TOML loading).
- `[model_routing]` present → assigned to the default agent; `llms_for_routing` is built from every `[llm.<name>]` with `for_routing = true`.

## Extensibility via configuration

- `[agent.<Name>] classpath` registers custom agents.
- `OPENHANDS_MCP_CONFIG_CLS` env var swaps `OpenHandsMCPConfig` (used by SaaS).
- `[extended]` is a free-form dictionary carried in `OpenHandsConfig.extended` and `AgentConfig.extended` for third-party extensions.
- Server-side class overrides (`ServerConfig`, `openhands/server/config/server_config.py`) are described in [9-Server and API].

See [8.1-config.toml Reference] for every option.
