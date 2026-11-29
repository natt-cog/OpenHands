3-Configuration
# Configuration

Configuration lives in `openhands/core/config/`. Every config class is a Pydantic `BaseModel`.

## Sources and precedence

`load_openhands_config()` in `openhands/core/config/utils.py`:

```mermaid
flowchart LR
    A[OpenHandsConfig defaults] --> B[load_from_toml<br/>config.toml]
    B --> C[load_from_env<br/>environment variables]
    C --> D[finalize_config]
    D --> E[register_custom_agents]
    E --> F[CLI args override<br/>setup_config_from_args]
```

* **TOML**: `config.toml` in the working directory, or the file given by `--config-file`. The CLI also reads `~/.openhands/config.toml` and `~/.openhands/settings.json`.
* **Environment variables**: `load_from_env` walks the model tree. Nested fields use the section prefix: `LLM_API_KEY`, `LLM_MODEL`, `SANDBOX_TIMEOUT`, `AGENT_ENABLE_BROWSING`, `SECURITY_CONFIRMATION_MODE`, and so on. Top-level fields use their bare name (`RUNTIME`, `FILE_STORE`, `MAX_ITERATIONS`, …).
* **CLI arguments**: `-l/--llm-config` picks a named `[llm.<name>]` group, `-c` picks the agent, `-i` the max iterations, `-b` the budget, and so on (`arg_utils.py`).
* **Per-user GUI settings**: in server mode, the user's `Settings` (stored by `SettingsStore`) override parts of the config for each conversation. See [Authentication and User Data](12.3-Authentication-and-User-Data.md).

`finalize_config` sets up derived values: workspace mount paths, cache dirs, a JWT secret (`get_or_create_jwt_secret`), and LLM log folders.

## Configuration model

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
        file_store_path = "~/.openhands"
        max_iterations = 500
        max_budget_per_task
        max_concurrent_conversations
        enable_browser
        workspace_base
        save_trajectory_path
        replay_trajectory_path
        search_api_key
        get_llm_config(name)
        get_agent_config(name)
        get_llm_config_from_agent(name)
    }
    class LLMConfig {
        model
        api_key
        base_url
        temperature, top_p, top_k
        num_retries, retry_*
        max_input_tokens, max_output_tokens
        max_message_chars = 30000
        native_tool_calling
        caching_prompt
        reasoning_effort
        for_routing
        log_completions
    }
    class AgentConfig {
        llm_config
        classpath
        system_prompt_filename
        enable_cmd, enable_editor, enable_jupyter
        enable_browsing, enable_think, enable_finish
        enable_llm_editor, enable_plan_mode
        enable_condensation_request
        enable_history_truncation
        enable_prompt_extensions, enable_mcp
        disabled_microagents
        condenser: CondenserConfig
        model_routing: ModelRoutingConfig
    }
    class SandboxConfig {
        base_container_image
        runtime_container_image
        timeout = 120
        keep_runtime_alive
        pause_closed_runtimes
        close_delay
        remote_runtime_api_url
        use_host_network
        volumes
        runtime_startup_env_vars
        enable_gpu
        platform
    }
    class SecurityConfig {
        confirmation_mode
        security_analyzer
    }
    OpenHandsConfig --> LLMConfig
    OpenHandsConfig --> AgentConfig
    OpenHandsConfig --> SandboxConfig
    OpenHandsConfig --> SecurityConfig
```

### Named groups and inheritance

* `[llm]` is the default LLM. `[llm.<name>]` defines named variants that inherit unset fields from `[llm]`.
* `[agent]` is the default agent config. `[agent.<AgentName>]` overrides it for one agent. `llm_config = "<name>"` in an agent section links it to a named LLM. `OpenHandsConfig.get_agent_to_llm_config_map()` builds the agent→LLM map used for delegation.
* `[agent.<Name>] classpath = "pkg.module.MyAgent"` registers a **custom agent** at load time (`register_custom_agents`).
* `[condenser]` defines the condenser (types: `noop`, `observation_masking`, `browser_output_masking`, `recent`, `llm`, `amortized`, `llm_attention`, `structured`, `pipeline`, `conversation_window`). It may reference a named LLM.
* `[model_routing]` sets `router_name` (`noop_router` or `multimodal_router`). Any `[llm.*]` with `for_routing = true` is collected into `llms_for_routing`.
* `[mcp]` lists `sse_servers`, `stdio_servers` and `shttp_servers`.
* `[kubernetes]` holds the namespace, ingress domain, PVC, resources, node selectors and tolerations for `KubernetesRuntime`.
* `[extended]` is a free-form dict (`ExtendedConfig`) for downstream extensions.

## Sections in `config.template.toml`

| Section | Highlights |
|---------|-----------|
| `[core]` | `workspace_base`, `runtime`, `default_agent`, `max_iterations`, `max_budget_per_task`, `file_store`, `file_store_path`, `save_trajectory_path`, `jwt_secret`, `debug` |
| `[llm]` / `[llm.<name>]` | Model, key, base URL, retries, token limits, cost overrides, `native_tool_calling`, `caching_prompt` |
| `[agent]` / `[agent.<name>]` | Tool toggles, `system_prompt_filename`, `disabled_microagents`, `classpath` |
| `[sandbox]` | Images, timeout, volumes, networking, GPU, remote runtime API URL and key, `close_delay` |
| `[security]` | `confirmation_mode`, `security_analyzer` (`llm`, `invariant`) |
| `[condenser]` | Context condensation strategy |
| `[kubernetes]` | Pod settings for the Kubernetes runtime |
| `[model_routing]` | Router selection |

## Important environment variables (outside the config model)

| Variable | Used by | Effect |
|----------|---------|--------|
| `SESSION_API_KEY` | Server, action execution server | Requires `X-Session-API-Key` on every request |
| `OPENHANDS_CONFIG_CLS` | `server/config/server_config.py` | Swaps the `ServerConfig` implementation |
| `CONVERSATION_MANAGER_CLASS` | `ServerConfig` | Swaps the conversation manager |
| `OPENHANDS_*_SERVICE_CLS` | `integrations/*/…_service.py` | Swaps GitHub, GitLab or Bitbucket service classes |
| `OPENHANDS_MCP_CONFIG_CLS` | `core/config/mcp_config.py` | Swaps the default MCP server provider |
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `storage/conversation/conversation_validator.py` | Socket connect authorization |
| `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `experiments/experiment_manager.py` | Experiment hooks |
| `REDIS_HOST`, `REDIS_PASSWORD` | `server/shared.py` | Socket.IO Redis manager for multi-instance deployments |
| `SERVE_FRONTEND` | `server/listen.py` | Mount `frontend/build` (default `true`) |
| `SANDBOX_ENV_<NAME>` | `runtime/base.py::_default_env_vars` | Exported into the sandbox as `<NAME>` |
| `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` | `core/setup.py::get_provider_tokens` | Git provider tokens for headless runs |
| `LOG_ALL_EVENTS`, `DEBUG`, `LOG_LEVEL` | Logger / controller | Logging verbosity |
| `ALLOW_SET_CONVERSATION_ID` | `manage_conversations.py` | Lets callers choose the conversation ID (nested runtimes) |
