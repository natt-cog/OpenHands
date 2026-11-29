8-MCP Integration
# MCP Integration

OpenHands is both an **MCP client** (agents call external MCP tools) and an **MCP server** (it exposes its own tools, such as opening pull requests, at `/mcp`).

# Configuration

`MCPConfig` (`openhands/core/config/mcp_config.py`) has three lists:

| Field | Model | Transport |
|---|---|---|
| `sse_servers` | `MCPSSEServerConfig(url, api_key)` | Server-sent events |
| `shttp_servers` | `MCPSHTTPServerConfig(url, api_key, timeout)` | Streamable HTTP |
| `stdio_servers` | `MCPStdioServerConfig(name, command, args, env)` | Process inside the sandbox, behind the MCP proxy |

Sources that are merged (`MCPConfig.merge`):

1. `[mcp]` in `config.toml`, or the user's `mcp_config` setting in the web UI.
2. Defaults from `OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)`: the OpenHands server's own SHTTP endpoint `http://{host}/mcp/mcp`, and a search-engine stdio server when `search_api_key` is set. The class can be replaced with `OPENHANDS_MCP_CONFIG_CLS`.
3. `mcp_tools` from repository microagents (`Memory.get_microagent_mcp_tools`).

# Tool discovery and calls

```mermaid
sequenceDiagram
    participant S as Session setup
    participant R as Runtime
    participant P as MCP proxy in sandbox
    participant C as MCPClient
    participant A as Agent
    S->>R: add_mcp_tools_to_agent(agent, runtime, memory)
    R->>P: POST /update_mcp_server (stdio servers)
    R->>R: build final config: SSE + SHTTP + proxy URL
    R->>C: create_mcp_clients() / fetch_mcp_tools_from_config()
    C-->>R: tool schemas
    R-->>A: agent.set_mcp_tools(tools)
    Note over A: later
    A->>A: LLM calls an MCP tool -> MCPAction(name, arguments)
    A-->>R: MCPAction via EventStream
    R->>C: call_tool_mcp(clients, action)
    C-->>R: CallToolResult
    R->>R: MCPObservation(content JSON)
```

`openhands/mcp/`:

- `client.py`: `MCPClient` (FastMCP-based) with `connect_http` (SSE / SHTTP), `connect_stdio`, `call_tool`. Tools are wrapped as `MCPClientTool`.
- `utils.py`: `convert_mcp_clients_to_tools` (to OpenAI tool schema), `create_mcp_clients`, `fetch_mcp_tools_from_config`, `call_tool_mcp` (finds the client that owns the tool and returns `MCPObservation` or `ErrorObservation`), `add_mcp_tools_to_agent`.
- `error_collector.py`: `MCPErrorCollector`, used by the CLI `/mcp` command to show connection errors.

The agent sees MCP tools next to its built-in tools. `function_calling.response_to_actions` maps a call whose name is in `mcp_tool_names` to `MCPAction`.

# OpenHands as an MCP server

`openhands/server/routes/mcp.py` defines a FastMCP server, mounted by `openhands/server/app.py` at `/mcp`. Its tools:

| Tool | Purpose |
|---|---|
| `create_pr` | Open a GitHub pull request with the user's token |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

Each tool finds the conversation from the request headers, adds a link back to the conversation (`get_conversation_link`), and stores the PR number in the conversation metadata (`save_pr_metadata`). Because the default MCP config points the agent at this endpoint, agents can open PRs without holding provider tokens in tool arguments.
