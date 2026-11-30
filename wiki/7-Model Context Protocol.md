7-Model Context Protocol

# Model Context Protocol (MCP)

OpenHands can extend an agent's tool set with tools exposed by [Model Context Protocol](https://modelcontextprotocol.io) servers. The implementation spans the configuration models in `openhands/core/config/mcp_config.py`, the client side in `openhands/mcp/` (`client.py`, `tool.py`, `utils.py`, `error_collector.py`), the in-sandbox proxy in `openhands/runtime/mcp/proxy/manager.py`, and the OpenHands-provided MCP server in `openhands/server/routes/mcp.py`.

## Transports

`MCPConfig` holds three lists, one per transport:

| Field | Model | Transport class (fastmcp) | Where the client runs |
|-------|-------|---------------------------|-----------------------|
| `sse_servers` | `MCPSSEServerConfig(url, api_key)` | `SSETransport` | Backend process (`MCPClient.connect_http`) |
| `shttp_servers` | `MCPSHTTPServerConfig(url, api_key)` | `StreamableHttpTransport` | Backend process (`MCPClient.connect_http`) |
| `stdio_servers` | `MCPStdioServerConfig(name, command, args, env)` | `StdioTransport` | Inside the sandbox via the MCP proxy, or directly on the host for `CLIRuntime` |

Validation details:

- `_validate_mcp_url` requires a non-empty URL with a scheme and host. `MCPConfig.validate_servers` rejects duplicate SSE URLs.
- `MCPConfig.convert_string_urls` / `_normalize_servers` let `sse_servers` and `shttp_servers` be plain URL strings or dicts.
- `MCPStdioServerConfig` validates `name` (letters, digits, `-`, `_`) and `command` (no spaces), and `parse_args` / `parse_env` accept either lists/dicts or shell-like strings (`"--port 8080"`, `"KEY=VALUE,KEY2=VALUE2"`). `__eq__` compares name, command, args and env so duplicates can be detected.
- `MCPConfig.merge(other)` concatenates all three lists.

For HTTP transports, `MCPClient.connect_http` sends `Authorization: Bearer <api_key>`, `s: <api_key>` (for the action execution server's MCP router) and `X-Session-API-Key: <api_key>` (for the remote runtime), plus `X-OpenHands-ServerConversation-ID` when a conversation id is known.

## Sources of MCP servers

```mermaid
flowchart LR
    TOML["config.toml [mcp]"] --> CFG[OpenHandsConfig.mcp]
    SET["User Settings.mcp_config"] -->|"Session.initialize_agent: merge"| CFG
    DEF["OpenHandsMCPConfig.create_default_mcp_server_config"] -->|"SHTTP http://mcp_host/mcp/mcp"| CFG
    TAV["search_api_key tvly-*"] -->|"stdio tavily-mcp"| CFG
    MA["Repo microagent frontmatter mcp_tools"] -->|"Memory.get_microagent_mcp_tools"| EXTRA[extra stdio servers]
    CFG --> RT["Runtime.get_mcp_config(extra)"]
    EXTRA --> RT
```

1. `[mcp]` in `config.toml`.
2. The user's `Settings.mcp_config` (web UI "MCP" settings), merged in `Session.initialize_agent`.
3. `OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` adds the built-in OpenHands SHTTP server at `http://{config.mcp_host}/mcp/mcp`, and `add_search_engine` adds `MCPStdioServerConfig(name='tavily', command='npx', args=['-y', 'tavily-mcp@0.2.1'])` when `search_api_key` starts with `tvly-`. The implementation class can be replaced with the `OPENHANDS_MCP_CONFIG_CLS` environment variable (`OpenHandsMCPConfigImpl = get_impl(...)`); the enterprise server uses this to inject its own servers.
4. Always-active repository microagents may declare `mcp_tools` in their frontmatter (`MicroagentMetadata.mcp_tools: MCPConfig`); only stdio servers are honored (SSE entries log a warning).

## Tool discovery: `add_mcp_tools_to_agent`

`openhands/mcp/utils.py::add_mcp_tools_to_agent(agent, runtime, memory)` is called by `run_controller` (headless) and `AgentSession` (server) after the runtime is connected:

1. Collect microagent stdio servers from `memory.get_microagent_mcp_tools()`.
2. Call `runtime.get_mcp_config(extra_stdio_servers)`. In `ActionExecutionClient.get_mcp_config` new stdio servers (compared with `_last_updated_mcp_stdio_servers`) are POSTed to the sandbox endpoint `/update_mcp_server`; if any stdio servers exist, the sandbox itself is appended as an SSE server at `<action_execution_server_url>/mcp/sse` with the session API key.
3. `fetch_mcp_tools_from_config(config, use_stdio=isinstance(runtime, CLIRuntime))` creates `MCPClient`s with `create_mcp_clients`, lists their tools, and converts them with `convert_mcp_clients_to_tools` into OpenAI-style `ChatCompletionToolParam` dicts (`MCPClientTool.to_param`). Stdio commands that are not on `PATH` (`shutil.which`) are skipped.
4. `agent.set_mcp_tools(mcp_tools)` registers them, so `CodeActAgent` exposes them to the LLM next to its built-in tools.

On Windows (`sys.platform == 'win32'`) MCP is disabled throughout and an empty tool list is used.

## Tool execution

```mermaid
sequenceDiagram
    participant LLM
    participant Agent as CodeActAgent
    participant ES as EventStream
    participant RT as Runtime / ActionExecutionClient
    participant MCP as MCP server
    LLM->>Agent: tool_call(name not built-in)
    Agent->>ES: MCPAction(name, arguments)
    ES->>RT: on_event -> _handle_action
    RT->>RT: call_tool_mcp(action)
    RT->>MCP: create_mcp_clients + MCPClient.call_tool
    MCP-->>RT: CallToolResult
    RT->>ES: MCPObservation(content=json, name, arguments)
```

`function_calling.response_to_actions` in `CodeActAgent` turns an unknown tool name that matches an MCP tool into an `MCPAction` (`openhands/events/action/mcp.py`). `Runtime._handle_action` routes `MCPAction` to `await self.call_tool_mcp(event)`. `openhands/mcp/utils.py::call_tool_mcp` picks the client whose tool list contains `action.name`, calls it, and returns `MCPObservation` with the JSON-dumped result. An `McpError` becomes an `MCPObservation` whose content is `{"isError": true, "error": ...}` rather than an exception.

## In-sandbox MCP proxy

Stdio servers are executed inside the sandbox so that they share the workspace and are isolated from the host. The action execution server (`openhands/runtime/action_execution_server.py`) creates an `MCPProxyManager` during its lifespan:

- `MCPProxyManager.initialize()` builds `FastMCP.as_proxy({'mcpServers': {...}}, auth_enabled, api_key)`.
- `mount_to_app(app, allowed_origins)` mounts the proxy's SSE app at `/mcp` (so the endpoint is `/mcp/sse`).
- `update_and_remount(app, stdio_servers, allowed_origins)` replaces the configured servers and remounts; it is called by `POST /update_mcp_server`, which returns `router_error_log` for servers that failed to start.
- `openhands/runtime/mcp/config.json` is the empty default proxy configuration.

## OpenHands built-in MCP server

`openhands/server/routes/mcp.py` defines `mcp_server = FastMCP(...)`, mounted by the web app (`openhands/server/app.py`) at `/mcp`. It exposes tools that use the user's stored Git provider tokens instead of giving them to the sandbox:

| Tool | Provider |
|------|----------|
| `create_pr` | GitHub (`GithubServiceImpl.create_pr`) |
| `create_mr` | GitLab (`GitLabServiceImpl.create_mr`) |
| `create_bitbucket_pr` | Bitbucket (`BitBucketServiceImpl.create_pr`) |

Each tool reads the conversation id from the `X-OpenHands-ServerConversation-ID` header, appends a link to the conversation (`get_conversation_link`) to the PR body, and `save_pr_metadata` records the PR/MR number on the conversation's metadata so the UI can show it.

## Error reporting

`openhands/mcp/error_collector.py` keeps a global `mcp_error_collector` (`MCPErrorCollector` of `MCPError(timestamp, server_name, server_type, error_message, exception_details)`). Connection and conversion failures are recorded there so the CLI can display MCP startup errors (`/mcp` command) without failing the conversation.
