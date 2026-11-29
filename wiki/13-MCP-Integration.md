13-MCP Integration

# MCP Integration

OpenHands can use tools from external [Model Context Protocol](https://modelcontextprotocol.io) (MCP) servers. Agents call these tools exactly like built-in tools. This page covers:

- the configuration model (`openhands/core/config/mcp_config.py`);
- the client layer (`openhands/mcp/`);
- the MCP proxy inside the sandbox (`openhands/runtime/mcp/proxy/`);
- the OpenHands MCP server that the app server exposes itself (`openhands/server/routes/mcp.py`);
- the path an `MCPAction` takes from the LLM to a tool result.

Related pages: [Runtime](9-Runtime.md), [Action Execution Server Plugins and Browser](9.2-Action-Execution-Server-Plugins-and-Browser.md), [Microagents](8.1-Microagents.md), [CodeAct Agent](6.1-CodeAct-Agent.md), [Configuration System](3-Configuration-System.md) and [CLI](15-CLI.md).

## Overview

```mermaid
flowchart LR
    subgraph Host["OpenHands process (server / CLI / headless)"]
        CFG["MCPConfig<br/>sse_servers / shttp_servers / stdio_servers"]
        UTIL["openhands/mcp/utils.py<br/>add_mcp_tools_to_agent()<br/>call_tool_mcp()"]
        CLI_["MCPClient (fastmcp.Client)"]
        AG["Agent.mcp_tools<br/>(ChatCompletionToolParam)"]
        RT["Runtime.get_mcp_config()<br/>Runtime.call_tool_mcp()"]
        OHMCP["OpenHands MCP server<br/>/mcp/mcp (FastMCP)<br/>create_pr / create_mr / create_bitbucket_pr"]
    end
    subgraph Sandbox["Runtime container"]
        AES["action_execution_server<br/>POST /update_mcp_server"]
        PROXY["MCPProxyManager<br/>FastMCP.as_proxy() mounted at /mcp/sse"]
        STDIO["stdio MCP servers<br/>(npx, uvx, ...)"]
    end
    EXT["Remote SSE / SHTTP MCP servers"]

    CFG --> RT
    RT -->|"POST stdio server list"| AES --> PROXY --> STDIO
    UTIL --> CLI_
    CLI_ -->|"SSE"| PROXY
    CLI_ -->|"SSE / SHTTP"| EXT
    CLI_ -->|"SHTTP"| OHMCP
    UTIL -->|"set_mcp_tools()"| AG
    RT --> UTIL
```

OpenHands supports three transports:

| Transport | Config class | Where it runs | Client transport |
|---|---|---|---|
| SSE | `MCPSSEServerConfig` | Remote URL, or the in-sandbox proxy | `fastmcp.client.transports.SSETransport` |
| Streamable HTTP (SHTTP) | `MCPSHTTPServerConfig` | Remote URL, or the OpenHands server's `/mcp/mcp` | `StreamableHttpTransport` |
| stdio | `MCPStdioServerConfig` | A subprocess inside the sandbox (behind the proxy). With the CLI runtime it runs directly on the host. | `StdioTransport` |

MCP is disabled on Windows. Every entry point checks `sys.platform == 'win32'` and then does one of three things: returns an empty list, returns an empty `MCPConfig`, or returns an `ErrorObservation`. The entry points are `create_mcp_clients`, `fetch_mcp_tools_from_config`, `call_tool_mcp`, `add_mcp_tools_to_agent`, `ActionExecutionClient.get_mcp_config`, `CLIRuntime.get_mcp_config` and the action execution server's lifespan and `/update_mcp_server`.

## Configuration model

`openhands/core/config/mcp_config.py` defines Pydantic models that are loaded from the `[mcp]` TOML section by `MCPConfig.from_toml_section`.

### `MCPConfig`

| Field | Type | Notes |
|---|---|---|
| `sse_servers` | `list[MCPSSEServerConfig]` | A bare string is normalized to `{'url': ...}` by `_normalize_servers` |
| `stdio_servers` | `list[MCPStdioServerConfig]` | Added to the MCP router (proxy) inside the runtime container |
| `shttp_servers` | `list[MCPSHTTPServerConfig]` | A bare string is normalized the same way |

`model_config = ConfigDict(extra='forbid')`, so unknown keys are rejected. `validate_servers()` rejects duplicate SSE URLs. `merge(other)` concatenates all three lists. The server session uses it to merge per-user `Settings.mcp_config` into the app config.

### Server entries

| Class | Fields | Validation |
|---|---|---|
| `MCPSSEServerConfig` | `url`, `api_key: str \| None` | `_validate_mcp_url`: the URL must be non-empty and have a scheme and host. The scheme must be `http`, `https`, `ws` or `wss`. |
| `MCPSHTTPServerConfig` | `url`, `api_key: str \| None` | Same URL validation |
| `MCPStdioServerConfig` | `name`, `command`, `args: list[str]`, `env: dict[str,str]` | `name` must match `^[a-zA-Z0-9_-]+$`. `command` must be one executable with no spaces. A string `args` is split with `shlex.split`. A string `env` is parsed as comma-separated `KEY=VALUE` pairs. `__eq__` compares name, command and args (order matters) and env (order does not). |

Example `config.toml`:

```toml
[mcp]
sse_servers = ["https://mcp.example.com/sse"]
shttp_servers = [{ url = "https://mcp.example.com/mcp", api_key = "..." }]
stdio_servers = [
  { name = "fetch", command = "uvx", args = ["mcp-server-fetch"] },
]
```

### Default servers: `OpenHandsMCPConfig`

`OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` returns a tuple:

1. `MCPSHTTPServerConfig(url=f'http://{host}/mcp/mcp')`. This is the OpenHands server's own MCP endpoint. `host` is `OpenHandsConfig.mcp_host`, which defaults to `localhost:{port or 3000}`.
2. A list of stdio servers. `add_search_engine` adds a `tavily` server (`npx -y tavily-mcp@0.2.1`, env `TAVILY_API_KEY`) only when `search_api_key` starts with `tvly-`.

The implementation class can be swapped with the env var `OPENHANDS_MCP_CONFIG_CLS`. The default is `openhands.core.config.mcp_config.OpenHandsMCPConfig`, resolved through `get_impl` into `OpenHandsMCPConfigImpl`. This is an extension point for SaaS deployments; see [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

Other relevant switches:

| Key | Location | Effect |
|---|---|---|
| `enable_mcp` | `AgentConfig` (default `True`) | `AgentSession` and the CLI only call `add_mcp_tools_to_agent` when it is true |
| `mcp_host` | `OpenHandsConfig` | Host used for the default SHTTP server |
| `search_api_key` | `OpenHandsConfig` | Enables the Tavily stdio server |
| `OPENHANDS_MCP_CONFIG_CLS` | env | Overrides `OpenHandsMCPConfig` |

## Client layer: `openhands/mcp/`

| File | Contents |
|---|---|
| `client.py` | `MCPClient`: a Pydantic model that wraps a `fastmcp.Client` and holds `tools` and `tool_map` |
| `tool.py` | `MCPClientTool(mcp.types.Tool)` with `to_param()`, which turns it into the OpenAI function-tool dict |
| `utils.py` | `create_mcp_clients`, `convert_mcp_clients_to_tools`, `fetch_mcp_tools_from_config`, `call_tool_mcp`, `add_mcp_tools_to_agent` |
| `error_collector.py` | `MCPErrorCollector` and the global `mcp_error_collector` |

### `MCPClient`

- `connect_http(server, conversation_id=None, timeout=30.0)` builds a `StreamableHttpTransport` for `MCPSHTTPServerConfig` and an `SSETransport` otherwise. If an `api_key` is set, it sends three headers:
  - `Authorization: Bearer <key>`;
  - `s: <key>`, for the action execution server's MCP router;
  - `X-Session-API-Key: <key>`, for the remote runtime.

  It also sends `X-OpenHands-ServerConversation-ID` when a conversation ID is given.
- `connect_stdio(server, timeout=30.0)` uses `StdioTransport(command, args, env)`.
- `_initialize_and_list_tools()` opens the client (`async with self.client`), calls `list_tools()`, and fills `tools` and `tool_map` with `MCPClientTool` objects.
- `call_tool(tool_name, args)` opens a fresh `async with self.client` context and calls `client.call_tool_mcp(name=..., arguments=...)`. Each tool call therefore opens its own connection, and the client keeps no persistent session.

Connection failures are logged and recorded in `mcp_error_collector` with `server_type` set to `sse`, `shttp` or `stdio`. The exception is then re-raised.

### Utility functions

| Function | Behaviour |
|---|---|
| `create_mcp_clients(sse_servers, shttp_servers, conversation_id=None, stdio_servers=None)` | Connects to every server in turn. A stdio server is skipped (with an error log) when `shutil.which(command)` fails. Only clients that connect successfully are returned. |
| `convert_mcp_clients_to_tools(clients)` | Flattens the tools of every client through `MCPClientTool.to_param()` |
| `fetch_mcp_tools_from_config(mcp_config, conversation_id=None, use_stdio=False)` | Creates clients and converts their tools. Stdio servers are used only when `use_stdio=True`. |
| `call_tool_mcp(mcp_clients, action)` | Finds the first client whose tools include `action.name`, calls it, and wraps `response.model_dump(mode='json')` as JSON in an `MCPObservation`. An `McpError` becomes an `MCPObservation` with `{"isError": true, ...}`. If no client matches, it raises `ValueError`. |
| `add_mcp_tools_to_agent(agent, runtime, memory)` | Collects stdio servers from microagents, calls `runtime.get_mcp_config(extra_stdio_servers)`, fetches the tools (stdio only when the runtime is a `CLIRuntime`), and calls `agent.set_mcp_tools(...)`. Returns the updated `MCPConfig`. |

### Error collector

`MCPErrorCollector` is thread-safe; a `threading.Lock` guards a list of `MCPError(timestamp, server_name, server_type, error_message, exception_details)`. Its methods are:

- `add_error`, `get_errors`, `has_errors`, `clear_errors`, `get_error_count`;
- `enable_collection` and `disable_collection`.

The CLI clears and enables collection before loading tools and disables it afterwards. The `/mcp → View errors` menu shows the result (see [CLI](15-CLI.md)).

## Tool registration in the agent

`Agent.set_mcp_tools(mcp_tools)` in `openhands/controller/agent.py` converts each dict to a `ChatCompletionToolParam`. It skips duplicate names, stores each tool in `self.mcp_tools[name]`, and appends it to `self.tools`. When the `CodeActAgent` parses an LLM response, it passes `mcp_tool_names=list(self.mcp_tools.keys())` to `response_to_actions`. In `openhands/agenthub/codeact_agent/function_calling.py`, a tool call whose name is in that list becomes:

```python
MCPAction(name=tool_call.function.name, arguments=arguments)
```

`MCPAction` is defined in `openhands/events/action/mcp.py`. Its fields are `name`, `arguments`, `thought`, `action = ActionType.MCP` (`'call_tool_mcp'`), `runnable = True` and `security_risk`. The result comes back as an `MCPObservation`. See [Actions and Observations](5.1-Actions-and-Observations.md).

## Startup flow

```mermaid
sequenceDiagram
    participant S as Session / CLI main
    participant AS as AgentSession
    participant U as mcp.utils
    participant M as Memory
    participant R as ActionExecutionClient
    participant AES as action_execution_server
    participant P as MCPProxyManager
    participant A as Agent

    S->>S: config.mcp.merge(settings.mcp_config)
    S->>S: create_default_mcp_server_config(mcp_host)
    S->>S: append SHTTP /mcp/mcp and stdio (tavily)
    AS->>U: add_mcp_tools_to_agent(agent, runtime, memory)
    U->>M: get_microagent_mcp_tools()
    M-->>U: list[MCPConfig] (stdio only)
    U->>R: get_mcp_config(extra_stdio_servers)
    alt new stdio servers
        R->>AES: POST /update_mcp_server [stdio configs]
        AES->>P: update_and_remount(app, servers)
        P->>P: FastMCP.as_proxy(config) and mount /mcp/sse
        AES-->>R: {detail, router_error_log}
    end
    R-->>U: MCPConfig + SSE {runtime_url}/mcp/sse
    U->>U: fetch_mcp_tools_from_config()
    U->>A: set_mcp_tools(tools)
```

In the server, `Session` (`openhands/server/session/session.py`) does two things before the agent session starts:

1. It merges any `settings.mcp_config` into `self.config.mcp`.
2. It appends the default SHTTP server and the default stdio servers.

`AgentSession` calls `add_mcp_tools_to_agent` only if the runtime connected and `agent.config.enable_mcp` is true. `openhands/core/main.py` (headless) and `openhands/cli/main.py` call the same function.

## Runtime side

### `Runtime` contract

`openhands/runtime/base.py` declares two abstract methods: `get_mcp_config(extra_stdio_servers=None) -> MCPConfig` and `async call_tool_mcp(action: MCPAction) -> Observation`. When the runtime's event handler gets an `MCPAction`, it awaits `self.call_tool_mcp(event)` and does not use the sync `run_action` path.

### `ActionExecutionClient` (Docker, remote, local, ...)

`openhands/runtime/impl/action_execution/action_execution_client.py`:

- `get_mcp_config` copies `self.config.mcp` and adds the extra stdio servers. It compares the result with `_last_updated_mcp_stdio_servers` using `MCPStdioServerConfig.__eq__`. If any server is new, it POSTs the sorted union to `{action_execution_server_url}/update_mcp_server` with a 60 s timeout and updates the cache on success.
- Whenever the cache is not empty, it adds `MCPSSEServerConfig(url=<runtime>/mcp/sse, api_key=session_api_key)`, so the in-sandbox proxy appears as one SSE server.
- `call_tool_mcp` calls `get_mcp_config()` again, creates SSE and SHTTP clients for this one call (`create_mcp_clients(sse, shttp, self.sid)`, with no direct stdio), and passes them to `mcp.utils.call_tool_mcp`.

### `CLIRuntime`

`openhands/runtime/impl/cli/cli_runtime.py` has no sandbox, so stdio servers run on the host:

- `get_mcp_config` mutates `self.config.mcp` in place, adding extra stdio servers that are not already present.
- `call_tool_mcp` creates clients for all three transports, including stdio. It returns an `ErrorObservation` when nothing is configured, when no client could be created, or when an exception is raised.

### MCP proxy in the sandbox

`openhands/runtime/mcp/proxy/manager.py` contains `MCPProxyManager`:

| Method | Behaviour |
|---|---|
| `__init__(auth_enabled, api_key, logger_level)` | Starts with `config = {'mcpServers': {}}` and sets the FastMCP logger level |
| `initialize()` | If the config has servers, `self.proxy = FastMCP.as_proxy(self.config, auth_enabled=..., api_key=...)` |
| `mount_to_app(app, allow_origins)` | Wraps `proxy.http_app(path='/sse', transport='sse')` with `close_on_double_start`, a workaround for a duplicate `http.response.start` bug in the MCP SDK (python-sdk #883). Mounts it at `/mcp` and at `/`. |
| `update_and_remount(app, stdio_servers, allow_origins)` | Rebuilds `mcpServers` from `{name: model_dump()}`, discards the old proxy, then initializes and remounts |

The action execution server (`openhands/runtime/action_execution_server.py`) creates the manager in its FastAPI `lifespan`. Auth is on when `SESSION_API_KEY` is set. The server exposes `POST /update_mcp_server`, which accepts a JSON list of stdio configs and returns `router_error_log` when remounting fails. `openhands/runtime/mcp/config.json` is a placeholder (`{"mcpServers": {"default": {}}, "tools": []}`).

## Tool call flow

```mermaid
sequenceDiagram
    participant LLM
    participant CA as CodeActAgent
    participant C as AgentController
    participant ES as EventStream
    participant R as Runtime
    participant U as call_tool_mcp()
    participant MC as MCPClient
    participant SRV as MCP server

    LLM-->>CA: tool_call name=X (X in mcp_tools)
    CA->>C: MCPAction(name, arguments)
    C->>ES: add_event(action)
    ES->>R: on_event(MCPAction)
    R->>R: call_tool_mcp(action)
    R->>U: create_mcp_clients() then call_tool_mcp(clients, action)
    U->>MC: call_tool(name, args)
    MC->>SRV: tools/call
    SRV-->>MC: CallToolResult
    MC-->>U: result
    U-->>R: MCPObservation(content=json)
    R->>ES: add_event(observation)
```

## OpenHands' own MCP server

`openhands/server/routes/mcp.py` defines:

```python
mcp_server = FastMCP('mcp', stateless_http=True, dependencies=get_dependencies(), mask_error_details=True)
```

`openhands/server/app.py` builds `mcp_server.http_app(path='/mcp')`, combines its lifespan with the app lifespan, and mounts it at `/mcp`. The final endpoint is therefore `/mcp/mcp`, which `create_default_mcp_server_config` points at.

| Tool | Provider service | Purpose |
|---|---|---|
| `create_pr` | `GithubServiceImpl` | Opens a GitHub PR (`draft` defaults to `True`; optional `labels`) |
| `create_mr` | `GitLabServiceImpl` | Opens a GitLab MR |
| `create_bitbucket_pr` | `BitBucketServiceImpl` | Opens a Bitbucket PR |

Each tool reads `X-OpenHands-ServerConversation-ID` from the HTTP request and resolves the user's provider tokens through `get_provider_tokens`, `get_access_token` and `get_user_id`. In SaaS mode, `get_conversation_link` appends a "continue refining the PR" link built from `WEB_HOST`. `save_pr_metadata` extracts the PR or MR number from `pull/(\d+)` or `merge_requests/(\d+)` and adds it to `ConversationMetadata.pr_number`. See [Git Provider Integrations](12-Git-Provider-Integrations.md).

## Microagent-provided MCP tools

A repo microagent can declare `mcp_tools` (an `MCPConfig`) in its front matter (`openhands/microagent/types.py`, `MicroagentMetadata.mcp_tools`). The loader (`openhands/microagent/microagent.py`) warns on SSE servers and raises `MicroagentValidationError` when no stdio servers are listed. `Memory.get_microagent_mcp_tools()` returns these configs for all repo microagents, and `add_mcp_tools_to_agent` adds their stdio servers. See [Microagents](8.1-Microagents.md).

## Extension points

- Add MCP servers through `[mcp]` in `config.toml`, through per-user `Settings.mcp_config` (server UI), or through `/mcp` in the CLI.
- Replace the default server set with a subclass of `OpenHandsMCPConfig`, selected by `OPENHANDS_MCP_CONFIG_CLS`.
- Add tools to the built-in server with `@mcp_server.tool()` in `openhands/server/routes/mcp.py`.
- Ship stdio servers with a repository through microagent `mcp_tools`.
- A new runtime must implement `get_mcp_config` and `call_tool_mcp`.

## Key source files

| Path | Role |
|---|---|
| `openhands/core/config/mcp_config.py` | `MCPConfig`, server configs, `OpenHandsMCPConfig`, `OPENHANDS_MCP_CONFIG_CLS` |
| `openhands/mcp/client.py` | `MCPClient` (fastmcp transports, headers) |
| `openhands/mcp/tool.py` | `MCPClientTool.to_param()` |
| `openhands/mcp/utils.py` | Client creation, tool fetch, `call_tool_mcp`, `add_mcp_tools_to_agent` |
| `openhands/mcp/error_collector.py` | `mcp_error_collector` |
| `openhands/runtime/mcp/proxy/manager.py` | `MCPProxyManager` (FastMCP proxy in the sandbox) |
| `openhands/runtime/action_execution_server.py` | Proxy lifespan, `POST /update_mcp_server` |
| `openhands/runtime/impl/action_execution/action_execution_client.py` | `get_mcp_config` and `call_tool_mcp` for sandboxed runtimes |
| `openhands/runtime/impl/cli/cli_runtime.py` | Host-side MCP for the CLI runtime |
| `openhands/server/routes/mcp.py` | Built-in FastMCP server (`create_pr`, `create_mr`, `create_bitbucket_pr`) |
| `openhands/events/action/mcp.py` | `MCPAction` |
| `openhands/agenthub/codeact_agent/function_calling.py` | Maps tool calls to `MCPAction` |
