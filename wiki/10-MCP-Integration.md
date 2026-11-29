10-MCP Integration
# MCP Integration

OpenHands supports the **Model Context Protocol (MCP)**, so agents can use tools exposed by external MCP servers. It acts as an MCP **client**, through `openhands/mcp/` and the runtime's MCP proxy, and as an MCP **server** that provides Git PR tools (`openhands/server/routes/mcp.py`).

## Server types

`openhands/core/config/mcp_config.py`:

| Config | Transport | Fields |
|--------|-----------|--------|
| `MCPSSEServerConfig` | Server-Sent Events | `url`, `api_key` |
| `MCPSHTTPServerConfig` | Streamable HTTP | `url`, `api_key` |
| `MCPStdioServerConfig` | Child process over stdio | `name`, `command`, `args`, `env` |
| `MCPConfig` | Container | `sse_servers`, `stdio_servers`, `shttp_servers`, `merge(other)` |

Sources of MCP servers for a conversation:
1. `[mcp]` in `config.toml`.
2. The user's `Settings.mcp_config` (GUI "MCP" settings page), merged in `WebSession.initialize_agent`.
3. A per-conversation `mcp_config` in `POST /api/conversations`.
4. **Default servers** from `OpenHandsMCPConfigImpl.create_default_mcp_server_config(host, config, user_id)`:
   * the OpenHands server's own SHTTP endpoint `http://{mcp_host}/mcp/mcp`;
   * a **Tavily** search stdio server (`npx -y tavily-mcp@0.2.1`) when `search_api_key` starts with `tvly-`.
5. `mcp_tools` declared by **repo microagents** (stdio only).

## Tool discovery and execution

```mermaid
sequenceDiagram
    participant AS as AgentSession / run_controller
    participant U as mcp.utils
    participant RT as ActionExecutionClient
    participant SB as Sandbox MCP proxy
    participant EXT as External MCP servers
    participant A as Agent

    AS->>U: add_mcp_tools_to_agent(agent, runtime, memory)
    U->>U: collect microagent stdio servers
    U->>RT: get_mcp_config(extra_stdio_servers)
    RT->>SB: POST /update_mcp_server [stdio servers]
    SB->>SB: (re)start stdio servers behind FastMCP proxy
    RT-->>U: MCPConfig (+ SSE server {sandbox}/mcp/sse)
    U->>EXT: fetch_mcp_tools_from_config → MCPClient.list_tools
    U->>SB: list_tools via /mcp/sse
    U->>A: agent.set_mcp_tools(tool schemas)

    Note over A: later, during a step
    A->>RT: MCPAction(name, arguments) via EventStream
    RT->>U: call_tool_mcp(clients, action)
    U->>EXT: client.call_tool(name, args)
    U-->>RT: MCPObservation(content=JSON result)
```

Key points:
* **Stdio servers run inside the sandbox**, not on the backend host. The runtime forwards them to the action execution server's `MCPProxyManager` (`runtime/mcp/proxy/manager.py`, built on FastMCP), which exposes them all as one SSE endpoint at `/mcp/sse`, secured by the session API key. Untrusted MCP commands therefore get the same isolation as agent commands.
* Exception: with `CLIRuntime`, stdio servers run locally (`use_stdio=True`).
* SSE and SHTTP servers are contacted straight from the backend.
* `MCPClient` (`mcp/client.py`) wraps the `fastmcp` client with `connect_http` (SSE or SHTTP, `Authorization: Bearer` / `X-Session-API-Key` headers) and `connect_stdio`, and caches the tool list as `MCPClientTool`s.
* `convert_mcp_clients_to_tools` produces OpenAI function schemas. `CodeActAgent.response_to_actions` maps any matching tool name to `MCPAction`.
* `call_tool_mcp` finds the client that owns the tool, calls it, and returns `MCPObservation` (JSON of the `CallToolResult`), or `ErrorObservation` on `McpError`.
* `MCPErrorCollector` (`mcp/error_collector.py`) collects connection errors so the CLI can show them (`/mcp` command).
* MCP is disabled on Windows.

## OpenHands as an MCP server

`openhands/server/routes/mcp.py` defines a `FastMCP` server mounted at `/mcp` (`app.py` → `mcp_server.http_app(path='/mcp')`). Tools:

| Tool | Action |
|------|--------|
| `create_pr` | Open a GitHub pull request with the user's token |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

Each tool resolves the user's provider tokens from the request (through `UserAuth`), calls the matching Git service, and, in SaaS mode, appends a "continue refining the PR" link to the body. `save_pr_metadata` records the PR or MR number in the conversation's `ConversationMetadata.pr_number`. Because the default config adds this server to every conversation, agents can open PRs without seeing raw tokens.

## Configuration example

```toml
[mcp]
sse_servers = [{ url = "https://mcp.example.com/sse", api_key = "..." }]
shttp_servers = [{ url = "https://mcp.example.com/mcp" }]
stdio_servers = [
  { name = "fetch", command = "uvx", args = ["mcp-server-fetch"] },
]
```

To replace the default MCP server set (for example in SaaS), set `OPENHANDS_MCP_CONFIG_CLS` to a subclass of `OpenHandsMCPConfig`.
