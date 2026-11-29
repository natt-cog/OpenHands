14-Configuration
# Configuration

Configuration is defined as Pydantic models in `openhands/core/config/` and loaded from (in increasing precedence) defaults, `config.toml`, environment variables and command-line arguments. In the web app, per-user `Settings` are layered on top for each conversation.

# Configuration model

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
      runtime, file_store, file_store_path
      max_iterations, max_budget_per_task
      ...
    }
    class AgentConfig {
      llm_config, classpath, system_prompt_filename
      enable_* tool flags
      condenser: CondenserConfig
      model_routing: ModelRoutingConfig
      disabled_microagents
    }
    OpenHandsConfig *-- LLMConfig
    OpenHandsConfig *-- AgentConfig
    OpenHandsConfig *-- SandboxConfig
    OpenHandsConfig *-- SecurityConfig
    OpenHandsConfig *-- MCPConfig
    OpenHandsConfig *-- KubernetesConfig
    AgentConfig *-- CondenserConfig
    AgentConfig *-- ModelRoutingConfig
```

| File | Model | TOML section |
|---|---|---|
| `openhands_config.py` | `OpenHandsConfig` | `[core]` |
| `llm_config.py` | `LLMConfig` | `[llm]`, `[llm.<name>]` |
| `agent_config.py` | `AgentConfig` | `[agent]`, `[agent.<AgentName>]` |
| `sandbox_config.py` | `SandboxConfig` | `[sandbox]` |
| `security_config.py` | `SecurityConfig` | `[security]` |
| `condenser_config.py` | `CondenserConfig` union | `[condenser]` |
| `mcp_config.py` | `MCPConfig` | `[mcp]` |
| `kubernetes_config.py` | `KubernetesConfig` | `[kubernetes]` |
| `model_routing_config.py` | `ModelRoutingConfig` | `[model_routing]` |
| `cli_config.py` | `CLIConfig` | `[cli]` |
| `extended_config.py` | `ExtendedConfig` (free-form dict for extensions) | `[extended]` |

# Important settings

**`[core]` (`OpenHandsConfig`)**

| Key | Default / meaning |
|---|---|
| `default_agent` | `CodeActAgent` |
| `runtime` | `docker` (see [6-Runtime](6-Runtime.md)) |
| `file_store`, `file_store_path` | `local`, `~/.openhands` |
| `file_store_web_hook_url`, `file_store_web_hook_headers`, `file_store_web_hook_batch` | Mirror writes to a web hook |
| `workspace_base`, `workspace_mount_path_in_sandbox` | Host workspace mounted in the sandbox (the latter is deprecated in favor of `sandbox.volumes`) |
| `max_iterations`, `max_budget_per_task` | Control-flag limits |
| `enable_browser` | Enable BrowserGym in the sandbox |
| `save_trajectory_path`, `save_screenshots_in_trajectory`, `replay_trajectory_path` | Trajectory export and replay |
| `search_api_key` | Tavily key, added as an MCP search server |
| `jwt_secret` | Used for session ids and tokens (auto-generated and stored if absent) |
| `max_concurrent_conversations`, `conversation_max_age_seconds` | Server limits |
| `enable_default_condenser` | Default condenser in the web app |
| `init_git_in_empty_workspace`, `git_user_name`, `git_user_email` | Workspace git setup |
| `mcp_host` | Host used to build the default `/mcp` URL |
| `file_uploads_max_file_size_mb`, `file_uploads_restrict_file_types`, `file_uploads_allowed_extensions` | Upload restrictions |
| `debug`, `run_as_openhands` | Debug logging; run sandbox commands as the `openhands` user |

**`[llm]` (`LLMConfig`)** — `model` (default `claude-sonnet-4-20250514`), `api_key`, `base_url`, `api_version`, AWS credentials (`aws_access_key_id`, `aws_secret_access_key`, `aws_region_name`), `num_retries` (5), `retry_min_wait` (8), `retry_max_wait` (64), `retry_multiplier` (8), `timeout`, `temperature` (0), `top_p`, `top_k`, `max_input_tokens`, `max_output_tokens`, `max_message_chars`, `input_cost_per_token`, `output_cost_per_token`, `custom_llm_provider`, `ollama_base_url`, `drop_params`, `modify_params`, `disable_vision`, `disable_stop_word`, `caching_prompt` (true), `log_completions`, `log_completions_folder`, `custom_tokenizer`, `native_tool_calling`, `reasoning_effort`, `seed`, `safety_settings`, `for_routing`. Named sections like `[llm.draft_editor]` define additional configs that agents, condensers or routers reference by name.

**`[agent]` (`AgentConfig`)** — `classpath`, `system_prompt_filename`, `enable_browsing`, `enable_llm_editor`, `enable_editor`, `enable_jupyter`, `enable_cmd`, `enable_think`, `enable_finish`, `enable_condensation_request`, `enable_prompt_extensions`, `enable_mcp`, `enable_history_truncation`, `enable_som_visual_browsing`, `enable_plan_mode`, `disabled_microagents`, `condenser`, `model_routing`, `cli_mode`, `extended`. `[agent.<Name>]` sections override values for one agent (and may set `llm_config = "<llm name>"`).

**`[sandbox]` (`SandboxConfig`)** — `base_container_image`, `runtime_container_image`, `timeout` (120 s), `user_id`, `use_host_network`, `additional_networks`, `runtime_binding_address`, `runtime_extra_deps`, `runtime_extra_build_args`, `runtime_startup_env_vars`, `force_rebuild_runtime`, `initialize_plugins`, `enable_auto_lint`, `browsergym_eval_env`, `platform`, `keep_runtime_alive`, `pause_closed_runtimes`, `rm_all_containers`, `close_delay`, `remote_runtime_api_url`, `api_key`, `remote_runtime_init_timeout`, `remote_runtime_resource_factor`, `local_runtime_url`, `enable_gpu`, `cuda_visible_devices`, `docker_runtime_kwargs`, `volumes`, `selected_repo`, `trusted_dirs`, `vscode_port`.

**`[security]`** — `confirmation_mode`, `security_analyzer` (`invariant` or `llm`).

**`[condenser]`** — `type` plus type-specific fields (see [5.1](5.1-Conversation%20Memory%20and%20Condensers.md)).

**`[mcp]`** — `sse_servers`, `shttp_servers`, `stdio_servers`.

**`[model_routing]`** — `router_name` (default `noop_router`) and `llms_for_routing` (LLM configs marked `for_routing`).

**`[kubernetes]`** — `namespace`, `ingress_domain`, `pvc_storage_size`, `pvc_storage_class`, `resource_cpu_request`, `resource_memory_request`, `resource_memory_limit`, `image_pull_secret`, `ingress_tls_secret`, `node_selector_key`, `node_selector_val`, `tolerations_yaml`, `privileged`.

`config.template.toml` documents these with comments and contains the sections `[core]`, `[llm]`, `[llm.draft_editor]`, `[llm.gpt4o-mini]`, `[agent]`, `[agent.RepoExplorerAgent]`, `[agent.CustomAgent]`, `[sandbox]`, `[security]`, `[condenser]`, `[kubernetes]`, `[model_routing]`.

# Loading pipeline

```mermaid
flowchart LR
    D[Model defaults] --> T["load_from_toml(config.toml)<br/>[core], [llm.*], [agent.*], [sandbox], [security], [mcp], [condenser], [kubernetes], [model_routing], [extended]"]
    T --> E["load_from_env(os.environ)<br/>FIELD names upper-cased with nested prefixes"]
    E --> A["CLI args (setup_config_from_args)<br/>-l/--llm-config, --agent-config, -c, -i, -b, -d, --selected-repo, ..."]
    A --> F["finalize_config()<br/>paths, jwt secret, cache dir, workspace mount"]
    F --> R["register_custom_agents()"]
    R --> CFG[OpenHandsConfig]
    CFG --> S["Web: WebSession merges user Settings per conversation"]
```

Environment variable names are derived from field names: top-level `OpenHandsConfig` fields map directly (`RUNTIME`, `MAX_ITERATIONS`, `WORKSPACE_BASE`), nested models use their field name as prefix (`LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, `SANDBOX_TIMEOUT`, `SANDBOX_RUNTIME_CONTAINER_IMAGE`, `AGENT_ENABLE_BROWSING`, `SECURITY_CONFIRMATION_MODE`). `load_openhands_config()` combines TOML and environment loading; `setup_config_from_args(args)` adds CLI arguments.

# Command-line arguments

`openhands/core/config/arg_utils.py` defines three parsers:

| Parser | Used by | Arguments |
|---|---|---|
| Common | all | `--config-file`, `-t/--task`, `-f/--file`, `-n/--name`, `--log-level`, `-l/--llm-config`, `--agent-config`, `-v/--version` |
| Headless (`get_headless_parser`) | `python -m openhands.core.main` | common + `-d/--directory`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--no-auto-continue`, `--selected-repo` |
| Evaluation | `evaluation/` | headless + `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids` |
| CLI (`get_cli_parser`) | `openhands` | subcommands `serve` (`--mount-cwd`, `--gpu`) and `cli` (`--override-cli-mode`, `--conversation`, plus common arguments) |

# Server-side configuration

Server behavior is configured by `ServerConfig` and environment variables (see [9-Server and Web API](9-Server%20and%20Web%20API.md)): `OPENHANDS_CONFIG_CLS`, `CONVERSATION_MANAGER_CLASS`, `SESSION_API_KEY`, `REDIS_HOST`, `SERVE_FRONTEND`, `port`, `LOG_LEVEL`, `DEBUG`, `LOG_TO_FILE`, `OH_RUNTIME_RUNTIME_IMAGE_REPO`, and the service class overrides listed in [15-Extension Points](15-Extension%20Points.md).
