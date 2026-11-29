10-Integrations
# Integrations

Integration code connects the core agent loop to repository APIs, issue workflows, tool servers, and an editor bridge. Keep authentication, workspace cloning, and publication separate: they occur at different layers and can have different permissions.

- [Git Providers](10.1-Git-Providers.md)
- [Issue Resolver](10.2-Issue-Resolver.md)
- [Model Context Protocol](10.3-Model-Context-Protocol.md)
- [Editor Integration](10.4-Editor-Integration.md)

The optional [Enterprise Edition](13-Enterprise-Edition.md) adds hosted versions of some integration services and additional webhook-driven flows.

## Integration boundaries

```mermaid
flowchart LR
    H["Web or automation"] --> P["Git provider services"]
    H --> R["Resolver orchestration"]
    R --> C["Core controller"]
    C --> W["Workspace checkout"]
    C --> M["MCP tools"]
    P --> G["Remote provider APIs"]
    M --> X["Tool servers"]
    E["Editor extension"] --> H
```

[ProviderHandler](../openhands/integrations/provider.py) fronts repository operations, while [IssueResolver](../openhands/resolver/issue_resolver.py) builds a task and records its result. [MCPClient](../openhands/mcp/client.py) connects independently of both. Do not reuse an issue-service token as an execution server credential or infer a published change from a workspace edit.

| Key | Default | Effect |
| --- | --- | --- |
| `sandbox.selected_repo` | Unset | Optional repository selection on a direct-run path. |
| `agent.enable_mcp` | `true` | Permits discovered MCP tools to be attached to supported agents. |
| `mcp.sse_servers`, `mcp.shttp_servers`, `mcp.stdio_servers` | Empty lists | No user-specified tool servers in the base schema. |

See [SandboxConfig](../openhands/core/config/sandbox_config.py), [MCPConfig](../openhands/core/config/mcp_config.py) and [config.template.toml](../config.template.toml). Identify failure at provider discovery, workspace checkout, tool connection or publication before retrying. Add a provider adapter, MCP server or launcher at its own interface rather than treating all integrations as new core runtimes.
