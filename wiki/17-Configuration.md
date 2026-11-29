17-Configuration
# Configuration

OpenHands is configured through `OpenHandsConfig` (`openhands/core/config/openhands_config.py`), a Pydantic model assembled from defaults, `config.toml`, environment variables and command-line arguments. In the web server, per-user `Settings` (see 11) are merged on top for each conversation.

# Sources and precedence

```mermaid
flowchart LR
    D[Field defaults] --> T[load_from_toml<br/>config.toml]
    T --> E[load_from_env<br/>environment variables]
    E --> A[CLI arguments<br/>setup_config_from_args]
    A --> F[finalize_config]
    F --> CFG[OpenHandsConfig]
    CFG --> WS[Web: WebSession.initialize_agent<br/>merges user Settings]
```

- `load_openhands_config()` (`core/config/utils.py`) creates the config, loads TOML then environment, and calls `finalize_config`.
- `load_from_env` maps fields to upper-case variable names; nested models use their field name as prefix, e.g. `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL`, `SANDBOX_TIMEOUT`, `SANDBOX_BASE_CONTAINER_IMAGE`, `AGENT_ENABLE_BROWSING`, `SECURITY_CONFIRMATION_MODE`, `RUNTIME`, `MAX_ITERATIONS`.
- `setup_config_from_args(args)` (headless/resolver) applies `--config-file`, `--llm-config`, `--agent-config`, `--agent-cls`, `--max-iterations`, `--max-budget-per-task`, `--runtime`, etc.
- `finalize_config` resolves workspace paths, creates the cache directory, generates `jwt_secret` if missing (`get_or_create_jwt_secret`) and propagates LLM logging settings.

# `config.toml` layout

```toml
[core]                  # OpenHandsConfig top-level fields
runtime = "docker"
default_agent = "CodeActAgent"
max_iterations = 500
file_store = "local"
file_store_path = "~/.openhands"

[llm]                   # default LLMConfig
model = "anthropic/claude-sonnet-4-20250514"
api_key = "..."

[llm.draft_editor]      # named LLM config (referenced by agents or services)
model = "..."

[agent]                 # default AgentConfig
enable_browsing = true
enable_jupyter = true

[agent.ReadOnlyAgent]   # per-agent overrides
llm_config = "draft_editor"

[sandbox]               # SandboxConfig
timeout = 120
base_container_image = "nikolaik/python-nodejs:python3.12-nodejs22"

[security]              # SecurityConfig
confirmation_mode = false
security_analyzer = "llm"

[condenser]             # CondenserConfig for the default agent
type = "llm"

[mcp]                   # MCPConfig
stdio_servers = [{ name = "fetch", command = "uvx", args = ["mcp-server-fetch"] }]

[model_routing]         # ModelRoutingConfig
router_name = "noop_router"

[kubernetes]            # KubernetesConfig
[cli]                   # CLIConfig
[extended]              # free-form ExtendedConfig for extensions
```

The repository ships a fully commented `config.template.toml`.

# Main configuration classes

| Class | File | Key fields |
|---|---|---|
| `OpenHandsConfig` | `openhands_config.py` | `llms`, `agents`, `default_agent`, `sandbox`, `security`, `extended`, `runtime` (`docker`), `file_store` (`local`), `file_store_path`, `file_store_web_hook_*`, `enable_browser`, `save_trajectory_path`, `replay_trajectory_path`, `search_api_key`, `workspace_base`, `workspace_mount_path_in_sandbox`, `cache_dir`, `run_as_openhands`, `max_iterations`, `max_budget_per_task`, `init_git_in_empty_workspace`, `jwt_secret`, `debug`, `file_uploads_*`, `conversation_max_age_seconds`, `enable_default_condenser`, `max_concurrent_conversations`, `mcp_host`, `mcp`, `kubernetes`, `cli`, `git_user_name`, `git_user_email` |
| `LLMConfig` | `llm_config.py` | `model`, `api_key`, `base_url`, `api_version`, AWS credentials, `num_retries`, `retry_*`, `timeout`, `temperature`, `top_p`, `max_input_tokens`, `max_output_tokens`, `input_cost_per_token`, `output_cost_per_token`, `disable_vision`, `caching_prompt`, `log_completions`, `native_tool_calling`, `reasoning_effort`, `custom_tokenizer`, `safety_settings`, `for_routing` |
| `AgentConfig` | `agent_config.py` | `classpath`, `llm_config`, `enable_browsing`, `enable_llm_editor`, `enable_editor`, `enable_jupyter`, `enable_cmd`, `enable_think`, `enable_finish`, `enable_condensation_request`, `enable_prompt_extensions`, `enable_mcp`, `enable_plan_mode`, `enable_history_truncation`, `enable_som_visual_browsing`, `disabled_microagents`, `system_prompt_filename`, `condenser`, `model_routing`, `cli_mode` |
| `SandboxConfig` | `sandbox_config.py` | `remote_runtime_api_url`, `local_runtime_url`, `keep_runtime_alive`, `pause_closed_runtimes`, `rm_all_containers`, `api_key`, `base_container_image`, `runtime_container_image`, `user_id`, `timeout`, `remote_runtime_init_timeout`, `use_host_network`, `runtime_extra_build_args`, `enable_auto_lint`, `initialize_plugins`, `force_rebuild_runtime`, `runtime_extra_deps`, `runtime_startup_env_vars`, `browsergym_eval_env`, `platform`, `close_delay`, `remote_runtime_resource_factor`, `enable_gpu`, `docker_runtime_kwargs`, `volumes`, `vscode_port` |
| `SecurityConfig` | `security_config.py` | `confirmation_mode`, `security_analyzer` |
| `MCPConfig` | `mcp_config.py` | `sse_servers`, `stdio_servers`, `shttp_servers` (see 9) |
| Condenser configs | `condenser_config.py` | one model per `type` (see 7.2) |
| `ModelRoutingConfig` | `model_routing_config.py` | `router_name`, `llms_for_routing` (see 6.1) |
| `KubernetesConfig` | `kubernetes_config.py` | namespace, ingress domain, storage class, PVC size, resource requests/limits, privileged, node selector, tolerations |
| `CLIConfig` | `cli_config.py` | CLI options such as `vi_mode` |

`OpenHandsConfig.get_llm_config(name)`, `get_agent_config(name)` and `get_llm_config_from_agent(agent_name)` resolve named sections with fallback to the defaults; named `[llm.<name>]` sections inherit unspecified fields from `[llm]`.

# Server-level configuration

Environment variables read by the server package include `SESSION_API_KEY`, `CONVERSATION_MANAGER_CLASS`, `OPENHANDS_CONFIG_CLS`, `REDIS_HOST` / `REDIS_PASSWORD`, `PERMITTED_CORS_ORIGINS`, `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS`, `OH_RUNTIME_RUNTIME_IMAGE_REPO`, and the storage variables in 11 (`AWS_S3_BUCKET`, `GOOGLE_CLOUD_BUCKET_NAME`, ...). Class-replacement variables are listed in 18-Extension Points.

# Per-conversation configuration

`WebSession.initialize_agent(settings, ...)` copies user `Settings` into a deep copy of the server config: agent class, LLM model/key/base URL, max iterations and budget, confirmation mode and analyzer, sandbox images, `mcp_config`, `search_api_key`, git user, condenser choice. `POST /api/conversations/{id}/exp-config` and `ExperimentManager` (18) can further override agent settings for experiments.
