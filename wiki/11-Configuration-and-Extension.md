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
