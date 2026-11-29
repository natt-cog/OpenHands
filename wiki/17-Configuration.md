17-Configuration

# Configuration

OpenHands is configured through a tree of pydantic models rooted at `OpenHandsConfig`. A config object is assembled from four layers: hard-coded model defaults, a `config.toml` file, environment variables and (for the CLI/headless entry points) command-line arguments. In server mode, per-user `Settings` (stored in `settings.json` or a database) then override a deep copy of that global config for every new conversation.

This page explains the structure and the loading pipeline. Every key, type and default is listed in [Configuration Reference](17.1-Configuration-Reference.md).

## Key files

| File | Contents |
|---|---|
| `openhands/core/config/openhands_config.py` | `OpenHandsConfig`, the root model (`[core]` section plus nested sub-configs), and the accessors `get_llm_config()`, `get_agent_config()`, `get_llm_config_from_agent()` |
| `openhands/core/config/llm_config.py` | `LLMConfig` with `from_toml_section()` for `[llm]` and `[llm.<name>]` |
| `openhands/core/config/agent_config.py` | `AgentConfig` with `from_toml_section()` for `[agent]` and `[agent.<Name>]` |
| `openhands/core/config/sandbox_config.py` | `SandboxConfig` (`[sandbox]`) |
| `openhands/core/config/security_config.py` | `SecurityConfig` (`[security]`) |
| `openhands/core/config/condenser_config.py` | The `CondenserConfig` union of ten condenser config models, `condenser_config_from_toml_section()`, `create_condenser_config()` |
| `openhands/core/config/mcp_config.py` | `MCPConfig`, `MCPSSEServerConfig`, `MCPStdioServerConfig`, `MCPSHTTPServerConfig`, `OpenHandsMCPConfig` |
| `openhands/core/config/kubernetes_config.py` | `KubernetesConfig` (`[kubernetes]`) |
| `openhands/core/config/model_routing_config.py` | `ModelRoutingConfig` (`[model_routing]`) |
| `openhands/core/config/cli_config.py` | `CLIConfig` (only `vi_mode`) |
| `openhands/core/config/extended_config.py` | `ExtendedConfig`, a free-form `RootModel[dict]` for `[extended]` |
| `openhands/core/config/config_utils.py` | Constants `OH_DEFAULT_AGENT = 'CodeActAgent'`, `OH_MAX_ITERATIONS = 500`, `DEFAULT_WORKSPACE_MOUNT_PATH_IN_SANDBOX = '/workspace'`; `model_defaults_to_dict()` / `get_field_info()` for serialising the schema |
| `openhands/core/config/utils.py` | The loading pipeline: `load_openhands_config`, `load_from_toml`, `load_from_env`, `finalize_config`, `register_custom_agents`, `setup_config_from_args`, and the named-section helpers `get_llm_config_arg`, `get_agent_config_arg`, `get_condenser_config_arg`, `get_model_routing_config_arg`, `get_llms_for_routing_config` |
| `openhands/core/config/arg_utils.py` | argparse builders: `get_cli_parser`, `get_headless_parser`, `get_evaluation_parser` |
| `config.template.toml` | Annotated sample `config.toml` at the repository root |
| `openhands/storage/data_models/settings.py` | `Settings`, the per-user persisted settings used by the server and CLI |
| `openhands/server/config/server_config.py` | `ServerConfig`, the env-driven server wiring (pluggable store/manager/auth classes) |
| `frontend/.env.sample` | Vite build/dev variables for the frontend |

## Structure of `OpenHandsConfig`

`OpenHandsConfig` holds flat "core" fields (runtime, file store, iteration limits, workspace paths and so on) plus nested models. LLM and agent configs are dictionaries keyed by name. The default entries are named `'llm'` and `'agent'`.

```mermaid
classDiagram
    class OpenHandsConfig {
        +dict~str,LLMConfig~ llms
        +dict~str,AgentConfig~ agents
        +str default_agent
        +str runtime
        +str file_store
        +int max_iterations
        +get_llm_config(name)
        +get_agent_config(name)
        +get_llm_config_from_agent(name)
        +get_agent_to_llm_config_map()
    }
    class LLMConfig {
        +str model
        +SecretStr api_key
        +str base_url
        +bool for_routing
    }
    class AgentConfig {
        +str llm_config
        +str classpath
        +bool enable_browsing
        +CondenserConfig condenser
    }
    class ModelRoutingConfig {
        +str router_name
        +dict llms_for_routing
    }
    class CondenserConfig {
        <<union>>
        type
    }
    OpenHandsConfig --> "many" LLMConfig : llms
    OpenHandsConfig --> "many" AgentConfig : agents
    OpenHandsConfig --> SandboxConfig : sandbox
    OpenHandsConfig --> SecurityConfig : security
    OpenHandsConfig --> MCPConfig : mcp
    OpenHandsConfig --> KubernetesConfig : kubernetes
    OpenHandsConfig --> CLIConfig : cli
    OpenHandsConfig --> ExtendedConfig : extended
    AgentConfig --> CondenserConfig : condenser
    AgentConfig --> ModelRoutingConfig : model_routing
    AgentConfig --> ExtendedConfig : extended
    ModelRoutingConfig --> "many" LLMConfig : llms_for_routing
```

All models except `ExtendedConfig`, `MCPSSEServerConfig`/`MCPStdioServerConfig`/`MCPSHTTPServerConfig` and `BrowserOutputCondenserConfig` use `ConfigDict(extra='forbid')`. An unknown key in a typed section therefore fails validation instead of being ignored. What happens next depends on the section (see "Error handling" below).

### Resolving which LLM an agent uses

- `get_llm_config(name='llm')` returns `llms[name]`. If the name is missing, it logs a warning and falls back to `llms['llm']`, creating a default `LLMConfig()` if necessary.
- `get_agent_config(name='agent')` returns `agents[name]`, or else the default `agents['agent']`.
- `get_llm_config_from_agent(name)` looks up the agent config and follows its `llm_config` field (an LLM section name), defaulting to `'llm'`.
- `get_agent_to_llm_config_map()` builds `{agent_name: LLMConfig}` for every configured agent. The server passes it into `AgentSession.start()` so delegates get the right LLM (see [Agent Delegation](4.3-Agent-Delegation.md)).

`OpenHandsConfig.model_post_init` records a schema snapshot in the class variable `defaults_dict` (via `model_defaults_to_dict`) the first time an instance is created.

## Loading pipeline

```mermaid
flowchart TD
    A["OpenHandsConfig() defaults"] --> B["load_from_toml(config, config_file)"]
    B --> C["load_from_env(config, os.environ)"]
    C --> D["finalize_config(config)"]
    D --> E["register_custom_agents(config)"]
    E --> F{"entry point"}
    F -->|"server: openhands/server/shared.py"| G["global config"]
    F -->|"CLI / headless"| H["setup_config_from_args(args)"]
    H --> I["CLI: apply ~/.openhands settings.json"]
    G --> J["per conversation: deepcopy + Settings overrides"]
```

`load_openhands_config(set_logging_levels=True, config_file='config.toml')` in `openhands/core/config/utils.py` runs the first four steps in order. Later steps override earlier ones, so environment variables beat `config.toml`, which beats code defaults. When `set_logging_levels` is true, it also copies `config.debug` and `config.disable_color` into `openhands.core.logger.DEBUG` and `DISABLE_COLOR_PRINTING`. The module calls `load_dotenv()` on import, so a `.env` file in the working directory is folded into `os.environ` before any of this runs. `openhands/server/shared.py` calls `load_dotenv()` as well.

### 1. Defaults

Every field has a pydantic default. Some defaults are computed:
- `mcp_host` defaults to `localhost:{port}`, where `port` is read from the `port` environment variable (fallback 3000).
- `SandboxConfig.user_id` defaults to `os.getuid()` (1000 on platforms without it).
- `LLMConfig.log_completions_folder` defaults to `<LOG_DIR>/completions`.

`LLMConfig.model_post_init` also changes values after construction:
- `reasoning_effort` becomes `'high'` unless the model contains `gemini-2.5-pro`.
- Azure models (`model` starting with `azure`) get `api_version='2024-12-01-preview'` if none is set.
- `openrouter_site_url`/`openrouter_app_name` are exported to `OR_SITE_URL`/`OR_APP_NAME`.
- AWS credentials and region are exported to `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_REGION_NAME` for LiteLLM Bedrock.

### 2. `load_from_toml`

`load_from_toml(cfg, toml_file='config.toml')` returns silently if the file does not exist. On a TOML decode error it logs a warning and applies nothing. Otherwise it handles each section as follows:

| TOML section | Handling |
|---|---|
| `[core]` | Each key that exists as an attribute on `OpenHandsConfig` is assigned with `setattr`. Strings for `SecretStr` fields (for example `search_api_key`, `jwt_secret`) are wrapped in `SecretStr`. Unknown keys log `Unknown config key`. A missing `[core]` logs a warning. |
| `[agent]`, `[agent.<Name>]` | `AgentConfig.from_toml_section()`; each resulting entry is stored with `set_agent_config(conf, name)`. |
| `[llm]`, `[llm.<name>]` | `LLMConfig.from_toml_section()`; each entry is stored with `set_llm_config(conf, name)`. |
| `[security]` | `SecurityConfig.from_toml_section()` replaces `cfg.security`. |
| `[model_routing]` | `ModelRoutingConfig.from_toml_section()` is assigned to the **default agent's** `model_routing`. `llms_for_routing` is then filled with every loaded LLM whose `for_routing = true`. |
| `[sandbox]` | `SandboxConfig.from_toml_section()` replaces `cfg.sandbox`. |
| `[mcp]` | `MCPConfig.from_toml_section()` (normalises bare URL strings to `{url: ...}`, validates URLs and rejects duplicate SSE URLs) replaces `cfg.mcp`. |
| `[kubernetes]` | `KubernetesConfig.from_toml_section()` replaces `cfg.kubernetes`. |
| `[condenser]` | `condenser_config_from_toml_section(data, cfg.llms)` is assigned to the **default agent's** `condenser`. For `type = "llm"` or `"llm_attention"`, a string `llm_config` is resolved against the already-loaded `cfg.llms` (falling back to `llms['llm']`). Invalid data degrades to `NoOpCondenserConfig`. |
| *(no `[condenser]`)* | If `cfg.enable_default_condenser` is true (the default), the default agent gets `LLMSummarizingCondenserConfig(llm_config=cfg.get_llm_config())`. |
| `[extended]` | Wrapped as `ExtendedConfig(dict)` into `cfg.extended`. |

Sections are processed in this order: core, agent, llm, security, model_routing, sandbox, mcp, kubernetes, condenser, extended. Agents are parsed before LLMs, but agents only hold the *name* of an LLM section, so the order does not matter for resolution. Any other top-level section logs `Unknown section [...]`.

#### Named LLM and agent sections

`LLMConfig.from_toml_section` and `AgentConfig.from_toml_section` share the same inheritance rule. Non-table keys of `[llm]` (or `[agent]`) form the base config, stored as `'llm'` (or `'agent'`). Each sub-table (`[llm.foo]`, `[agent.Bar]`) is built as `{**base.model_dump(), **overrides}`, so **named sections inherit every unspecified value from the base section**.

```toml
[llm]
model = "claude-sonnet-4-20250514"
num_retries = 5

[llm.cheap]            # inherits num_retries = 5
model = "gpt-4o-mini"
for_routing = true     # also picked up by [model_routing]

[agent]
enable_prompt_extensions = false

[agent.RepoExplorerAgent]
llm_config = "cheap"   # this agent uses [llm.cheap]

[agent.CustomAgent]
classpath = "my_package.my_module.MyCustomAgent"
```

For agent sub-sections, the model used for validation depends on the agent class:
- If `classpath` is set, the class is loaded with `get_impl(Agent, classpath)` and validated with that class's `config_model`.
- Otherwise `Agent.get_cls(name)` is tried, so built-in agents such as `CodeActAgent` can define a richer config subclass.
- If neither works, plain `AgentConfig` is used.

`Agent.config_model` defaults to `AgentConfig` (`openhands/controller/agent.py`). After loading, `register_custom_agents()` calls `Agent.register(name, cls)` for every agent config with a `classpath`, which makes `[agent.CustomAgent]` selectable as an agent named `CustomAgent`. See [Agents](5-Agents.md) and [Extension Points](20-Extension-Points.md).

A sub-section that fails validation is skipped with a warning. A base section that fails validation falls back to defaults.

#### Error handling

| Section | On invalid content |
|---|---|
| `[core]` | No validation at assignment; unknown keys warn |
| `[llm]`, `[agent]` | Warning; base falls back to defaults, bad sub-sections are skipped |
| `[sandbox]`, `[security]`, `[mcp]` | `from_toml_section` raises `ValueError`, which `load_from_toml` re-raises (startup fails) |
| `[kubernetes]`, `[model_routing]`, `[condenser]`, `[extended]` | Warning; values not applied (condenser falls back to no-op) |

Note that `config.template.toml` has drifted slightly from the models:
- `[llm.draft_editor]` contains `correct_num`, which `LLMConfig` (with `extra='forbid'`) rejects, so that section is skipped with a warning.
- The commented `enable_security_analyzer` key in `[security]` does not exist on `SecurityConfig`. If you uncomment it, startup fails.
- The template sets `[condenser] type = "noop"`. Without a `[condenser]` section the code default is the LLM summarizing condenser.

### 3. `load_from_env`

`load_from_env(cfg, env_or_toml_dict)` walks the model fields recursively and computes an environment variable name for each one. It runs three passes:

1. `set_attr_from_env(cfg)` with no prefix. Root fields map to their upper-cased name (`RUNTIME`, `MAX_ITERATIONS`, `DEBUG`, `SEARCH_API_KEY`, `WORKSPACE_BASE`, ...). Nested `BaseModel` fields recurse with prefix `<field_name>_`, giving `SANDBOX_TIMEOUT`, `SANDBOX_VOLUMES`, `SECURITY_CONFIRMATION_MODE`, `MCP_SHTTP_SERVERS`, `KUBERNETES_NAMESPACE`, `CLI_VI_MODE`.
2. `set_attr_from_env(cfg.get_llm_config(), 'LLM_')` for the default LLM: `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_NUM_RETRIES`, ...
3. `set_attr_from_env(cfg.get_agent_config(), 'AGENT_')` for the default agent: `AGENT_ENABLE_BROWSING`, `AGENT_LLM_CONFIG`, ...

Type conversion rules:
- Empty values are skipped, so the existing value stays.
- Optional types are unwrapped to their non-`None` type.
- `bool` is true for `"true"` or `"1"` (case-insensitive).
- `dict` and `list` values are parsed with `ast.literal_eval`. A list whose element type is a pydantic model (for example `MCP_SHTTP_SERVERS='[{"url": "https://..."}]'`) has each dict converted into that model.
- Any other type is converted by calling the type, such as `int(value)` or `SecretStr(value)`.
- A conversion error is logged and the field keeps its previous value.

Caveats that follow from the implementation:
- Environment variables only reach the **default** `llm` and `agent` entries. Named sections such as `[llm.cheap]` inherited from `[llm]` at TOML time and are not touched by `LLM_*` variables. `llms` and `agents` are dicts, not models, so pass 1 does not descend into them.
- The nested prefix is the immediate field name only, not cumulative. For example, the default agent's `model_routing.router_name` is read from `MODEL_ROUTING_ROUTER_NAME` rather than `AGENT_MODEL_ROUTING_ROUTER_NAME`.
- Fields of `Literal` type (condenser `type`) cannot be set through the environment.

### 4. `finalize_config`

`finalize_config(cfg)` applies derived settings and validation:
- **Volumes and workspace.** Using `workspace_base` or `workspace_mount_path` logs a deprecation warning that points to `SANDBOX_VOLUMES`. If `sandbox.volumes` is set, it is split on commas and each mount on `:`. A mount whose container path is `/workspace` sets `workspace_mount_path`, `workspace_base` (the absolute host path) and `workspace_mount_path_in_sandbox='/workspace'`. If no such mount exists, both workspace paths are reset to `None`. Mounts with fewer than 2 or more than 3 parts raise `ValueError`. Without volumes, the legacy `workspace_base` is made absolute, `workspace_mount_path` defaults to it, and `workspace_mount_rewrite` (`from:to`) is applied.
- **Paths.** Every `LLMConfig.log_completions_folder` is made absolute, and `cache_dir` is created.
- **macOS warning.** It warns about Docker Desktop versions when `sandbox.use_host_network` is used on macOS.
- **JWT secret.** If `jwt_secret` is unset, `get_or_create_jwt_secret()` reads `.jwt_secret` from the configured file store (`get_file_store(file_store, file_store_path)`) or writes a new `uuid4().hex`.
- **CLI runtime.** When `runtime == 'cli'`, `enable_jupyter` and `enable_browsing` are switched off for every agent, because `CLIRuntime` supports neither (see [Runtime Implementations](8.3-Runtime-Implementations.md)).

### 5. Command-line arguments (`arg_utils.py`)

`openhands/core/config/arg_utils.py` defines three parsers:

| Parser | Used by | Arguments |
|---|---|---|
| `get_headless_parser()` | `openhands/core/main.py` (via `parse_arguments()`) | common and headless arguments |
| `get_evaluation_parser()` | evaluation harnesses | common, headless and `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids` |
| `get_cli_parser()` | `openhands` CLI entry | subcommands `serve` (`--mount-cwd`, `--gpu`) and `cli` (common arguments plus `--override-cli-mode`); top-level `--conversation` |

The common arguments are `--config-file` (default `config.toml`), `-t/--task`, `-f/--file`, `-n/--name`, `--log-level`, `-l/--llm-config`, `--agent-config` and `-v/--version`. The headless-specific arguments are `-d/--directory`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--no-auto-continue` and `--selected-repo`.

`setup_config_from_args(args)`, shared by `openhands/core/main.py` and `openhands/cli/main.py`, calls `load_openhands_config(config_file=args.config_file)` and then applies the arguments with the highest precedence:
- `-l NAME` replaces the default `llm` entry with the named LLM config. It looks first in the already-loaded `config.llms`, then in `args.config_file` via `get_llm_config_arg()`, then in `~/.openhands/config.toml`. If none has it, it raises `ValueError`.
- `-c` sets `default_agent`.
- `-i` sets `max_iterations` and `-b` sets `max_budget_per_task`.
- `--selected-repo` sets `sandbox.selected_repo`.

`--agent-config` is defined in the parser, and `get_agent_config_arg()` exists in `utils.py`, but nothing in the `openhands/` package uses them.

The interactive CLI (`openhands/cli/main.py`) adds a further layer. It loads `~/.openhands/settings.json` through `FileSettingsStore`. If no `-l` was given and the loaded LLM has no model or API key, it copies `llm_model`/`llm_api_key`/`llm_base_url` from the settings. It also applies `confirmation_mode` and `search_api_key` (only if not set in TOML), and chooses an LLM summarizing condenser or a no-op condenser from `enable_default_condenser`. When `config.toml` is missing from the current directory, `openhands/cli` falls back to `~/.openhands/config.toml`. See [CLI](15-CLI.md).

## Server mode: Settings override config per conversation

In the web server, `openhands/server/shared.py` loads one process-wide `config = load_openhands_config()` at import time. User-facing preferences live in the `Settings` model (`openhands/storage/data_models/settings.py`), which a `SettingsStore` persists. The default `FileSettingsStore` writes `settings.json` in the file store. See [Storage](12-Storage.md).

| `Settings` field | Overrides |
|---|---|
| `agent` | agent class (falls back to `config.default_agent`) |
| `max_iterations` | `config.max_iterations` |
| `security_analyzer`, `confirmation_mode` | `config.security.*` (only when not `None`) |
| `llm_model`, `llm_api_key`, `llm_base_url` | default `LLMConfig.model/api_key/base_url` |
| `sandbox_base_container_image`, `sandbox_runtime_container_image` | `config.sandbox.*` |
| `sandbox_api_key` | `config.sandbox.api_key` |
| `remote_runtime_resource_factor` | `config.sandbox.remote_runtime_resource_factor` (written to the global config when settings are saved) |
| `mcp_config` | merged into `config.mcp` via `MCPConfig.merge()` |
| `search_api_key` | `config.search_api_key` |
| `max_budget_per_task` | `config.max_budget_per_task` |
| `enable_default_condenser`, `condenser_max_size` | replaces the agent's condenser with a pipeline |
| `git_user_name`, `git_user_email` | `config.git_user_*` |

`Settings` also holds UI-only preferences (`language`, `enable_sound_notifications`, `enable_proactive_conversation_starters`, `enable_solvability_analysis`, `user_consents_to_analytics`, `email`, `email_verified`) and a frozen `secrets_store: UserSecrets`.

```mermaid
sequenceDiagram
    participant Auth as DefaultUserAuth
    participant CM as StandaloneConversationManager
    participant U as "utils.create_registry_and_conversation_stats"
    participant S as Session
    Auth->>Auth: "settings_store.load()"
    Auth->>Auth: "settings.merge_with_config_settings()"
    CM->>U: "(shared config, sid, user_id, settings)"
    U->>U: "setup_llm_config: deepcopy(config), set llm model/api_key/base_url"
    U-->>CM: "LLMRegistry, ConversationStats, per-conversation config"
    CM->>S: "Session(config=copy)"
    CM->>S: "initialize_agent(settings, ...)"
    S->>S: "apply security, sandbox, git, MCP, budget, condenser overrides"
    S->>S: "AgentSession.start(config, agent, max_iterations, ...)"
```

Step by step:
1. `DefaultUserAuth.get_user_settings()` (`openhands/server/user_auth/default_user_auth.py`) loads stored settings and calls `Settings.merge_with_config_settings()`. This builds `Settings.from_config()` from a fresh `load_openhands_config()` (returning `None` if the default LLM has no API key) and prepends the `config.toml` MCP servers to the stored ones.
2. `create_registry_and_conversation_stats()` (`openhands/utils/utils.py`) calls `setup_llm_config()`, which **deep-copies** the global config and writes `llm_model`, `llm_api_key` and `llm_base_url` into the default LLM. Per-user overrides therefore never leak into the shared config. An `LLMRegistry` is built from this copy (see [LLM Registry and Metrics](6.1-LLM-Registry-and-Metrics.md)).
3. `Session.initialize_agent()` (`openhands/server/session/session.py`) applies the remaining overrides to its copy. It merges `settings.mcp_config` into `config.mcp`, then appends the default OpenHands MCP server from `OpenHandsMCPConfigImpl.create_default_mcp_server_config(config.mcp_host, ...)` (an SHTTP server at `http://{mcp_host}/mcp/mcp`, plus a Tavily stdio server when `search_api_key` starts with `tvly-`). If `settings.enable_default_condenser` is true, it replaces the agent condenser with `CondenserPipelineConfig[ConversationWindowCondenserConfig, BrowserOutputCondenserConfig(attention_window=2), LLMSummarizingCondenserConfig(keep_first=4, max_size=condenser_max_size or 120)]`. See [Condensers](7.2-Condensers.md) and [MCP Integration](9-MCP-Integration.md).
4. `ConversationInitData` (`openhands/server/session/conversation_init_data.py`) subclasses `Settings` and adds per-conversation data: `git_provider_tokens`, `custom_secrets`, `selected_repository`, `selected_branch`, `replay_json`, `conversation_instructions` and `git_provider`.

The comment in `config.template.toml` ("In Web this is overridden by Session Init") refers to this mechanism. `[security]` values only take effect in the web UI when the user's settings leave the field `None`. See [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md).

## Server wiring: `ServerConfig`

`openhands/server/config/server_config.py` is a separate, environment-driven configuration for the server process (it does not read `config.toml`). `load_server_config()` reads `OPENHANDS_CONFIG_CLS`, resolves it with `get_impl(ServerConfig, ...)` (the base `ServerConfig` when it is unset), instantiates it and calls `verify_config()`.

| Attribute | Default / source |
|---|---|
| `app_mode` | `AppMode.OSS` |
| `github_client_id` | env `GITHUB_APP_CLIENT_ID` |
| `enable_billing` | env `ENABLE_BILLING == 'true'` |
| `hide_llm_settings` | env `HIDE_LLM_SETTINGS == 'true'` |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | env `CONVERSATION_MANAGER_CLASS`, default `...standalone_conversation_manager.StandaloneConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |

`get_config()` returns `APP_MODE`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY` and `FEATURE_FLAGS` (`ENABLE_BILLING`, `HIDE_LLM_SETTINGS`) for the frontend. `shared.py` resolves the store, manager and listener classes from these strings with `get_impl`. The enterprise server swaps in its own `ServerConfig` subclass via `OPENHANDS_CONFIG_CLS` (see [Enterprise Server](18-Enterprise-Server.md)).

Other environment hooks that follow the same pluggable-class pattern:
- `OPENHANDS_MCP_CONFIG_CLS` replaces `OpenHandsMCPConfig` (in `mcp_config.py`).
- `OPENHANDS_CONVERSATION_VALIDATOR_CLS` (`openhands/storage/conversation/conversation_validator.py`).
- `REDIS_HOST` / `REDIS_PASSWORD` enable the Socket.IO Redis manager (in `shared.py`).

## Frontend environment

`frontend/.env.sample` lists the Vite variables used when building or running the React app (see [Frontend](16-Frontend.md)):

| Variable | Sample value | Meaning |
|---|---|---|
| `VITE_BACKEND_BASE_URL` | `localhost:3000` | Backend URL without protocol |
| `VITE_BACKEND_HOST` | `127.0.0.1:3000` | Backend host:port for API connections |
| `VITE_MOCK_API` | `false` | Enable MSW API mocking |
| `VITE_MOCK_SAAS` | `false` | Simulate SaaS mode in development |
| `VITE_USE_TLS` | `false` | Use HTTPS/WSS to reach the backend |
| `VITE_FRONTEND_PORT` | `3001` | Dev server port |
| `VITE_INSECURE_SKIP_VERIFY` | `false` | Skip TLS certificate verification |
| `VITE_GITHUB_TOKEN` | (commented) | Token used by some tests |

At runtime the frontend also fetches `ServerConfig.get_config()` (app mode, feature flags) from the backend.

## Precedence summary

| Mode | Highest to lowest |
|---|---|
| Headless (`openhands/core/main.py`) | CLI arguments, environment variables (including `.env`), `config.toml` (`--config-file`), code defaults |
| Interactive CLI | CLI arguments, environment variables, `config.toml` (cwd or `~/.openhands/config.toml`), `~/.openhands/settings.json` (fills in the LLM only if it is unset), code defaults |
| Web server | per-user `Settings`/`ConversationInitData` (applied to a deep copy per conversation), environment variables, `config.toml`, code defaults |

## Extension points

- **Custom agent config models.** Subclass `AgentConfig`, set `config_model` on your `Agent` subclass, and reference it from `[agent.<Name>]`, optionally with `classpath`.
- **`[extended]` / `AgentConfig.extended`.** Free-form dictionaries (`ExtendedConfig`) with attribute and item access, intended for third-party extensions. Nothing in the core package reads them.
- **Named sections.** Use `get_llm_config_arg()`, `get_condenser_config_arg()` and `get_model_routing_config_arg()` to load individual named sections (used by evaluation scripts and the `-l` flag).
- **Pluggable server classes.** Set `OPENHANDS_CONFIG_CLS`, `CONVERSATION_MANAGER_CLASS` or `OPENHANDS_MCP_CONFIG_CLS`. See [Extension Points](20-Extension-Points.md).
