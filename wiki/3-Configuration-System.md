3-Configuration System

# Configuration System

OpenHands is configured through a single, strongly-typed Pydantic model tree rooted at `OpenHandsConfig` (`openhands/core/config/openhands_config.py`). Values are layered from code defaults, an optional `config.toml`, environment variables (including a `.env` file), command-line flags and — in GUI/server mode — per-user `Settings` that are applied when a conversation starts. A separate, much smaller `ServerConfig` (`openhands/server/config/server_config.py`) selects pluggable server-side implementations (stores, conversation manager, auth) and feature flags exposed to the frontend.

This page describes the overall structure, the loading pipeline and precedence rules, and the server-side configuration. Field-by-field detail for the most important sections (`[llm]`, `[agent]`, `[sandbox]`, `[security]`, `[condenser]`, `[kubernetes]`, `[model_routing]`) is in the subpage [LLM, Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md).

## Responsibilities

| Concern | Where it lives |
|---|---|
| Typed schema for every option, with defaults | `openhands/core/config/*_config.py` (Pydantic `BaseModel`s, almost all with `extra='forbid'`) |
| Reading `config.toml` | `load_from_toml()` in `openhands/core/config/utils.py` |
| Reading environment variables | `load_from_env()` in `openhands/core/config/utils.py` |
| Post-processing / derived values | `finalize_config()` in `openhands/core/config/utils.py` |
| Custom agent registration from config | `register_custom_agents()` in `openhands/core/config/utils.py` |
| CLI argument parsing | `openhands/core/config/arg_utils.py` (`get_cli_parser`, `get_headless_parser`, `get_evaluation_parser`) |
| Applying CLI flags on top of TOML/env | `setup_config_from_args()` in `openhands/core/config/utils.py` |
| Server implementation selection & frontend flags | `ServerConfig` / `load_server_config()` in `openhands/server/config/server_config.py` |
| Per-user overrides (GUI) | `Settings` (`openhands/storage/data_models/settings.py`), applied by `setup_llm_config()` (`openhands/utils/utils.py`) and `Session.initialize_agent()` (`openhands/server/session/session.py`) |
| Documented example of every TOML key | `config.template.toml` at the repository root |

## Configuration model tree

`OpenHandsConfig` is the root object passed almost everywhere (`AgentController` setup, runtimes, the server's `ConversationManager`, the resolver, evaluation harnesses). It aggregates the section models below.

```mermaid
classDiagram
    class OpenHandsConfig {
        +dict~str,LLMConfig~ llms
        +dict~str,AgentConfig~ agents
        +str default_agent
        +str runtime
        +SandboxConfig sandbox
        +SecurityConfig security
        +MCPConfig mcp
        +KubernetesConfig kubernetes
        +CLIConfig cli
        +ExtendedConfig extended
        +get_llm_config(name)
        +get_agent_config(name)
        +get_llm_config_from_agent(name)
        +get_agent_to_llm_config_map()
    }
    class LLMConfig
    class AgentConfig {
        +str llm_config
        +str classpath
        +CondenserConfig condenser
        +ModelRoutingConfig model_routing
        +ExtendedConfig extended
    }
    class SandboxConfig
    class SecurityConfig
    class MCPConfig
    class KubernetesConfig
    class CLIConfig
    class ExtendedConfig
    class ModelRoutingConfig {
        +str router_name
        +dict llms_for_routing
    }
    class CondenserConfig {
        <<union>>
    }
    OpenHandsConfig "1" o-- "*" LLMConfig : llms
    OpenHandsConfig "1" o-- "*" AgentConfig : agents
    OpenHandsConfig o-- SandboxConfig
    OpenHandsConfig o-- SecurityConfig
    OpenHandsConfig o-- MCPConfig
    OpenHandsConfig o-- KubernetesConfig
    OpenHandsConfig o-- CLIConfig
    OpenHandsConfig o-- ExtendedConfig
    AgentConfig o-- CondenserConfig
    AgentConfig o-- ModelRoutingConfig
    AgentConfig o-- ExtendedConfig
    ModelRoutingConfig o-- LLMConfig
```

| Model | File | TOML section | Notes |
|---|---|---|---|
| `OpenHandsConfig` | `openhands/core/config/openhands_config.py` | `[core]` | Root object; `[core]` keys map to its top-level fields |
| `LLMConfig` | `openhands/core/config/llm_config.py` | `[llm]`, `[llm.<name>]` | Stored in `OpenHandsConfig.llms`; default under key `'llm'` |
| `AgentConfig` | `openhands/core/config/agent_config.py` | `[agent]`, `[agent.<name>]` | Stored in `OpenHandsConfig.agents`; default under key `'agent'` |
| `SandboxConfig` | `openhands/core/config/sandbox_config.py` | `[sandbox]` | Runtime container options |
| `SecurityConfig` | `openhands/core/config/security_config.py` | `[security]` | `confirmation_mode`, `security_analyzer` |
| `CondenserConfig` (union) | `openhands/core/config/condenser_config.py` | `[condenser]` | Assigned to the default agent's `condenser` |
| `ModelRoutingConfig` | `openhands/core/config/model_routing_config.py` | `[model_routing]` | Assigned to the default agent's `model_routing` |
| `MCPConfig` | `openhands/core/config/mcp_config.py` | `[mcp]` | `sse_servers`, `stdio_servers`, `shttp_servers` — see [MCP Integration](13-MCP-Integration.md) |
| `KubernetesConfig` | `openhands/core/config/kubernetes_config.py` | `[kubernetes]` | Used by `KubernetesRuntime` |
| `CLIConfig` | `openhands/core/config/cli_config.py` | *(none — not parsed by `load_from_toml`)* | Single field `vi_mode`; settable via env `CLI_VI_MODE` |
| `ExtendedConfig` | `openhands/core/config/extended_config.py` | `[extended]` | Free-form `RootModel[dict]`, attribute and item access |

Named groups are the key mechanism for multiple LLMs/agents: `OpenHandsConfig.get_llm_config(name)` returns `llms[name]`, falling back (with a warning) to the default `'llm'` entry, which is created lazily if missing. `get_agent_config(name)` behaves the same for agents. `get_llm_config_from_agent_config()` resolves an agent's `llm_config` group name (or `'llm'` if unset), so a TOML such as `[agent.RepoExplorerAgent] llm_config = 'gpt3'` binds that agent to `[llm.gpt3]`.

### Key `[core]` options (`OpenHandsConfig` fields)

| Field | Default | Purpose |
|---|---|---|
| `default_agent` | `'CodeActAgent'` (`OH_DEFAULT_AGENT`) | Agent class name used when none is selected |
| `runtime` | `'docker'` | Runtime key resolved by `get_runtime_cls()` (`docker`, `remote`, `local`, `kubernetes`, `cli`, third-party, or a class path) — see [Runtime](9-Runtime.md) |
| `max_iterations` | `500` (`OH_MAX_ITERATIONS`) | Iteration limit for the controller |
| `max_budget_per_task` | `None` | Cost budget; controller stops when exceeded |
| `file_store` / `file_store_path` | `'local'` / `'~/.openhands'` | Storage backend for events/settings — see [Storage](11-Storage.md) |
| `file_store_web_hook_url`, `file_store_web_hook_headers`, `file_store_web_hook_batch` | `None`, `None`, `False` | Optional web-hook file store wrapper |
| `enable_browser` | `True` | Start the browser environment in the runtime |
| `save_trajectory_path`, `save_screenshots_in_trajectory`, `replay_trajectory_path` | `None`, `False`, `None` | Trajectory persistence/replay |
| `search_api_key` | `None` (`SecretStr`) | Tavily key; adds a `tavily` stdio MCP server when it starts with `tvly-` |
| `workspace_base`, `workspace_mount_path_in_sandbox` | `None`, `'/workspace'` | Workspace location (prefer `sandbox.volumes`) |
| `workspace_mount_path`, `workspace_mount_rewrite` | `None` | Deprecated |
| `cache_dir` | `'/tmp/cache'` | Created by `finalize_config()` |
| `run_as_openhands` | `True` | Run sandbox processes as the `openhands` user |
| `init_git_in_empty_workspace` | `False` | Initialise git in an empty workspace |
| `jwt_secret` | `None` | Filled from / persisted to `.jwt_secret` in the file store by `finalize_config()` |
| `debug`, `disable_color` | `False` | Copied to `openhands.core.logger.DEBUG` / `DISABLE_COLOR_PRINTING` |
| `file_uploads_max_file_size_mb`, `file_uploads_restrict_file_types`, `file_uploads_allowed_extensions` | `0`, `False`, `['.*']` | Upload limits for the server |
| `cli_multiline_input` | `False` | CLI/headless task input mode |
| `conversation_max_age_seconds` | `864000` | Server auto-closes older conversations |
| `enable_default_condenser` | `True` | Use an LLM summarising condenser when `[condenser]` is absent |
| `max_concurrent_conversations` | `3` | Per-user concurrent agent loops |
| `mcp_host` | `localhost:{port env or 3000}` | Host of OpenHands' built-in MCP server |
| `git_user_name`, `git_user_email` | `'openhands'`, `'openhands@all-hands.dev'` | Identity for agent commits |

`OpenHandsConfig.model_post_init()` also populates the class variable `defaults_dict` via `model_defaults_to_dict()` (`openhands/core/config/config_utils.py`), a nested `{type, optional, default}` description of every field produced with `get_field_info()`.

## Loading pipeline and precedence

The canonical entry point is `load_openhands_config(set_logging_levels=True, config_file='config.toml')`:

```python
config = OpenHandsConfig()          # 1. code defaults
load_from_toml(config, config_file) # 2. config.toml
load_from_env(config, os.environ)   # 3. environment (incl. .env via load_dotenv())
finalize_config(config)             # 4. derived values / validation
register_custom_agents(config)      # 5. Agent.register() for [agent.X] classpath entries
```

`openhands/core/config/utils.py` calls `load_dotenv()` at import time, so a `.env` file in the working directory is merged into `os.environ` before step 3.

```mermaid
flowchart TD
    D["OpenHandsConfig() defaults"] --> T["load_from_toml(config.toml)"]
    T --> E["load_from_env(os.environ)"]
    DOT[".env via load_dotenv()"] -.-> E
    E --> F["finalize_config()"]
    F --> R["register_custom_agents()"]
    R --> L["load_openhands_config() result"]
    L --> CLI["setup_config_from_args(args)<br/>-l / -c / -i / -b / --selected-repo"]
    L --> SRV["openhands/server/shared.py<br/>global config"]
    CLI --> HL["openhands/core/main.py (headless)"]
    CLI --> TUI["openhands/cli/main.py<br/>+ ~/.openhands settings.json"]
    SRV --> US["setup_llm_config(config, Settings)<br/>deepcopy + user LLM"]
    US --> SI["Session.initialize_agent()<br/>security, sandbox images, MCP, condenser"]
```

Effective precedence (highest first):

| Rank | Source | Applied by | Scope |
|---|---|---|---|
| 1 | Per-user `Settings` (GUI) | `setup_llm_config()`, `Session.initialize_agent()` | Server mode, per conversation (on a deep copy for LLM settings) |
| 2 | Command-line flags | `setup_config_from_args()` | Headless (`openhands/core/main.py`) and CLI (`openhands/cli/main.py`) |
| 3 | Environment variables / `.env` | `load_from_env()` | All modes |
| 4 | `config.toml` (or `--config-file`) | `load_from_toml()` | All modes |
| 5 | Pydantic field defaults | model definitions | All modes |

In the terminal CLI, `~/.openhands/settings.json` sits *below* `config.toml`: `openhands/cli/main.py` copies `settings.llm_model`/`llm_api_key`/`llm_base_url` only when no `-l` flag was passed and the loaded default LLM lacks a model or API key.

### TOML loading (`load_from_toml`)

* A missing file is silently ignored; a parse error logs a warning and leaves defaults.
* `[core]` keys are set with `setattr` if the attribute exists (string values become `SecretStr` when the field type is `SecretStr` or a union containing it); unknown keys log `Unknown config key`.
* `[agent]` and `[llm]` go through `AgentConfig.from_toml_section()` / `LLMConfig.from_toml_section()`: non-table keys form the default config, each sub-table (`[llm.foo]`, `[agent.Bar]`) is **merged over the default** and stored under its own name.
* `[security]`, `[sandbox]`, `[mcp]`, `[kubernetes]` each use their model's `from_toml_section()`; validation errors in `[security]`, `[sandbox]` and `[mcp]` are re-raised as `ValueError('Error in [...] section in config.toml')`.
* `[model_routing]` is attached to the default agent config, and its `llms_for_routing` is filled with every `[llm.*]` group that has `for_routing = true`.
* `[condenser]` is parsed by `condenser_config_from_toml_section()` and attached to the default agent. If the section is absent and `enable_default_condenser` is true, an `LLMSummarizingCondenserConfig` using the default LLM is attached instead.
* `[extended]` is wrapped in `ExtendedConfig`.
* Any other top-level section logs `Unknown section [...]`. The known set is `core, extended, agent, llm, security, sandbox, condenser, mcp, kubernetes, model_routing`.

### Environment loading (`load_from_env`)

`load_from_env(cfg, env_or_toml_dict)` walks `model_fields` recursively and computes `ENV_NAME = (prefix + field_name).upper()`:

* Root fields have no prefix: `RUNTIME`, `MAX_ITERATIONS`, `DEFAULT_AGENT`, `DEBUG`, `WORKSPACE_BASE`, `JWT_SECRET`, `SEARCH_API_KEY`, …
* Nested models use the field name as prefix: `SANDBOX_TIMEOUT`, `SANDBOX_VOLUMES`, `SECURITY_CONFIRMATION_MODE`, `KUBERNETES_NAMESPACE`, `CLI_VI_MODE`, `MCP_SHTTP_SERVERS`, …
* After the root walk, the default LLM and default agent are walked with prefixes `LLM_` and `AGENT_` (`LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, `AGENT_ENABLE_BROWSING`, …). Named groups (`[llm.foo]`) cannot be set via env.
* Type casting: `bool` accepts `true`/`1` (case-insensitive); `dict`/`list` fields are parsed with `ast.literal_eval` (e.g. `SANDBOX_RUNTIME_STARTUP_ENV_VARS="{'K':'V'}"`), and lists of Pydantic models (e.g. MCP server lists) are instantiated from dicts; other types are called as constructors (`int(value)`, `SecretStr(value)`, …).
* Empty values are skipped; cast failures log an error and keep the previous value.

### Finalisation (`finalize_config`)

| Step | Behaviour |
|---|---|
| Workspace mounts | Warns if deprecated `workspace_base`/`workspace_mount_path` are used. If `sandbox.volumes` is set, the mount targeting `/workspace` sets `workspace_mount_path`, `workspace_base` (absolute host path) and `workspace_mount_path_in_sandbox`; otherwise both are cleared. Every mount must be `host:container[:mode]` or a `ValueError` is raised. Without `volumes`, `workspace_base` is made absolute and `workspace_mount_rewrite` (`from:to`) is applied. |
| LLM logging | Every `LLMConfig.log_completions_folder` is made absolute |
| macOS host network | Warns about Docker Desktop ≥ 4.29 when `sandbox.use_host_network` on Darwin |
| Cache dir | `cache_dir` is created |
| JWT | If `jwt_secret` is empty, `get_or_create_jwt_secret()` reads/writes `.jwt_secret` in the configured file store |
| CLI runtime | If `runtime == 'cli'`, `enable_jupyter` and `enable_browsing` are forced off for every agent config |

### Command-line overrides (`arg_utils.py`, `setup_config_from_args`)

| Flag | Parser | Effect in `setup_config_from_args()` |
|---|---|---|
| `--config-file` | common | Path passed to `load_openhands_config()` (default `config.toml`) |
| `-l/--llm-config NAME` | common | Uses `config.llms[NAME]` or loads `[llm.NAME]` via `get_llm_config_arg()` from the config file, then `~/.openhands/config.toml`; raises if not found; set as the default `'llm'` |
| `--agent-config NAME` | common | Parsed; consumed by callers via `get_agent_config_arg()` (evaluation scripts) |
| `-c/--agent-cls` | headless | Sets `default_agent` |
| `-i/--max-iterations` | headless | Sets `max_iterations` |
| `-b/--max-budget-per-task` | headless | Sets `max_budget_per_task` |
| `--selected-repo` | headless | Sets `sandbox.selected_repo` |
| `-t`, `-f`, `-n`, `--log-level`, `-v`, `-d`, `--no-auto-continue` | common/headless | Task input, session name, logging, version, working dir, auto-continue — not stored on the config |
| `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids` | evaluation | Used by [Evaluation Framework](18-Evaluation-Framework.md) scripts |

`get_cli_parser()` builds the `openhands` command with `serve` (`--mount-cwd`, `--gpu`) and `cli` (common args + `--override-cli-mode`) subcommands; see [CLI](15-CLI.md). Unless `--override-cli-mode` is truthy, `openhands/cli/main.py` forces `runtime='cli'`, `workspace_base=cwd` (if unset), `security.confirmation_mode=True`, `security.security_analyzer='llm'` and `agent_config.cli_mode=True`.

Helper loaders in `utils.py` read single groups directly from a TOML file: `get_llm_config_arg()`, `get_agent_config_arg()`, `get_condenser_config_arg()` (resolves `llm_config` references for `llm`, `llm_attention`, `structured` types), `get_model_routing_config_arg()` and `get_llms_for_routing_config()`.

## Configuration in server (GUI) mode

`openhands/server/shared.py` loads one process-wide `config = load_openhands_config()` and `server_config = load_server_config()` at import time, builds the `file_store` from `config.file_store*`, and resolves implementation classes with `get_impl()`.

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as "REST route"
    participant CS as "conversation_service"
    participant CM as "ConversationManager"
    participant U as "setup_llm_config()"
    participant S as "Session.initialize_agent()"
    participant AS as "AgentSession.start()"
    FE->>API: POST /api/conversations
    API->>CS: create conversation
    CS->>CS: SettingsStoreImpl.load() (Settings)
    CS->>CS: check llm_api_key (unless bedrock/)
    CS->>CM: ConversationInitData(settings, repo, secrets, mcp_config)
    CM->>U: create_registry_and_conversation_stats(config, sid, user_id, settings)
    U-->>CM: deepcopy(config) with llm.model/api_key/base_url from Settings
    CM->>S: initialize_agent(settings)
    S->>S: override security, sandbox images, git user, search_api_key, sandbox.api_key
    S->>S: merge settings.mcp_config + default OpenHands MCP server
    S->>S: build CondenserPipelineConfig if enable_default_condenser
    S->>AS: start(runtime_name=config.runtime, config, agent, max_iterations, ...)
```

`Session.initialize_agent()` applies these `Settings` → config overrides: `agent` (else `default_agent`), `confirmation_mode`, `security_analyzer`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `git_user_name`, `git_user_email`, `max_iterations`, `max_budget_per_task`, `search_api_key`, `sandbox_api_key`, `mcp_config` (merged via `MCPConfig.merge()`). When `settings.enable_default_condenser` is true it replaces the agent's condenser with a `CondenserPipelineConfig` of `ConversationWindowCondenserConfig`, `BrowserOutputCondenserConfig(attention_window=2)` and `LLMSummarizingCondenserConfig(keep_first=4, max_size=settings.condenser_max_size or 120)`. The settings route (`openhands/server/routes/settings.py`) also writes `remote_runtime_resource_factor` and git identity back to the global config. Conversely, `Settings.from_config()` seeds default settings from `config.toml` when an LLM API key is configured, and `Settings.merge_with_config_settings()` merges TOML MCP servers into stored settings. See [Authentication, Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md).

### `ServerConfig`

| Attribute | Default / source | Purpose |
|---|---|---|
| `config_cls` | env `OPENHANDS_CONFIG_CLS` | Class path of a `ServerConfig` subclass, loaded by `load_server_config()` via `get_impl()`; the OSS `verify_config()` rejects a non-empty value |
| `app_mode` | `AppMode.OSS` | Reported to the frontend as `APP_MODE` |
| `posthog_client_key` | hard-coded key | Analytics key for the frontend |
| `github_client_id` | env `GITHUB_APP_CLIENT_ID` | GitHub OAuth app id |
| `enable_billing` | env `ENABLE_BILLING == 'true'` | Feature flag `ENABLE_BILLING` |
| `hide_llm_settings` | env `HIDE_LLM_SETTINGS == 'true'` | Feature flag `HIDE_LLM_SETTINGS` |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` | `SettingsStoreImpl` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` | `SecretsStoreImpl` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` | `ConversationStoreImpl` |
| `conversation_manager_class` | env `CONVERSATION_MANAGER_CLASS` or `...standalone_conversation_manager.StandaloneConversationManager` | `ConversationManagerImpl` — see [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md) |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` | `MonitoringListenerImpl` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` | User auth implementation |

`ServerConfig.get_config()` returns `APP_MODE`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY` and `FEATURE_FLAGS` and is served by `GET /api/options/config` in `openhands/server/routes/public.py` (alongside `/models`, `/agents`, `/security-analyzers`). The enterprise server provides `SaaSServerConfig(ServerConfig)` in `enterprise/server/config.py`; see [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

## Extension points

| Mechanism | How to use |
|---|---|
| Custom agent class | `[agent.MyAgent] classpath = "pkg.module.MyAgent"` → `register_custom_agents()` calls `Agent.register('MyAgent', get_impl(Agent, classpath))`; `AgentConfig.from_toml_section()` validates the section with the class's `config_model` |
| Agent-specific config model | Subclass `AgentConfig` and set `config_model` on the `Agent` subclass (`openhands/controller/agent.py`) |
| Custom runtime | `runtime = "pkg.module.MyRuntime"` — `get_runtime_cls()` falls back to `get_impl(Runtime, name)` |
| Server components | Subclass `ServerConfig`, point `OPENHANDS_CONFIG_CLS` at it, and override the `*_class` attributes |
| MCP defaults | env `OPENHANDS_MCP_CONFIG_CLS` selects the `OpenHandsMCPConfig` implementation (`OpenHandsMCPConfigImpl`) |
| Arbitrary settings | `[extended]` (root) and `AgentConfig.extended` hold free-form keys accessible as attributes |

All class-path hooks use `get_impl(base_cls, impl_name)` (`openhands/utils/import_utils.py`), which imports the class, asserts it is the base class or a subclass, and caches the result. See [Extension Points](20-Extension-Points.md).

## Gotchas

* `openhands/core/config/README.md` still refers to `AppConfig`/`load_app_config()`; the current names are `OpenHandsConfig`/`load_openhands_config()`.
* `config.template.toml` documents `enable_security_analyzer` under `[security]` (commented out), but `SecurityConfig` has only `confirmation_mode` and `security_analyzer` and forbids extra keys, so enabling that line would fail validation.
* The template ships `[condenser] type = "noop"` uncommented; copying it verbatim disables the default LLM summarising condenser in headless/CLI mode.
* Because most models use `extra='forbid'`, typos inside `[sandbox]`, `[security]`, `[mcp]` raise errors, while typos inside `[llm.*]`/`[agent.*]` sub-tables cause that group to be skipped with a warning.

## Key source files

| File | Key symbols |
|---|---|
| `openhands/core/config/openhands_config.py` | `OpenHandsConfig`, `get_llm_config`, `get_agent_config`, `get_llm_config_from_agent` |
| `openhands/core/config/utils.py` | `load_openhands_config`, `load_from_toml`, `load_from_env`, `finalize_config`, `register_custom_agents`, `setup_config_from_args`, `get_llm_config_arg`, `get_condenser_config_arg` |
| `openhands/core/config/arg_utils.py` | `get_cli_parser`, `get_headless_parser`, `get_evaluation_parser` |
| `openhands/core/config/config_utils.py` | `OH_DEFAULT_AGENT`, `OH_MAX_ITERATIONS`, `get_field_info`, `model_defaults_to_dict` |
| `openhands/core/config/__init__.py` | Public re-exports |
| `openhands/core/config/extended_config.py`, `cli_config.py`, `kubernetes_config.py`, `mcp_config.py` | Section models |
| `openhands/server/config/server_config.py` | `ServerConfig`, `load_server_config` |
| `openhands/server/shared.py` | Process-wide `config`, `server_config`, `*Impl` classes |
| `openhands/utils/utils.py` | `setup_llm_config`, `create_registry_and_conversation_stats` |
| `openhands/server/session/session.py` | `Session.initialize_agent` (Settings → config) |
| `config.template.toml` | Annotated example of all sections |
