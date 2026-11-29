9-MCP Integration
# MCP Integration

OpenHands supports the [Model Context Protocol](https://modelcontextprotocol.io) in two directions:

1. **As an MCP client** — agents can call tools exposed by external MCP servers (`openhands/mcp/`).
2. **As an MCP server** — the OpenHands web server exposes its own tools at `/mcp` (`openhands/server/routes/mcp.py`).

# Configuration

`openhands/core/config/mcp_config.py`:

| Class | Fields | Transport |
|---|---|---|
| `MCPSSEServerConfig` | `url`, `api_key` | Server-Sent Events |
| `MCPSHTTPServerConfig` | `url`, `api_key` | Streamable HTTP |
| `MCPStdioServerConfig` | `name`, `command`, `args`, `env` | stdio subprocess |
| `MCPConfig` | `sse_servers`, `stdio_servers`, `shttp_servers` | — |

URLs and stdio names/commands are validated. MCP servers come from the `[mcp]` TOML section, from user settings (`Settings.mcp_config`), and from microagent frontmatter (`mcp_tools`).

`OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` adds defaults:

- an SHTTP server `http://{host}/mcp/mcp` pointing back to the OpenHands server's own MCP endpoint;
- a `tavily` stdio server (`npx -y tavily-mcp@0.2.1`) when `search_api_key` starts with `tvly-`.

The implementation class can be replaced with `OPENHANDS_MCP_CONFIG_CLS` (used by the enterprise server).

# Client side

| Module | Element | Purpose |
|---|---|---|
| `mcp/client.py` | `MCPClient` | Connects via `fastmcp` to SSE/SHTTP/stdio servers, lists tools, `call_tool(name, args)` |
| `mcp/tool.py` | `MCPClientTool` | Tool definition with `to_param()` for function calling |
| `mcp/utils.py` | `create_mcp_clients(sse, shttp, conversation_id, stdio)` | Connects to all servers, collecting failures |
| | `fetch_mcp_tools_from_config(mcp_config, conversation_id, use_stdio)` | Returns tool params for the agent |
| | `convert_mcp_clients_to_tools(clients)` | Converts client tools to OpenAI tool dicts |
| | `call_tool_mcp(clients, action)` | Finds the client exposing `action.name` and returns `MCPObservation(content, name, arguments)` |
| | `add_mcp_tools_to_agent(agent, runtime, memory)` | Wires everything together at session start |
| `mcp/error_collector.py` | `MCPErrorCollector` | Collects connection errors for the UI/CLI |

MCP is disabled on Windows (`sys.platform == 'win32'`).

## Session start

```mermaid
sequenceDiagram
    participant S as AgentSession / core.main / CLI
    participant U as add_mcp_tools_to_agent
    participant M as Memory
    participant R as Runtime (ActionExecutionClient)
    participant SB as Sandbox MCP proxy
    participant A as Agent
    S->>U: (agent, runtime, memory)
    U->>M: get_microagent_mcp_tools()
    M-->>U: extra stdio servers
    U->>R: get_mcp_config(extra_stdio_servers)
    R->>SB: POST /update_mcp_server (stdio servers)
    R-->>U: MCPConfig (sse + shttp incl. sandbox proxy)
    U->>U: fetch_mcp_tools_from_config()
    U->>A: set_mcp_tools(tools)
```

`ActionExecutionClient.get_mcp_config()` sends stdio server definitions to the sandbox, where `MCPProxyManager` (`runtime/mcp/proxy/manager.py`, built on `FastMCP`) runs them and re-exposes them as one SHTTP endpoint; the backend then connects only to remote SSE/SHTTP endpoints. `CLIRuntime` instead runs stdio servers locally.

## Tool calls

1. The LLM calls a tool whose name is in the agent's MCP tool list.
2. `response_to_actions` returns `MCPAction(name, arguments)`.
3. `Runtime._handle_action` routes `MCPAction` to `call_tool_mcp`, which (re)creates clients from `get_mcp_config()` and calls `openhands.mcp.call_tool_mcp`.
4. The resulting `MCPObservation` is published with `cause` set to the action id.

# Server side: OpenHands as an MCP server

`openhands/server/routes/mcp.py` creates `mcp_server = FastMCP('mcp', ...)`, mounted at `/mcp` in `server/app.py` (its lifespan is combined with the app lifespan). Tools:

| Tool | Purpose |
|---|---|
| `create_pr` | Open a GitHub pull request using the user's provider token |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

Each tool resolves the conversation from the `X-OpenHands-ServerConversation-ID` header, uses the user's provider tokens, appends a link to the conversation to the description, and stores the PR number in `ConversationMetadata` (`save_pr_metadata`). Because the sandbox's default MCP config points at this endpoint, agents can open PRs without holding provider tokens in tool arguments.
