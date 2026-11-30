11-MCP Integration

# MCP Integration

OpenHands is both an **MCP client** (agents can call tools from external Model Context Protocol servers) and an **MCP server** (it exposes its own tools, such as creating pull requests, to the agent).

## Configuration

`[mcp]` (`MCPConfig`, `openhands/core/config/mcp_config.py`):

| Field | Type | Transport |
|---|---|---|
| `sse_servers` | `list[MCPSSEServerConfig]` (`url`, `api_key`) | Server-Sent Events |
| `shttp_servers` | `list[MCPSHTTPServerConfig]` (`url`, `api_key`) | Streamable HTTP |
| `stdio_servers` | `list[MCPStdioServerConfig]` (`name`, `command`, `args`, `env`) | Process started in the sandbox |

URLs are validated and duplicates rejected. The same model is used in user `Settings` (`mcp_config`) in the web UI and in microagent frontmatter (`mcp_tools`, stdio only).

`OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` adds defaults in server mode:

- The OpenHands MCP server at `http://<host>/mcp/mcp` (streamable HTTP).
- A Tavily search stdio server (`npx -y tavily-mcp@0.2.1`) when `search_api_key` starts with `tvly-`.

The class can be replaced with the `OPENHANDS_MCP_CONFIG_CLS` environment variable (the enterprise server does this).

## Client side

`openhands/mcp/`:

| File | Content |
|---|---|
| `client.py` | `MCPClient` built on `fastmcp`: `connect_http` (SSE or SHTTP, with API key and `X-OpenHands-ServerConversation-ID` header) and `connect_stdio`, `list_tools`, `call_tool` |
| `tool.py` | `MCPClientTool`, the tool schema shown to the LLM |
| `utils.py` | `create_mcp_clients`, `fetch_mcp_tools_from_config`, `convert_mcp_clients_to_tools`, `call_tool_mcp`, `add_mcp_tools_to_agent` |
| `error_collector.py` | Collects connection errors so the UI can show them |

```mermaid
sequenceDiagram
    participant S as Setup (run_controller / AgentSession)
    participant M as Memory
    participant R as Runtime
    participant A as Agent
    participant X as MCP servers
    S->>M: get_microagent_mcp_tools()
    S->>R: get_mcp_config(extra_stdio_servers)
    R->>R: start stdio servers behind MCP proxy in sandbox
    R-->>S: MCPConfig (SSE, SHTTP, proxied stdio)
    S->>X: fetch_mcp_tools_from_config (list_tools)
    S->>A: set_mcp_tools(tools)
    A->>R: MCPAction(name, arguments)
    R->>X: call_tool_mcp (new clients per call)
    X-->>R: result
    R-->>A: MCPObservation(content=JSON result)
```

`add_mcp_tools_to_agent(agent, runtime, memory)`:

1. Collects stdio servers declared by microagents.
2. Calls `runtime.get_mcp_config(extra_stdio_servers)`. For sandboxed runtimes, `ActionExecutionClient.get_mcp_config` posts the stdio servers to `/update_mcp_server`; the action execution server runs them through `MCPProxyManager` (FastMCP proxy) and the runtime returns an SHTTP entry pointing at the sandbox's `/mcp` endpoint. `CLIRuntime` runs stdio servers on the host.
3. Fetches the tool list and calls `agent.set_mcp_tools`.

When the LLM calls one of these tools, `function_calling.response_to_actions` produces an `MCPAction`, and `Runtime._handle_action` routes it to `call_tool_mcp`, which finds the client that owns the tool name and returns an `MCPObservation`.

## Server side

`openhands/server/routes/mcp.py` defines a `FastMCP` server mounted at `/mcp` on the OpenHands app. Tools:

| Tool | Action |
|---|---|
| `create_pr` | Create a GitHub pull request |
| `create_mr` | Create a GitLab merge request |
| `create_bitbucket_pr` | Create a Bitbucket pull request |

Each tool uses the user's provider tokens (`ProviderHandler`), appends a link to the conversation to the description, and saves PR metadata on the conversation (`save_pr_metadata`). The conversation id comes from the `X-OpenHands-ServerConversation-ID` header.

## Related pages

- [10.1-Action Execution Server](10.1-Action_Execution_Server.md)
- [15-Git Provider Integrations](15-Git_Provider_Integrations.md)
