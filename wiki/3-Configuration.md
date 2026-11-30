3-Configuration

# Configuration

All runtime configuration is a tree of Pydantic models rooted at `OpenHandsConfig` (`openhands/core/config/openhands_config.py`). The web server adds per-user `Settings` on top (see [14-Storage](14-Storage.md)).

## Loading order

```mermaid
flowchart LR
    D[Model defaults] --> T[config.toml<br/>load_from_toml]
    T --> E[Environment variables<br/>load_from_env]
    E --> F[finalize_config]
    F --> CA[register_custom_agents]
    CA --> A[CLI arguments<br/>setup_config_from_args]
    A --> S[Web UI Settings<br/>per conversation]
```

- `load_openhands_config(config_file='config.toml')`: defaults → TOML → environment → `finalize_config` → `register_custom_agents`. Used by the server (`openhands/server/shared.py`).
- `setup_config_from_args(args)`: same, using `--config-file`, then applies `-l/--llm-config` (a named `[llm.<name>]` group), `--agent-config`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--selected-repo`. Used by the CLI, headless mode and evaluation.
- In the server, `WebSession.initialize_agent` copies the user's `Settings` (model, API key, agent, limits, security, sandbox images, MCP, condenser) into a per-conversation copy of the config.

### Environment variables

`load_from_env` walks the model fields. Top-level fields use their upper-case name (`RUNTIME`, `WORKSPACE_BASE`, `MAX_ITERATIONS`); nested models use a prefix: `LLM_` (`LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`), `AGENT_`, `SANDBOX_` (`SANDBOX_TIMEOUT`, `SANDBOX_VOLUMES`, `SANDBOX_RUNTIME_STARTUP_ENV_VARS`), `SECURITY_`, `KUBERNETES_` and so on. Dicts and lists are parsed from JSON-like strings.

### TOML

`config.template.toml` documents every section:

| Section | Model | Purpose |
|---|---|---|
| `[core]` | `OpenHandsConfig` | Global settings |
| `[llm]`, `[llm.<name>]` | `LLMConfig` | Default and named LLM configs; named ones inherit from `[llm]` |
| `[agent]`, `[agent.<Name>]` | `AgentConfig` | Default and per-agent settings; a section with `classpath` registers a custom agent |
| `[sandbox]` | `SandboxConfig` | Sandbox and runtime |
| `[security]` | `SecurityConfig` | Confirmation and analyzer |
| `[condenser]` | `CondenserConfig` | Default memory condenser |
| `[mcp]` | `MCPConfig` | MCP servers |
| `[kubernetes]` | `KubernetesConfig` | Kubernetes runtime |
| `[model_routing]` | `ModelRoutingConfig` | Router name and models |
| `[cli]` | `CLIConfig` | `vi_mode` |
| `[extended]` | `ExtendedConfig` | Free-form keys for extensions |

## Main fields

### `[core]` (`OpenHandsConfig`)

| Field | Default | Meaning |
|---|---|---|
| `runtime` | `docker` | Runtime name ([10-Runtime](10-Runtime.md)) |
| `default_agent` | `CodeActAgent` | Agent class name |
| `max_iterations` | `500` | Iteration limit |
| `max_budget_per_task` | `None` | Cost limit in USD |
| `file_store`, `file_store_path` | `local`, `~/.openhands` | Persistence ([14-Storage](14-Storage.md)) |
| `file_store_web_hook_url`, `_headers`, `_batch` | none | Mirror writes to a webhook |
| `workspace_base`, `workspace_mount_path_in_sandbox` | `None`, `/workspace` | Host workspace and its sandbox path |
| `enable_browser` | `true` | Start the sandbox browser |
| `save_trajectory_path`, `replay_trajectory_path`, `save_screenshots_in_trajectory` | none | Trajectory export and replay |
| `search_api_key` | none | Tavily key; enables the search MCP server |
| `max_concurrent_conversations` | `3` | Running agent loops per user in the server |
| `conversation_max_age_seconds` | `864000` | Conversation age limit |
| `enable_default_condenser` | `true` | Default condenser for new settings |
| `mcp_host` | `localhost:<port>` | Host for the built-in MCP server URL |
| `git_user_name`, `git_user_email` | `openhands`, `openhands@all-hands.dev` | Git identity in the sandbox |
| `file_uploads_*` | | Upload size and type limits |
| `jwt_secret`, `debug`, `disable_color`, `cache_dir`, `run_as_openhands`, `init_git_in_empty_workspace` | | Miscellaneous |

### `LLMConfig`

`model` (default `claude-sonnet-4-20250514`), `api_key`, `base_url`, `api_version`, AWS credentials and region, `num_retries` (5), `retry_multiplier` (8), `retry_min_wait` (8), `retry_max_wait` (64), `timeout`, `temperature` (0.0), `top_p`, `top_k`, `max_input_tokens`, `max_output_tokens`, `input_cost_per_token`, `output_cost_per_token`, `custom_llm_provider`, `drop_params`, `modify_params`, `disable_vision`, `disable_stop_word`, `caching_prompt` (true), `native_tool_calling`, `reasoning_effort`, `seed`, `safety_settings`, `log_completions`, `custom_tokenizer`, `max_message_chars`, `for_routing`. See [7-LLM Layer](7-LLM_Layer.md).

### `AgentConfig`

`llm_config` (name of an `[llm.<name>]` group), `classpath`, `system_prompt_filename` (`system_prompt.j2`), tool switches `enable_browsing`, `enable_editor`, `enable_llm_editor`, `enable_jupyter`, `enable_cmd`, `enable_think`, `enable_finish`, `enable_condensation_request`, `enable_plan_mode`, `enable_som_visual_browsing`, plus `enable_prompt_extensions`, `enable_mcp`, `disabled_microagents`, `enable_history_truncation`, `condenser` (default `ConversationWindowCondenserConfig`), `model_routing`, `cli_mode`, `extended`. See [6-Agents](6-Agents.md).

### `SandboxConfig`

| Group | Fields |
|---|---|
| Images | `base_container_image` (`nikolaik/python-nodejs:python3.12-nodejs22`), `runtime_container_image`, `platform`, `force_rebuild_runtime`, `runtime_extra_deps`, `runtime_extra_build_args` |
| Lifecycle | `timeout` (120 s per action), `keep_runtime_alive`, `pause_closed_runtimes`, `rm_all_containers`, `close_delay` |
| Networking | `use_host_network`, `additional_networks`, `runtime_binding_address`, `local_runtime_url`, `vscode_port` |
| Remote | `remote_runtime_api_url`, `api_key`, `remote_runtime_init_timeout`, `remote_runtime_api_timeout`, `remote_runtime_enable_retries`, `remote_runtime_class`, `remote_runtime_resource_factor` |
| Workspace | `volumes` (`host:container[:mode]`, comma-separated), `selected_repo`, `trusted_dirs`, `user_id` |
| Plugins and env | `initialize_plugins`, `runtime_startup_env_vars`, `browsergym_eval_env`, `enable_auto_lint` |
| Hardware | `enable_gpu`, `cuda_visible_devices`, `docker_runtime_kwargs` |

### Other sections

- `[security]`: `confirmation_mode`, `security_analyzer` ([12-Security Analysis](12-Security_Analysis.md)).
- `[condenser]`: a `type` plus type-specific fields ([8.1-Condensers](8.1-Condensers.md)).
- `[mcp]`: `sse_servers`, `shttp_servers`, `stdio_servers` ([11-MCP Integration](11-MCP_Integration.md)).
- `[kubernetes]`: namespace, ingress, PVC, resources, node selector, tolerations ([10.2-Runtime Implementations](10.2-Runtime_Implementations.md)).
- `[model_routing]`: `router_name` (`noop_router` or `multimodal_router`) and `llms_for_routing`.

## Server-level configuration

`ServerConfig` and environment variables such as `OPENHANDS_CONFIG_CLS`, `CONVERSATION_MANAGER_CLASS`, `SESSION_API_KEY`, `SERVE_FRONTEND`, `REDIS_HOST`, `port` control the web server ([13-Server](13-Server.md)).
