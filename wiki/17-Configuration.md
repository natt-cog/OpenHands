17-Configuration
# Configuration

Package: `openhands/core/config/`. Template: `config.template.toml`.

Configuration is a tree of Pydantic models rooted at `OpenHandsConfig`. It is loaded from TOML, environment variables, CLI arguments, and (on the server) per-user `Settings`.

## Configuration model

```mermaid
classDiagram
    class OpenHandsConfig {
        llms: dict of LLMConfig
        agents: dict of AgentConfig
        default_agent
        sandbox: SandboxConfig
        security: SecurityConfig
        mcp: MCPConfig
        kubernetes: KubernetesConfig
        cli: CLIConfig
        extended: ExtendedConfig
        runtime, file_store, file_store_path
        max_iterations, max_budget_per_task
        max_concurrent_conversations
    }
    class AgentConfig {
        llm_config
        classpath
        enable_flags
        condenser: CondenserConfig
        model_routing: ModelRoutingConfig
        system_prompt_filename
    }
    class LLMConfig {
        model, api_key, base_url
        temperature, top_p, top_k
        max_input_tokens, max_output_tokens
        num_retries, retry_settings
        native_tool_calling, caching_prompt
        reasoning_effort, log_completions
        for_routing
    }
    OpenHandsConfig --> AgentConfig
    OpenHandsConfig --> LLMConfig
    OpenHandsConfig --> SandboxConfig
    OpenHandsConfig --> SecurityConfig
    OpenHandsConfig --> MCPConfig
    OpenHandsConfig --> KubernetesConfig
    AgentConfig --> CondenserConfig
    AgentConfig --> ModelRoutingConfig
```

## Loading order

```mermaid
flowchart LR
    D["Model defaults"] --> T["load_from_toml(config.toml)"]
    T --> E["load_from_env(os.environ)"]
    E --> F["finalize_config()"]
    F --> R["register_custom_agents()"]
    R --> A["setup_config_from_args(): -l, -c, -i, -b, --selected-repo"]
    A --> S["(server) WebSession.initialize_agent: user Settings overrides"]
```

- `load_openhands_config(config_file='config.toml')` runs TOML, then env, then finalize, then custom-agent registration.
- `setup_config_from_args(args)` applies CLI overrides. The precedence is CLI parameters > `./config.toml` (or `--config-file`) > `~/.openhands/config.toml` and `~/.openhands/settings.json`. The CLI falls back to `~/.openhands/config.toml` when there is no local file.
- On the server, per-user `Settings` (model, API key, base URL, agent, confirmation mode, security analyzer, max iterations, budget, sandbox images, MCP config, condenser) override the global config for each conversation. See `utils/utils.setup_llm_config` and `WebSession.initialize_agent`.

## TOML layout

| Section | Model | Examples |
|---------|-------|----------|
| `[core]` | `OpenHandsConfig` top-level fields | `runtime`, `default_agent`, `max_iterations`, `max_budget_per_task`, `file_store`, `file_store_path`, `save_trajectory_path`, `replay_trajectory_path`, `enable_browser`, `jwt_secret`, `max_concurrent_conversations`, `conversation_max_age_seconds`, `enable_default_condenser`, `init_git_in_empty_workspace`, `git_user_name/email`, `debug` |
| `[llm]`, `[llm.<name>]` | `LLMConfig` | `model`, `api_key`, `base_url`, `temperature`, `max_output_tokens`, `native_tool_calling`, `caching_prompt`, `reasoning_effort`, `log_completions`, `for_routing` |
| `[agent]`, `[agent.<Name>]` | `AgentConfig` | `llm_config = "gpt3"`, `enable_browsing`, `enable_jupyter`, `enable_llm_editor`, `enable_plan_mode`, `enable_mcp`, `classpath` (custom agent), `system_prompt_filename`, `disabled_microagents` |
| `[sandbox]` | `SandboxConfig` | `base_container_image`, `runtime_container_image`, `timeout` (120s), `volumes`, `use_host_network`, `keep_runtime_alive`, `close_delay`, `remote_runtime_api_url`, `api_key`, `enable_gpu`, `runtime_extra_deps`, `runtime_startup_env_vars`, `platform`, `vscode_port`, `trusted_dirs` |
| `[security]` | `SecurityConfig` | `confirmation_mode`, `security_analyzer` |
| `[condenser]`, `[condenser.<name>]` | `CondenserConfig` union | `type = "llm"`, `llm_config`, `keep_first`, `max_size` |
| `[mcp]` | `MCPConfig` | `sse_servers`, `stdio_servers`, `shttp_servers` |
| `[kubernetes]` | `KubernetesConfig` | `namespace`, `ingress_domain`, `pvc_storage_size`, `pvc_storage_class`, resource requests/limits, `image_pull_secret`, `ingress_tls_secret`, `node_selector_key/val`, `tolerations_yaml`, `privileged` |
| `[model_routing]` | `ModelRoutingConfig` | `router_name = "noop_router" | "multimodal_router"` |
| `[extended]` | `ExtendedConfig` | Arbitrary key/values for extensions |

Named LLM groups (`[llm.<name>]`) inherit unspecified values from `[llm]`. Agents point at them with `llm_config = "<name>"`. Named condenser configs are used by evaluation (`EVAL_CONDENSER`).

## Environment variables

`load_from_env` maps env vars onto fields by upper-casing `<prefix><field>`:

| Env var | Field |
|---------|-------|
| `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, ... | `llms['llm'].*` |
| `AGENT_ENABLE_BROWSING`, ... | default `AgentConfig` |
| `SANDBOX_VOLUMES`, `SANDBOX_RUNTIME_CONTAINER_IMAGE`, `SANDBOX_TIMEOUT`, ... | `sandbox.*` |
| `SECURITY_CONFIRMATION_MODE`, ... | `security.*` |
| `RUNTIME`, `MAX_ITERATIONS`, `FILE_STORE`, `DEBUG`, ... | top-level fields |

Booleans accept `true`/`1`. Dicts and lists are parsed with `ast.literal_eval`.

Other notable environment variables (read outside the config models):

| Variable | Effect |
|----------|--------|
| `OPENHANDS_CONFIG_CLS` | Server config class (`ServerConfig` subclass) |
| `CONVERSATION_MANAGER_CLASS` | Conversation manager implementation |
| `OPENHANDS_MCP_CONFIG_CLS`, `OPENHANDS_EXPERIMENT_MANAGER_CLS`, `OPENHANDS_CONVERSATION_VALIDATOR_CLS`, `OPENHANDS_{GITHUB,GITLAB,BITBUCKET}_SERVICE_CLS` | Extension implementations (see [18-Extension Points](18-Extension%20Points.md)) |
| `SESSION_API_KEY` | Protect the server's REST and socket APIs |
| `SERVE_FRONTEND` | Serve `frontend/build` (default `true`) |
| `REDIS_HOST`, `REDIS_PASSWORD` | Socket.IO Redis manager |
| `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` | Provider tokens for headless and CLI runs |
| `OH_RUNTIME_RUNTIME_IMAGE_REPO` | Runtime image repository |
| `DESIRED_NUM_WARM_SERVERS` | Warm pool size for `LocalRuntime` |
| `LOG_LEVEL`, `DEBUG`, `LOG_ALL_EVENTS`, `LOG_JSON`, `DEBUG_RUNTIME` | Logging (`core/logger.py`) |
| `ALLOW_SET_CONVERSATION_ID` | Allow clients to choose conversation IDs (nested runtimes) |

## finalize_config

- Parses `sandbox.volumes` (`host:container[:mode]`, comma-separated). A mount targeting `/workspace` sets `workspace_mount_path`/`workspace_base`. The legacy `WORKSPACE_BASE`/`WORKSPACE_MOUNT_PATH` are deprecated.
- Makes `log_completions_folder` paths absolute and warns about host networking on macOS.
- Creates `cache_dir`, and generates or loads the JWT secret (`.jwt_secret` in the file store) when none is configured.
- For the `cli` runtime, disables Jupyter and browsing for every agent.

## Agent configuration reference (defaults)

| Field | Default |
|-------|---------|
| `enable_browsing` | `True` |
| `enable_llm_editor` | `False` |
| `enable_editor` | `True` |
| `enable_jupyter` | `True` |
| `enable_cmd`, `enable_think`, `enable_finish` | `True` |
| `enable_condensation_request` | `False` |
| `enable_prompt_extensions` | `True` |
| `enable_mcp` | `True` |
| `enable_history_truncation` | `True` |
| `enable_som_visual_browsing` | `True` |
| `enable_plan_mode` | `True` |
| `condenser` | `ConversationWindowCondenserConfig()` |
| `model_routing` | `ModelRoutingConfig(router_name='noop_router')` |
| `system_prompt_filename` | `system_prompt.j2` |
