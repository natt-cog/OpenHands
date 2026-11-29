12-Configuration
# Configuration

All components read a single `OpenHandsConfig` object (`openhands/core/config/`). It is assembled from defaults, a TOML file, environment variables and command-line arguments, and in the server it is further specialized per conversation from user settings.

## Configuration model

```mermaid
classDiagram
    class OpenHandsConfig {
        llms: dict[str, LLMConfig]
        agents: dict[str, AgentConfig]
        default_agent
        sandbox: SandboxConfig
        security: SecurityConfig
        mcp: MCPConfig
        kubernetes: KubernetesConfig
        cli: CLIConfig
        extended: ExtendedConfig
        runtime, file_store, max_iterations, ...
        get_llm_config(name)
        get_agent_config(name)
        get_llm_config_from_agent(name)
    }
    OpenHandsConfig --> LLMConfig
    OpenHandsConfig --> AgentConfig
    OpenHandsConfig --> SandboxConfig
    OpenHandsConfig --> SecurityConfig
    OpenHandsConfig --> MCPConfig
    OpenHandsConfig --> KubernetesConfig
    OpenHandsConfig --> CLIConfig
    AgentConfig --> CondenserConfig
    AgentConfig --> ModelRoutingConfig
```

| Class | File | TOML section |
|---|---|---|
| `OpenHandsConfig` | `openhands_config.py` | `[core]` |
| `LLMConfig` | `llm_config.py` | `[llm]`, named `[llm.<name>]` |
| `AgentConfig` | `agent_config.py` | `[agent]`, named `[agent.<AgentName>]` |
| `CondenserConfig` variants | `condenser_config.py` | `[condenser]` or `[condenser.<name>]` |
| `ModelRoutingConfig` | `model_routing_config.py` | `[model_routing]` |
| `SandboxConfig` | `sandbox_config.py` | `[sandbox]` |
| `SecurityConfig` | `security_config.py` | `[security]` |
| `MCPConfig` | `mcp_config.py` | `[mcp]` |
| `KubernetesConfig` | `kubernetes_config.py` | `[kubernetes]` |
| `CLIConfig` | `cli_config.py` | `[cli]` |
| `ExtendedConfig` | `extended_config.py` | `[extended]` (free-form, for extensions) |

`config.template.toml` at the repository root documents every option.

## Loading order

```mermaid
flowchart LR
    D["Pydantic defaults"] --> T["load_from_toml(config.toml)"]
    T --> E["load_from_env(os.environ)"]
    E --> A["CLI args (setup_config_from_args)"]
    A --> F["finalize_config"]
    F --> S["Server: WebSession applies user Settings"]
```

- `load_openhands_config()` (server) and `setup_config_from_args(args)` (CLI and headless) call `load_from_toml` and `load_from_env`.
- `load_from_toml` reads `[core]`, `[llm]`, `[agent]`, `[sandbox]`, `[security]`, `[mcp]`, `[kubernetes]`, `[cli]`, `[condenser]`, `[model_routing]` and `[extended]`. Named LLM sections inherit unset fields from the generic `[llm]` section; agent sections can reference an LLM with `llm_config`.
- `load_from_env` maps environment variables to fields by upper-casing `<prefix><field>`: core fields directly (`RUNTIME`, `MAX_ITERATIONS`, `WORKSPACE_BASE`), nested sections with their field name as prefix (`SANDBOX_TIMEOUT`, `SANDBOX_BASE_CONTAINER_IMAGE`, `SECURITY_CONFIRMATION_MODE`), the default LLM with `LLM_` (`LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`) and the default agent with `AGENT_` (`AGENT_ENABLE_BROWSING`).
- `finalize_config` post-processes the result, for example translating the deprecated `workspace_base` and `workspace_mount_path` options into sandbox volume settings (with a warning recommending `SANDBOX_VOLUMES`). `get_or_create_jwt_secret` creates and stores a JWT secret in the file store when needed.
- Command-line helpers: `get_llm_config_arg(name)` (`-l/--llm-config`), `get_agent_config_arg` (`--agent-config`), `get_condenser_config_arg`, `get_model_routing_config_arg`.

## Important core options

| Option | Default | Purpose |
|---|---|---|
| `default_agent` | `CodeActAgent` | Agent class name |
| `runtime` | `docker` | Runtime implementation (see [Runtime Implementations](8.2-Runtime%20Implementations.md)) |
| `max_iterations` | `500` (`OH_MAX_ITERATIONS`) | Iteration limit per task |
| `max_budget_per_task` | `None` | Cost limit in USD |
| `workspace_base` | `None` | Deprecated host workspace directory; use `sandbox.volumes` (`SANDBOX_VOLUMES=/host/dir:/workspace:rw`) |
| `workspace_mount_path_in_sandbox` | `/workspace` | Workspace path inside the sandbox |
| `file_store`, `file_store_path` | `local`, `~/.openhands` | Persistence backend (see [Storage](10.2-Storage.md)) |
| `enable_browser` | `true` | Start BrowserGym in the sandbox |
| `enable_default_condenser` | `true` | Use a default condenser |
| `save_trajectory_path`, `replay_trajectory_path` | `None` | Trajectory export and replay |
| `max_concurrent_conversations` | `3` | Server limit per user |
| `conversation_max_age_seconds` | `864000` | Age after which conversations are cleaned up |
| `run_as_openhands` | `true` | Sandbox user |
| `mcp_host` | `localhost:<port>` | Host for the default OpenHands MCP server |
| `search_api_key` | `None` | Tavily key for the search MCP server |
| `git_user_name`, `git_user_email` | `openhands`, `openhands@all-hands.dev` | Git identity in the sandbox |

The LLM, agent, sandbox, condenser and routing options are described in [LLM Integration](6-LLM%20Integration.md), [Agents](5-Agents.md), [Runtime](8-Runtime.md), [Condensers](7.1-Condensers.md) and [Model Routing and LLM Registry](6.1-Model%20Routing%20and%20LLM%20Registry.md).

## Example

```toml
[core]
runtime = "docker"
max_iterations = 100

[llm]
model = "anthropic/claude-sonnet-4-20250514"
api_key = "..."

[llm.cheap]
model = "openai/gpt-4o-mini"
for_routing = true

[agent]
enable_browsing = true
enable_jupyter = true

[agent.ReadOnlyAgent]
llm_config = "cheap"

[sandbox]
timeout = 120
base_container_image = "nikolaik/python-nodejs:python3.12-nodejs22"
volumes = "/home/me/project:/workspace:rw"

[security]
confirmation_mode = true
security_analyzer = "llm"

[condenser]
type = "llm"
llm_config = "cheap"
max_size = 120

[mcp]
stdio_servers = [{ name = "fetch", command = "uvx", args = ["mcp-server-fetch"] }]
```

## Server settings versus config

In the web app, users edit `Settings` (see [Storage](10.2-Storage.md)) instead of TOML. `WebSession.initialize_agent` copies settings into a per-conversation copy of `OpenHandsConfig`: LLM model, key and base URL, agent, max iterations and budget, confirmation mode and analyzer, sandbox images and API key, MCP servers, search key and git identity. Deployment-level behavior is configured through `ServerConfig` and environment variables (see [Server and Sessions](10-Server%20and%20Sessions.md)).

## Selected environment variables

| Variable | Effect |
|---|---|
| `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL` | Default LLM |
| `SANDBOX_RUNTIME_CONTAINER_IMAGE`, `SANDBOX_USER_ID`, `SANDBOX_VOLUMES` | Sandbox image, user and mounts |
| `RUNTIME` | Runtime implementation |
| `SESSION_API_KEY` | Protects the app and action servers |
| `SERVE_FRONTEND` | Serve the built UI from the backend |
| `CONVERSATION_MANAGER_CLASS`, `OPENHANDS_CONFIG_CLS` | Server extension classes |
| `OPENHANDS_MCP_CONFIG_CLS`, `OPENHANDS_GITHUB_SERVICE_CLS`, ... | Replaceable implementations |
| `REDIS_HOST`, `REDIS_PASSWORD` | Multi-process Socket.IO |
| `OH_RUNTIME_RUNTIME_IMAGE_REPO` | Runtime image repository |
| `LOG_LEVEL`, `DEBUG`, `LOG_ALL_EVENTS`, `LOG_TO_FILE` | Logging (`openhands/core/logger.py`) |
