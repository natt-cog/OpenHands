11-Configuration and Extension
# Configuration and Extension

Configuration is split into application defaults, per-component settings, entry-point overrides, and Web-specific configuration. Treat the schemas as the source of truth for available fields and types.

## Load order and ownership

[load_openhands_config](../openhands/core/config/utils.py) creates `OpenHandsConfig`, reads TOML, applies environment values, finalizes the configuration, and registers custom agents. Entry points can then apply command arguments. Web sessions also populate per-user and conversation-specific settings from persistence; those are not global defaults. [config.template.toml](../config.template.toml) shows selectable groups and examples.

| Area | Source |
| --- | --- |
| Default agent, runtime, stores, limits and session paths | [OpenHandsConfig](../openhands/core/config/openhands_config.py) |
| Providers, capabilities and model endpoints | [LLMConfig](../openhands/core/config/llm_config.py) |
| Tools, prompt files and history behavior | [AgentConfig](../openhands/core/config/agent_config.py), [CondenserConfig](../openhands/core/config/condenser_config.py) |
| Images, filesystems, networks and lifecycle | [SandboxConfig](../openhands/core/config/sandbox_config.py), [KubernetesConfig](../openhands/core/config/kubernetes_config.py) |
| Tool servers and action approval | [MCPConfig](../openhands/core/config/mcp_config.py), [SecurityConfig](../openhands/core/config/security_config.py) |
| Web composition and implementation classes | [ServerConfig](../openhands/server/config/server_config.py) |

See [Extension Points](11.1-Extension-Points.md) and [Deployment and Operations](11.2-Deployment-and-Operations.md).

## Resolution lifecycle

```mermaid
flowchart LR
    D["Pydantic defaults"] --> T["TOML groups"]
    T --> E["Environment overrides"]
    E --> F["Finalize and register"]
    F --> A["Mode-specific args or session settings"]
    A --> C["Factories construct components"]
```

[load_from_toml](../openhands/core/config/utils.py) handles grouped settings; `load_from_env` walks supported fields and applies the entry's typed environment values. `finalize_config` resolves workspace/mount compatibility, prepares the cache directory and can initialize signing material. `setup_config_from_args` then applies CLI/direct-run options on the path that invokes it. Server composition is separately selected by `OPENHANDS_CONFIG_CLS`; per-user Web settings do not rewrite the static TOML template.

| Key | Schema default | Effect |
| --- | --- | --- |
| `core.runtime` | `docker` | Runtime implementation selection. |
| `core.cache_dir` | `/tmp/cache` | Application cache path prepared during finalization. |
| `agent.classpath` | Unset | Custom agent class path for registration. |
| `llm.api_key` | Unset | Provider authentication input; configuration templates should not contain live values. |

Check schema defaults rather than treating commented example values as active values. Invalid typed configuration and import failures can occur before the first task; an overridden LLM model may also fail only when called. For extensions, keep configuration at the owning layer and prefer named groups or interface substitutions to unrelated global flags.

- [Logging and Telemetry](11.3-Logging-and-Telemetry.md)
