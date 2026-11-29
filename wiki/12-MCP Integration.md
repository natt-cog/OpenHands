12-MCP Integration
# MCP Integration

Packages: `openhands/mcp/` (client side), `openhands/runtime/mcp/proxy/` (in-sandbox proxy), `openhands/server/routes/mcp.py` (OpenHands' own MCP server), `openhands/core/config/mcp_config.py` (configuration).

The **Model Context Protocol (MCP)** lets agents use tools provided by external servers. OpenHands discovers MCP tools when a session starts, exposes them to the LLM as function-calling tools, and executes the resulting `MCPAction`s.

## Server types

`MCPConfig` holds three lists:

| Type | Config class | Transport | Where it runs |
|------|-------------|-----------|---------------|
| `sse_servers` | `MCPSSEServerConfig(url, api_key)` | Server-Sent Events | Remote HTTP server |
| `shttp_servers` | `MCPSHTTPServerConfig(url, api_key)` | Streamable HTTP | Remote HTTP server (for example OpenHands' own `/mcp/mcp`) |
| `stdio_servers` | `MCPStdioServerConfig(name, command, args, env)` | stdio subprocess | **Inside the sandbox**, behind the MCP proxy (or directly in-process for `CLIRuntime`) |

Sources of MCP configuration:
1. `[mcp]` in `config.toml` (plus the CLI's `/mcp add` command, which writes to `~/.openhands/config.toml`).
2. The user's `Settings.mcp_config` from the web UI (merged in `WebSession.initialize_agent`).
3. **Default servers** from `OpenHandsMCPConfigImpl.create_default_mcp_server_config(host, config, user_id)`:
   - SHTTP `http://{mcp_host}/mcp/mcp`: OpenHands' PR tools;
   - stdio `tavily` (`npx -y tavily-mcp@0.2.1`) when `search_api_key` starts with `tvly-`.
4. **Repo microagents** whose front matter has `mcp_tools` (stdio only).

## Tool discovery

```mermaid
sequenceDiagram
    participant AS as AgentSession / run_controller
    participant U as mcp.utils.add_mcp_tools_to_agent
    participant MEM as Memory
    participant RT as Runtime (ActionExecutionClient)
    participant SB as Sandbox /update_mcp_server
    participant C as MCPClient(s)
    participant AG as Agent
    AS->>U: add_mcp_tools_to_agent(agent, runtime, memory)
    U->>MEM: get_microagent_mcp_tools() (stdio servers)
    U->>RT: get_mcp_config(extra_stdio_servers)
    RT->>SB: POST /update_mcp_server [stdio configs] (only when new)
    SB-->>RT: ok (router_error_log on partial failure)
    RT-->>U: MCPConfig + SSE server {runtime_url}/mcp/sse
    U->>C: fetch_mcp_tools_from_config(config, use_stdio = runtime is CLIRuntime)
    C-->>U: tool schemas
    U->>AG: agent.set_mcp_tools(tools)
```

The tools must be added **before** the controller is created, so that they appear in the `SystemMessageAction`. MCP is disabled on Windows.

## Execution

```mermaid
flowchart LR
    LLM["LLM tool call (name in agent.mcp_tools)"] --> A["MCPAction(name, arguments)"]
    A --> RT["Runtime._handle_action -> call_tool_mcp"]
    RT --> CL["create_mcp_clients(sse + shttp, sid)"]
    CL --> F["find client with matching tool"]
    F --> CALL["client.call_tool(name, args)"]
    CALL --> O["MCPObservation(content=JSON result)"]
```

- `ActionExecutionClient.call_tool_mcp` creates clients for the SSE and SHTTP servers. This includes the sandbox's own MCP proxy at `/mcp/sse`, which fronts all stdio servers.
- `CLIRuntime.call_tool_mcp` connects to stdio servers directly.
- `mcp/error_collector.py` collects connection errors so the CLI can show them (`/mcp` → errors).

## In-sandbox proxy

`runtime/mcp/proxy/manager.py:MCPProxyManager` wraps a FastMCP proxy:
- `initialize()` creates the proxy from the current stdio server config;
- `mount_to_app(app, allowed_origins)` mounts it under `/mcp` on the action execution server, protected by the session API key;
- `update_and_remount(app, stdio_servers, allowed_origins)` is called by `/update_mcp_server` to apply a new server list.

## OpenHands' own MCP server

`server/routes/mcp.py` defines `mcp_server = FastMCP(...)`, mounted at `/mcp` in `server/app.py`. Its tools are:

| Tool | Purpose |
|------|---------|
| `create_pr` | Open a GitHub PR with the user's provider token. Appends a link back to the conversation and records the PR number in `ConversationMetadata` |
| `create_mr` | Open a GitLab merge request |
| `create_bitbucket_pr` | Open a Bitbucket pull request |

The `github`, `gitlab`, and `bitbucket` microagents tell the agent to use these tools when opening PRs.

## Extension

- Add MCP servers through configuration. No code changes are needed.
- Replace the default server set by subclassing `OpenHandsMCPConfig` and setting `OPENHANDS_MCP_CONFIG_CLS`. The enterprise server does this to inject SaaS-specific servers.
