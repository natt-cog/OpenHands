20-Extension Points

# Extension Points

OpenHands is built so that most of its moving parts can be swapped out without forking the core. This page lists every extension mechanism in the codebase. For each one it shows where the mechanism is defined, how an implementation gets selected, and which configuration key or environment variable controls it. Component internals are covered on the linked pages. This page covers only the *plug-in surface*.

There are three styles of extension:

| Style | Mechanism | Examples |
|---|---|---|
| **Name registry** | A class-level dict keyed by a short name, filled in at import time | `Agent._registry`, `CONDENSER_REGISTRY`, `_DEFAULT_RUNTIME_CLASSES`, `SecurityAnalyzers`, `ALL_PLUGINS` |
| **Fully-qualified class override** | A dotted class path resolved with `get_impl()` and checked against a base class | `ServerConfig.*_class`, `OPENHANDS_*_CLS` env vars, `AgentConfig.classpath`, `config.runtime` |
| **Data-driven content** | Files or config entries read at runtime | Microagents (`.openhands/microagents/`), MCP servers (`[mcp]`), `.openhands/setup.sh`, `.openhands/pre-commit.sh` |

```mermaid
flowchart TB
    subgraph Registries["Name registries (import-time)"]
        AR["Agent._registry<br/>openhands/controller/agent.py"]
        CR["CONDENSER_REGISTRY<br/>openhands/memory/condenser/condenser.py"]
        RR["_ALL_RUNTIME_CLASSES<br/>openhands/runtime/__init__.py"]
        SR["SecurityAnalyzers<br/>openhands/security/options.py"]
        PR["ALL_PLUGINS<br/>openhands/runtime/plugins/__init__.py"]
    end
    subgraph Overrides["Class-path overrides via get_impl()"]
        SC["OPENHANDS_CONFIG_CLS -> ServerConfig subclass"]
        SCK["ServerConfig.*_class attributes"]
        ENV["OPENHANDS_*_CLS env vars"]
        CP["AgentConfig.classpath"]
        RT["config.runtime = dotted path"]
    end
    subgraph Data["Data-driven"]
        MA["Microagents (.md files)"]
        MCP["[mcp] servers"]
        SH[".openhands/setup.sh / pre-commit.sh"]
    end
    GI["get_impl(cls, name)<br/>openhands/utils/import_utils.py"]
    SC --> GI
    SCK --> GI
    ENV --> GI
    CP --> GI
    CP --> AR
    RT --> RR
    RR -. "fallback" .-> GI
```

## The `get_impl()` mechanism

Every class-path override goes through `openhands/utils/import_utils.py`:

| Function | Behaviour |
|---|---|
| `import_from(qual_name)` | Splits `a.b.C` into module `a.b` and attribute `C`, imports the module with `importlib.import_module`, and returns the attribute. |
| `get_impl(cls, impl_name)` | Returns `cls` when `impl_name` is `None`. Otherwise imports `impl_name` and **asserts** `cls == impl_class or issubclass(impl_class, cls)`. Results are memoised with `functools.lru_cache` (via `_get_impl`). |

Because of the subclass assertion, a replacement must inherit from the documented base class. Because of the cache, each (base, name) pair is resolved only once per process.

```mermaid
sequenceDiagram
    participant Caller as "openhands/server/shared.py"
    participant GI as "get_impl()"
    participant IL as "importlib"
    Caller->>GI: get_impl(SettingsStore, server_config.settings_store_class)
    alt impl_name is None
        GI-->>Caller: SettingsStore
    else dotted path
        GI->>IL: import_module("pkg.module")
        IL-->>GI: module
        GI->>GI: getattr(module, "ClassName")
        GI->>GI: assert issubclass(impl, SettingsStore)
        GI-->>Caller: impl (cached by lru_cache)
    end
```

## Server-level class overrides (`ServerConfig`)

`openhands/server/config/server_config.py` defines `ServerConfig`. Its string attributes name the implementation classes that the web server wires together. `load_server_config()` reads `OPENHANDS_CONFIG_CLS`, resolves it with `get_impl(ServerConfig, config_cls)`, instantiates it, and calls `verify_config()`. To replace several server components at once, you subclass `ServerConfig` and point `OPENHANDS_CONFIG_CLS` at the subclass.

| `ServerConfig` attribute | Base class (interface) | OSS default | Resolved in |
|---|---|---|---|
| `conversation_manager_class` (env `CONVERSATION_MANAGER_CLASS`) | `ConversationManager` (`openhands/server/conversation_manager/conversation_manager.py`) | `...standalone_conversation_manager.StandaloneConversationManager` | `openhands/server/shared.py` |
| `settings_store_class` | `SettingsStore` (`openhands/storage/settings/settings_store.py`) | `openhands.storage.settings.file_settings_store.FileSettingsStore` | `shared.py` |
| `secret_store_class` | `SecretsStore` (`openhands/storage/secrets/secrets_store.py`) | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` | `shared.py` |
| `conversation_store_class` | `ConversationStore` (`openhands/storage/conversation/conversation_store.py`) | `openhands.storage.conversation.file_conversation_store.FileConversationStore` | `shared.py`, conversation managers |
| `monitoring_listener_class` | `MonitoringListener` (`openhands/server/monitoring.py`) | `openhands.server.monitoring.MonitoringListener` | `shared.py` |
| `user_auth_class` | `UserAuth` (`openhands/server/user_auth/user_auth.py`) | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` | `get_user_auth()` per request |

Other `ServerConfig` fields come from environment variables: `app_mode` (`AppMode.OSS`), `github_client_id` (`GITHUB_APP_CLIENT_ID`), `enable_billing` (`ENABLE_BILLING`), and `hide_llm_settings` (`HIDE_LLM_SETTINGS`). They are exposed to the frontend through `get_config()`.

### How `shared.py` wires the implementations

```mermaid
sequenceDiagram
    participant Env as "Environment"
    participant LSC as "load_server_config()"
    participant SH as "openhands/server/shared.py"
    participant GI as "get_impl()"
    Env->>LSC: OPENHANDS_CONFIG_CLS
    LSC->>GI: get_impl(ServerConfig, OPENHANDS_CONFIG_CLS)
    GI-->>LSC: ServerConfig or subclass
    LSC-->>SH: server_config (verify_config() called)
    SH->>GI: MonitoringListener / monitoring_listener_class
    SH->>SH: monitoring_listener = Impl.get_instance(config)
    SH->>GI: ConversationManager / conversation_manager_class
    SH->>SH: conversation_manager = Impl.get_instance(sio, config, file_store, server_config, monitoring_listener)
    SH->>GI: SettingsStore / SecretsStore / ConversationStore
    Note over SH: Store impls are created per user via get_instance()
```

### Interfaces to implement

| Base class | Abstract surface (from source) |
|---|---|
| `ConversationManager` | `__aenter__/__aexit__`, `attach_to_conversation`, `detach_from_conversation`, `join_conversation`, `is_agent_loop_running`, `get_running_agent_loops`, `get_connections`, `maybe_start_agent_loop`, `send_to_event_stream`, `send_event_to_conversation`, `disconnect_from_session`, `close_session`, `get_agent_session`, `get_agent_loop_info`, `request_llm_completion`, classmethod `get_instance(...)` |
| `SettingsStore` | `load()`, `store(settings)`, classmethod `get_instance(config, user_id)` |
| `SecretsStore` | `load()`, `store(secrets)`, classmethod `get_instance(config, user_id)` |
| `ConversationStore` | `save_metadata`, `get_metadata`, `validate_metadata` (has a default), `delete_metadata`, `exists`, `search`, `get_all_metadata`, classmethod `get_instance` |
| `UserAuth` | `get_user_id`, `get_user_email`, `get_access_token`, `get_provider_tokens`, `get_user_settings_store`, `get_secrets_store`, `get_user_secrets`, classmethod `get_instance(request)`; `get_user_settings()` and `get_auth_type()` have defaults |
| `MonitoringListener` | `on_session_event`, `on_agent_session_start`, `on_create_conversation` (all no-ops by default), classmethod `get_instance(config)` |

OSS ships two conversation managers: `StandaloneConversationManager` (the default) and `DockerNestedConversationManager` (`openhands/server/conversation_manager/docker_nested_conversation_manager.py`). You select between them with `CONVERSATION_MANAGER_CLASS`. See [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md) and [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md).

### Reference override: the SaaS server

`enterprise/server/config.py` defines `SaaSServerConfig(ServerConfig)`. It is the main in-repo example of this extension point. It sets `app_mode = AppMode.SAAS` and replaces every class:

| Attribute | SaaS value |
|---|---|
| `settings_store_class` | `storage.saas_settings_store.SaasSettingsStore` |
| `secret_store_class` | `storage.saas_secrets_store.SaasSecretsStore` |
| `conversation_store_class` | `storage.saas_conversation_store.SaasConversationStore` |
| `conversation_manager_class` | `server.clustered_conversation_manager.ClusteredConversationManager` (overridable by `CONVERSATION_MANAGER_CLASS`) |
| `monitoring_listener_class` | `server.saas_monitoring_listener.SaaSMonitoringListener` |
| `user_auth_class` | `server.auth.saas_user_auth.SaasUserAuth` |

When the SaaS nested manager starts a runtime, it injects `CONVERSATION_MANAGER_CLASS=openhands.server.conversation_manager.standalone_conversation_manager.StandaloneConversationManager` into `sandbox.runtime_startup_env_vars` (`enterprise/server/saas_nested_conversation_manager.py`). As a result, the nested server inside the sandbox runs the plain standalone manager. See [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

## Module-level `OPENHANDS_*_CLS` overrides

Several modules resolve a replacement class once, at import time, from an environment variable. The resolved `*Impl` symbol is the one the rest of the code uses.

| Env var | Base class | Default | Resulting symbol | File |
|---|---|---|---|---|
| `OPENHANDS_CONFIG_CLS` | `ServerConfig` | none (base class) | `server_config` | `openhands/server/config/server_config.py` |
| `CONVERSATION_MANAGER_CLASS` | `ConversationManager` | `StandaloneConversationManager` | `ConversationManagerImpl` | `server_config.py`, `shared.py` |
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `ConversationValidator` | `openhands.storage.conversation.conversation_validator.ConversationValidator` | returned by `create_conversation_validator()` | `openhands/storage/conversation/conversation_validator.py` |
| `OPENHANDS_GITHUB_SERVICE_CLS` | `GitHubService` | `openhands.integrations.github.github_service.GitHubService` | `GithubServiceImpl` | `openhands/integrations/github/github_service.py` |
| `OPENHANDS_GITLAB_SERVICE_CLS` | `GitLabService` | `...gitlab_service.GitLabService` | `GitLabServiceImpl` | `openhands/integrations/gitlab/gitlab_service.py` |
| `OPENHANDS_BITBUCKET_SERVICE_CLS` | `BitBucketService` | `...bitbucket_service.BitBucketService` | `BitBucketServiceImpl` | `openhands/integrations/bitbucket/bitbucket_service.py` |
| `OPENHANDS_MCP_CONFIG_CLS` | `OpenHandsMCPConfig` | `openhands.core.config.mcp_config.OpenHandsMCPConfig` | `OpenHandsMCPConfigImpl` | `openhands/core/config/mcp_config.py` |
| `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `ExperimentManager` | `openhands.experiments.experiment_manager.ExperimentManager` | `ExperimentManagerImpl` | `openhands/experiments/experiment_manager.py` |

Notes:

- `OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` returns the default SHTTP server (`http://{host}/mcp/mcp`) and stdio servers (for example a `tavily` server running `npx -y tavily-mcp@0.2.1` when `search_api_key` starts with `tvly-`). Overriding it changes which MCP servers every conversation receives by default.
- `ExperimentManager` exposes `run_conversation_variant_test(...)` and `run_config_variant_test(...)`. The default implementation loads a per-conversation `ExperimentConfig` from the file store and sets matching attributes on the default agent's `AgentConfig`.
- The Git provider service overrides are described in [Git Provider Integrations](12-Git-Provider-Integrations.md).

## Agents: `Agent` registry and `classpath`

`openhands/controller/agent.py` defines the abstract `Agent` and its registry:

| Member | Purpose |
|---|---|
| `_registry: dict[str, type[Agent]]` | Name → class map |
| `Agent.register(name, agent_cls)` | Adds an entry. Raises `AgentAlreadyRegisteredError` on duplicates |
| `Agent.get_cls(name)` | Looks up a class. Raises `AgentNotRegisteredError` |
| `Agent.list_agents()` | Lists registered names |
| `sandbox_plugins: list[PluginRequirement]` | Runtime plugins the agent needs (see below) |
| `config_model: type[AgentConfig]` | Pydantic config model used when parsing `[agent.*]` sections |
| `step(state) -> Action` (abstract), `reset()` | The agent contract |

Built-in agents register themselves in their package `__init__.py` files. `openhands/agenthub/__init__.py` imports those packages: `CodeActAgent`, `BrowsingAgent`, `VisualBrowsingAgent`, `ReadOnlyAgent`, `LocAgent`, and `DummyAgent`.

**Custom agents without forking.** `AgentConfig.classpath` (`openhands/core/config/agent_config.py`) accepts a dotted path. `register_custom_agents(config)` in `openhands/core/config/utils.py` iterates over `config.agents`. For each entry with a `classpath`, it calls `get_impl(Agent, classpath)` and `Agent.register(agent_name, cls)`. While the TOML is being parsed, `AgentConfig` also uses `classpath` to find the custom agent's `config_model`.

```toml
[agent.MyAgent]
classpath = "my_pkg.agents.MyAgent"
enable_browsing = false
```

The server and CLI then instantiate it with `Agent.get_cls(agent_cls)(agent_config, llm_registry)` (`openhands/server/session/session.py`). See [Agents](6-Agents.md).

## Runtimes: `get_runtime_cls()`

`openhands/runtime/__init__.py` builds the runtime lookup table:

| Key | Class |
|---|---|
| `docker`, `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| *third-party* (auto-discovered) | `daytona`, `e2b`, `modal`, `runloop` |

Third-party discovery walks `third_party.runtime.impl` with `pkgutil.iter_modules`. For each sub-package it imports `third_party.runtime.impl.<name>.<name>_runtime` and looks for `<NAME>Runtime` or `<Name>Runtime`. An `ImportError` (the optional SDK is not installed) is ignored silently. Other errors are logged as warnings. The SDKs ship as the Poetry extra `third_party_runtimes`.

`get_runtime_cls(name)` first checks the table. If the name is not there, it falls back to `get_impl(Runtime, name)`. This means `config.runtime` (TOML `runtime`, env `RUNTIME`) can be any dotted path to a `Runtime` subclass. Callers include `openhands/server/session/agent_session.py`, `openhands/server/session/conversation.py`, `openhands/server/routes/manage_conversations.py`, the standalone and docker-nested conversation managers (`setup()`/`teardown()` class hooks), and `openhands/cli/main.py`.

```mermaid
flowchart LR
    CFG["config.runtime"] --> G{"in _ALL_RUNTIME_CLASSES?"}
    G -- yes --> CLS["registered class"]
    G -- no --> GI["get_impl(Runtime, name)"]
    GI -- ok --> CLS2["custom Runtime subclass"]
    GI -- error --> ERR["ValueError: Runtime not supported"]
```

A new runtime must subclass `openhands.runtime.base.Runtime` and implement its abstract methods: `connect`, `get_mcp_config`, `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`, `call_tool_mcp`, `copy_to`, `list_files`, and `copy_from`. Most HTTP-based runtimes inherit from `ActionExecutionClient`, which implements these by calling the in-sandbox action execution server. See [Runtime](9-Runtime.md) and [Runtime Implementations](9.1-Runtime-Implementations.md).

## Sandbox plugins

`openhands/runtime/plugins/requirement.py` defines:

- `Plugin`: has a `name`, plus `async initialize(username)` and `async run(action)`. It runs **inside** the sandbox, under the action execution server.
- `PluginRequirement`: a dataclass with a `name`. Agents declare these in `Agent.sandbox_plugins`.

`ALL_PLUGINS` in `openhands/runtime/plugins/__init__.py` maps `jupyter` → `JupyterPlugin`, `agent_skills` → `AgentSkillsPlugin`, and `vscode` → `VSCodePlugin`. To add a plugin, add a module under `openhands/runtime/plugins/` and register it in `ALL_PLUGINS`. Because the code runs in the sandbox image, the runtime image must also be rebuilt (see [Runtime Image Builder](9.3-Runtime-Image-Builder.md) and [Action Execution Server Plugins and Browser](9.2-Action-Execution-Server-Plugins-and-Browser.md)). `sandbox.initialize_plugins` controls whether plugins are initialised.

## Condensers: `register_config()`

`openhands/memory/condenser/condenser.py` keys `CONDENSER_REGISTRY` by **config type**, not by name:

- `Condenser.register_config(ConfigType)` maps a Pydantic config class to the condenser class. Registering the same type twice raises `ValueError`.
- `Condenser.from_config(config, llm_registry)` looks up `type(config)` and delegates to that class's `from_config`.
- Subclasses implement `condense(View) -> View | Condensation`. `RollingCondenser` is the base class for incremental condensers.

Every file in `openhands/memory/condenser/impl/` ends with `XCondenser.register_config(XCondenserConfig)`. The config classes in `openhands/core/config/condenser_config.py` are discriminated by a `type` literal:

| `type` | Config class |
|---|---|
| `noop` | `NoOpCondenserConfig` |
| `observation_masking` | `ObservationMaskingCondenserConfig` |
| `browser_output_masking` | `BrowserOutputCondenserConfig` |
| `recent` | `RecentEventsCondenserConfig` |
| `llm` | `LLMSummarizingCondenserConfig` |
| `amortized` | `AmortizedForgettingCondenserConfig` |
| `llm_attention` | `LLMAttentionCondenserConfig` |
| `structured` | `StructuredSummaryCondenserConfig` |
| `pipeline` | `CondenserPipelineConfig` |
| `conversation_window` | `ConversationWindowCondenserConfig` |

The active condenser is set by `AgentConfig.condenser`. To add a new strategy, define a config model and a `Condenser` subclass, then call `register_config`. See [Memory and Context Condensation](8-Memory-and-Context-Condensation.md).

## Security analyzers

`openhands/security/analyzer.py` defines the base class `SecurityAnalyzer` with `security_risk(action) -> ActionSecurityRisk`, `handle_api_request(request)`, and `close()`. `openhands/security/options.py` holds the registry:

```python
SecurityAnalyzers = {'invariant': InvariantAnalyzer, 'llm': LLMRiskAnalyzer}
```

`Runtime.__init__` (`openhands/runtime/base.py`) reads `config.security.security_analyzer` and creates `SecurityAnalyzers.get(name, SecurityAnalyzer)()`. `AgentSession` passes `runtime.security_analyzer` to `AgentController`, and `AgentController._handle_security_analyzer()` uses it to set `action.security_risk`. `GET /api/security-analyzers` (`openhands/server/routes/public.py`) lists the registry keys, and `openhands/server/routes/security.py` forwards API calls to `handle_api_request`. A user setting (`Settings.security_analyzer`) overrides the config value per session. See [Security Analyzers](14-Security-Analyzers.md).

## Microagents (prompt extensions)

Microagents are Markdown files with frontmatter. `openhands/memory/memory.py` and `openhands/runtime/base.py` load them from these locations:

| Source | Location | Loader |
|---|---|---|
| Global (shipped) | repo `microagents/` directory | `Memory._load_global_microagents()` → `load_microagents_from_dir` |
| User | `~/.openhands/microagents/` (`USER_MICROAGENTS_DIR`) | `Memory._load_user_microagents()` |
| Org/user repo | `<org>/.openhands` (GitLab: `<org>/openhands-config`) → `microagents/` | `Runtime.get_microagents_from_org_or_user()` |
| Selected repo / workspace | `<repo>/.openhands/microagents/`, plus legacy `.openhands_instructions` | `Runtime.get_microagents_from_selected_repo()` |

Repo microagents are always added to the context. Knowledge microagents are triggered by keywords. Microagents can also declare MCP stdio servers, which `Memory.get_microagent_mcp_tools()` contributes. `AgentConfig.enable_prompt_extensions` turns this mechanism on or off. See [Microagents](8.1-Microagents.md).

Repositories can also provide `.openhands/setup.sh` (run on workspace setup) and `.openhands/pre-commit.sh` (installed as a git pre-commit hook) (`Runtime` methods in `openhands/runtime/base.py`).

## MCP tools

`MCPConfig` (`openhands/core/config/mcp_config.py`, TOML `[mcp]`) has three lists: `sse_servers`, `stdio_servers`, and `shttp_servers`. At agent start, `add_mcp_tools_to_agent(agent, runtime, memory)` in `openhands/mcp/utils.py` does the following:

1. Collects microagent stdio servers.
2. Calls `runtime.get_mcp_config(extra_stdio_servers)`.
3. Calls `fetch_mcp_tools_from_config(...)`. Stdio is only used directly for `CLIRuntime`.
4. Calls `agent.set_mcp_tools(tools)`.

Tool calls arrive as `MCPAction` and are executed by `Runtime.call_tool_mcp`. MCP is skipped on Windows (`sys.platform == 'win32'`) and is controlled by `AgentConfig.enable_mcp`. OpenHands also serves its own FastMCP server (`openhands/server/routes/mcp.py`), which is mounted into the app lifespan. See [MCP Integration](13-MCP-Integration.md).

```mermaid
sequenceDiagram
    participant AS as "AgentSession"
    participant U as "add_mcp_tools_to_agent()"
    participant M as "Memory"
    participant R as "Runtime"
    participant A as "Agent"
    AS->>U: agent, runtime, memory
    U->>M: get_microagent_mcp_tools()
    M-->>U: [MCPConfig]
    U->>R: get_mcp_config(extra_stdio_servers)
    R-->>U: MCPConfig (sse/shttp/stdio)
    U->>U: fetch_mcp_tools_from_config()
    U->>A: set_mcp_tools(tools)
```

## Choosing an extension point

| You want to... | Use |
|---|---|
| Add a new agent | `Agent` subclass + `Agent.register` or `[agent.X] classpath` |
| Run sandboxes on new infrastructure | `Runtime` subclass; set `runtime = "pkg.MyRuntime"` or add under `third_party/runtime/impl/<name>/` |
| Store settings, secrets, or conversations in a database | `SettingsStore` / `SecretsStore` / `ConversationStore` subclasses via a `ServerConfig` subclass + `OPENHANDS_CONFIG_CLS` |
| Plug in SSO or custom auth | `UserAuth` subclass via `user_auth_class` |
| Scale conversations across nodes | `ConversationManager` subclass via `CONVERSATION_MANAGER_CLASS` |
| Emit metrics | `MonitoringListener` subclass via `monitoring_listener_class` |
| Change history compression | `Condenser` + config model + `register_config` |
| Add risk scoring | `SecurityAnalyzer` subclass + `SecurityAnalyzers` entry |
| Give the agent domain knowledge | Microagent Markdown files |
| Add external tools | `[mcp]` servers or microagent MCP config |
| Customise Git provider API calls | `OPENHANDS_GITHUB_SERVICE_CLS` / `..._GITLAB_...` / `..._BITBUCKET_...` |

## Key source files

| File | Role |
|---|---|
| `openhands/utils/import_utils.py` | `import_from`, `get_impl` |
| `openhands/server/config/server_config.py` | `ServerConfig`, `load_server_config`, `OPENHANDS_CONFIG_CLS` |
| `openhands/server/shared.py` | Resolves and instantiates server implementations |
| `openhands/server/user_auth/user_auth.py` | `UserAuth`, `get_user_auth` |
| `openhands/server/monitoring.py` | `MonitoringListener` |
| `openhands/server/conversation_manager/conversation_manager.py` | `ConversationManager` interface |
| `openhands/storage/{settings,secrets,conversation}/*_store.py` | Store interfaces |
| `openhands/controller/agent.py` | `Agent` registry |
| `openhands/core/config/utils.py` | `register_custom_agents` |
| `openhands/runtime/__init__.py` | `get_runtime_cls`, third-party discovery |
| `openhands/runtime/plugins/` | `Plugin`, `PluginRequirement`, `ALL_PLUGINS` |
| `openhands/memory/condenser/condenser.py` | `CONDENSER_REGISTRY`, `register_config` |
| `openhands/security/options.py` | `SecurityAnalyzers` |
| `openhands/core/config/mcp_config.py` | `MCPConfig`, `OpenHandsMCPConfig`, `OPENHANDS_MCP_CONFIG_CLS` |
| `openhands/experiments/experiment_manager.py` | `ExperimentManager`, `OPENHANDS_EXPERIMENT_MANAGER_CLS` |
| `enterprise/server/config.py` | `SaaSServerConfig` reference override |
