7-MCP Integration
# MCP Integration

OpenHands supports the [Model Context Protocol](https://modelcontextprotocol.io) in two directions:

1. **As an MCP client**: the agent can call tools on external MCP servers (SSE, streamable HTTP, or stdio).
2. **As an MCP server**: the OpenHands server exposes its own tools (e.g. creating pull requests) at `/mcp`.

# Configuration

`openhands/core/config/mcp_config.py`:

| Model | Fields | Transport |
|---|---|---|
| `MCPSSEServerConfig` | `url`, `api_key` | Server-Sent Events |
| `MCPSHTTPServerConfig` | `url`, `api_key` | Streamable HTTP |
| `MCPStdioServerConfig` | `name`, `command`, `args`, `env` | Subprocess stdio |
| `MCPConfig` | `sse_servers`, `stdio_servers`, `shttp_servers` | Validated (unique URLs, valid names), mergeable |

Sources of MCP servers:

- `[mcp]` section of `config.toml` (`MCPConfig.from_toml_section`).
- User settings in the web UI (`Settings.mcp_config`), managed on the MCP settings page.
- Microagent frontmatter `mcp_tools` (e.g. `microagents/default-tools.md` adds the `fetch` stdio server).
- The default OpenHands server config from `OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)`: a streamable-HTTP server pointing to the OpenHands server's own `/mcp/mcp` endpoint, plus a Tavily search stdio server (`npx -y tavily-mcp@0.2.1`) when `search_api_key` starts with `tvly-`. This class can be replaced via `OPENHANDS_MCP_CONFIG_CLS`.
- CLI `/mcp` commands that add/remove servers in `~/.openhands/config.toml`.

# Tool attachment

```mermaid
sequenceDiagram
    participant S as Session setup
    participant U as mcp/utils.py
    participant M as Memory
    participant R as Runtime
    participant AES as action_execution_server
    participant C as MCPClient
    participant A as Agent

    S->>U: add_mcp_tools_to_agent(agent, runtime, memory)
    U->>M: get_microagent_mcp_tools()
    U->>R: get_mcp_config(extra_stdio_servers)
    R->>AES: POST /update_mcp_server (stdio servers)
    AES->>AES: MCPProxyManager.update_and_remount at /mcp
    R-->>U: MCPConfig (sandbox proxy + configured SSE/SHTTP)
    U->>C: fetch_mcp_tools_from_config -> connect, list_tools
    C-->>U: tool schemas
    U->>A: agent.set_mcp_tools(tools)
```

- Stdio servers are not run in the backend process: they are forwarded into the sandbox, where `MCPProxyManager` (`openhands/runtime/mcp/proxy/manager.py`) uses FastMCP to proxy them over HTTP at the action execution server's `/mcp` path. `CLIRuntime` runs them locally instead.
- On Windows, MCP setup is skipped.
- `MCPClient` (`openhands/mcp/client.py`) wraps a FastMCP client: `connect_http(server)` (SSE or SHTTP, with bearer/API-key headers and conversation id), `connect_stdio(server)`, `call_tool(name, args)`. `MCPClientTool` (`openhands/mcp/tool.py`) converts MCP tool definitions to OpenAI-style function tools.

# Tool execution

```mermaid
flowchart LR
    LLM -->|tool call with MCP tool name| FC[response_to_actions]
    FC --> MA[MCPAction name, arguments]
    MA --> ES[(EventStream)]
    ES --> RT[Runtime.call_tool_mcp]
    RT --> CL[create_mcp_clients from get_mcp_config]
    CL --> SRV[MCP server: sandbox proxy / SSE / SHTTP]
    SRV --> OBS[MCPObservation content JSON]
    OBS --> ES
```

`call_tool_mcp(mcp_clients, action)` finds the client that owns the tool and returns an `MCPObservation` with the serialized result (or an `ErrorObservation`).

# OpenHands as an MCP server

`openhands/server/routes/mcp.py` defines `mcp_server = FastMCP(...)`, mounted by `openhands/server/app.py` at `/mcp` (streamable HTTP). Tools:

| Tool | Purpose |
|---|---|
| `create_pr` | Open a GitHub pull request using the user's stored provider token |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

Each tool resolves the user's provider tokens from request headers/conversation, appends a link to the conversation (`get_conversation_link`) and records the PR number in conversation metadata (`save_pr_metadata`). Because the default MCP config points the agent at this endpoint, agents can open PRs without seeing raw tokens.
