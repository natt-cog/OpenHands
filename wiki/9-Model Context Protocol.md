9-Model Context Protocol
# Model Context Protocol

OpenHands is both an **MCP client** (agents can call tools from external MCP servers) and an **MCP server** (the app server exposes Git hosting tools such as PR creation over MCP).

Sources: `openhands/mcp/`, `openhands/core/config/mcp_config.py`, `openhands/runtime/mcp/proxy/`, `openhands/server/routes/mcp.py`.

## Configuration

```python
class MCPConfig(BaseModel):
    sse_servers: list[MCPSSEServerConfig]      # url, api_key
    stdio_servers: list[MCPStdioServerConfig]  # name, command, args, env
    shttp_servers: list[MCPSHTTPServerConfig]  # url, api_key (streamable HTTP)
```

Sources of MCP servers, merged per conversation:

| Source | Where |
|---|---|
| `[mcp]` section in `config.toml` | `MCPConfig.from_toml_section`, loaded by `core/config/utils.py` |
| User settings (UI) | `Settings.mcp_config`, passed as `mcp_config` when a conversation starts |
| Default OpenHands server | `OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` returns an SHTTP server at `http://<host>/mcp/mcp` plus stdio servers |
| Search engine | `OpenHandsMCPConfig.add_search_engine` adds the `tavily-mcp` stdio server when `search_api_key` starts with `tvly-` |
| Microagents | `mcp_tools` in microagent frontmatter (stdio servers only), via `Memory.get_microagent_mcp_tools()` |

The `OpenHandsMCPConfig` implementation can be replaced with the `OPENHANDS_MCP_CONFIG_CLS` environment variable (loaded with `get_impl`). URLs are validated by `_validate_mcp_url`.

## Client architecture

```mermaid
flowchart LR
    subgraph Backend
        A["Agent (tools list)"]
        R["Runtime.call_tool_mcp"]
        C["MCPClient (fastmcp Client)"]
    end
    subgraph Sandbox
        P["MCPProxyManager (FastMCP proxy) at /mcp/sse"]
        S1["stdio MCP server 1"]
        S2["stdio MCP server 2"]
    end
    X["Remote SSE or SHTTP MCP servers"]
    A -- "MCPAction" --> R
    R --> C
    C -- SSE --> P
    P --> S1
    P --> S2
    C -- SSE or SHTTP --> X
```

Stdio servers are not run in the backend process. For sandboxed runtimes, `ActionExecutionClient.get_mcp_config(extra_stdio_servers)` posts the full list of stdio servers to the sandbox's `POST /update_mcp_server`; `MCPProxyManager` (FastMCP proxy) starts them inside the sandbox and remounts itself at `/mcp/sse`. The client then sees the sandbox as one more SSE server: `<action_execution_server_url>/mcp/sse`. Only `CLIRuntime` connects to stdio servers directly (`use_stdio=True`).

| Component | Role |
|---|---|
| `MCPClient` (`mcp/client.py`) | Wraps a `fastmcp.Client`; `connect_http` (SSE or SHTTP, bearer and `X-Session-API-Key` headers), `connect_stdio`, `call_tool`; keeps `tools` and `tool_map` |
| `MCPClientTool` (`mcp/tool.py`) | Tool definition with `to_param()` producing an OpenAI function tool |
| `create_mcp_clients(...)` | Connects to every server; failures are recorded in `mcp_error_collector` and skipped |
| `fetch_mcp_tools_from_config(config, conversation_id, use_stdio)` | Connects, lists tools, converts them with `convert_mcp_clients_to_tools` and disconnects |
| `call_tool_mcp(clients, action)` | Finds the client exposing `action.name`, calls it and returns `MCPObservation` with JSON content; `McpError` becomes an error payload |
| `add_mcp_tools_to_agent(agent, runtime, memory)` | Merges microagent stdio servers, calls `runtime.get_mcp_config`, fetches tools and calls `agent.set_mcp_tools` |

MCP is disabled on Windows (`sys.platform == 'win32'`) and when `AgentConfig.enable_mcp` is false.

## Tool call flow

```mermaid
sequenceDiagram
    participant AS as AgentSession or run_controller
    participant RT as Runtime
    participant AG as Agent
    participant LLM
    AS->>RT: get_mcp_config(microagent stdio servers)
    AS->>AG: set_mcp_tools(fetch_mcp_tools_from_config(...))
    AG->>LLM: completion(tools = built-in + MCP tools)
    LLM-->>AG: tool_call name not in built-in tools
    AG-->>RT: MCPAction(name, arguments) via EventStream
    RT->>RT: Runtime.call_tool_mcp: create_mcp_clients, call_tool_mcp
    RT-->>AG: MCPObservation(content = JSON result)
```

`function_calling.py` maps any tool name that is not a built-in tool but is in the agent's MCP tool list to `MCPAction`. `ReadOnlyAgent.set_mcp_tools` ignores MCP tools.

## OpenHands as an MCP server

`openhands/server/routes/mcp.py` defines `mcp_server = FastMCP('mcp', stateless_http=True, ...)`, mounted by `server/app.py` at `/mcp` (streamable HTTP endpoint `/mcp/mcp`). Tools:

| Tool | Purpose |
|---|---|
| `create_pr` | Open a GitHub pull request with the user's provider token |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

Each tool appends a link to the conversation (`WEB_HOST`) and stores PR metadata on the conversation (`save_pr_metadata`). Because the default MCP config points agents at this server, agents can create PRs without holding Git credentials in the sandbox.
