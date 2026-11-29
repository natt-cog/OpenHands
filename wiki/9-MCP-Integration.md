9-MCP Integration

# MCP Integration

OpenHands uses the [Model Context Protocol](https://modelcontextprotocol.io) (MCP) in two directions:

1. **As an MCP client.** External or sandboxed MCP servers expose tools. OpenHands lists them, adds them to the agent's tool list as function-calling tools, and runs calls as `MCPAction` → `MCPObservation`.
2. **As an MCP server.** The OpenHands app server exposes its own MCP endpoint at `/mcp` with tools such as `create_pr`, `create_mr`, and `create_bitbucket_pr`. Agents reach it through the same client path.

Inside the sandbox, the action execution server runs a **FastMCP proxy** that hosts stdio-based MCP servers. They then become reachable from the host over SSE.

## Key files

| File | Main symbols | Role |
|---|---|---|
| `openhands/core/config/mcp_config.py` | `MCPConfig`, `MCPSSEServerConfig`, `MCPSHTTPServerConfig`, `MCPStdioServerConfig`, `OpenHandsMCPConfig`, `OpenHandsMCPConfigImpl` | Configuration models and the default server config factory |
| `openhands/mcp/client.py` | `MCPClient` | Wrapper over `fastmcp.Client` for SSE, streamable HTTP, and stdio transports |
| `openhands/mcp/tool.py` | `MCPClientTool` | `mcp.types.Tool` subclass with `to_param()` that returns the OpenAI function-tool format |
| `openhands/mcp/utils.py` | `create_mcp_clients`, `convert_mcp_clients_to_tools`, `fetch_mcp_tools_from_config`, `call_tool_mcp`, `add_mcp_tools_to_agent` | Orchestration helpers |
| `openhands/mcp/error_collector.py` | `MCPErrorCollector`, `MCPError`, `mcp_error_collector` | Thread-safe global collector of connection errors at startup (shown by the CLI) |
| `openhands/runtime/mcp/proxy/manager.py` | `MCPProxyManager` | FastMCP proxy mounted into the action execution server |
| `openhands/runtime/mcp/config.json` | n/a | Placeholder MCP config (`{"mcpServers": {"default": {}}, "tools": []}`) |
| `openhands/runtime/action_execution_server.py` | `/update_mcp_server` endpoint, `mcp_proxy_manager` global | In-sandbox proxy lifecycle |
| `openhands/runtime/impl/action_execution/action_execution_client.py` | `get_mcp_config`, `call_tool_mcp` | Host side for sandboxed runtimes |
| `openhands/runtime/impl/cli/cli_runtime.py` | `get_mcp_config`, `call_tool_mcp` | Local CLI runtime variant (runs stdio servers directly) |
| `openhands/server/routes/mcp.py` | `mcp_server` (FastMCP), `create_pr`, `create_mr`, `create_bitbucket_pr` | OpenHands' own MCP server |
| `openhands/events/action/mcp.py` | `MCPAction` | `name`, `arguments`, `thought`, `security_risk`. `runnable = True` |
| `openhands/events/observation/mcp.py` | `MCPObservation` | `content` (JSON of `CallToolResult`), `name`, `arguments` |
| `openhands/controller/agent.py` | `Agent.mcp_tools`, `Agent.set_mcp_tools` | Where MCP tools are attached to an agent |
| `enterprise/server/mcp/mcp_config.py` | `SaaSOpenHandsMCPConfig` | SaaS override of the default server config (per-user MCP API key) |

## Configuration

### Models

| Class | Fields | Validation |
|---|---|---|
| `MCPSSEServerConfig` | `url`, `api_key` | `_validate_mcp_url`: scheme must be http/https/ws/wss and there must be a host |
| `MCPSHTTPServerConfig` | `url`, `api_key` | Same URL validation |
| `MCPStdioServerConfig` | `name`, `command`, `args`, `env` | `name` may only contain `[a-zA-Z0-9_-]`. `command` must be one executable with no spaces. `args` may be a string split with `shlex`. `env` may be a `"K=V,K2=V2"` string. `__eq__` compares name, command, args (order matters), and env (order does not matter) |
| `MCPConfig` | `sse_servers`, `stdio_servers`, `shttp_servers` | `extra='forbid'`. Plain string URLs are converted to server objects. `validate_servers()` rejects duplicate SSE URLs. `merge(other)` concatenates the lists |

`OpenHandsConfig` (`openhands/core/config/openhands_config.py`) has `mcp: MCPConfig` and `mcp_host` (default `localhost:{port or 3000}`). `AgentConfig.enable_mcp` (default `True`) turns the whole feature on or off for an agent. User `Settings.mcp_config` (`openhands/storage/data_models/settings.py`) stores servers configured in the UI. `Settings.merge_with_config_settings` combines them with `config.toml`, with the toml entries first.

### TOML

`MCPConfig.from_toml_section` parses `[mcp]`:

```toml
[mcp]
sse_servers = ["http://localhost:8080/sse", {url = "https://x/sse", api_key = "..."}]
shttp_servers = [{url = "https://example.com/mcp", api_key = "..."}]
stdio_servers = [
  {name = "fetch", command = "uvx", args = ["mcp-server-fetch"]},
]
```

### Default OpenHands MCP server

`OpenHandsMCPConfig.create_default_mcp_server_config(host, config, user_id)` returns:

- an `MCPSHTTPServerConfig(url=f'http://{host}/mcp/mcp')` that points at the app's own MCP server, and
- a list of stdio servers. It contains Tavily search (`npx -y tavily-mcp@0.2.1`) if `config.search_api_key` starts with `tvly-` (`add_search_engine`).

The class is pluggable through the env var `OPENHANDS_MCP_CONFIG_CLS`, resolved with `get_impl` into `OpenHandsMCPConfigImpl`. The enterprise `SaaSOpenHandsMCPConfig` returns `https://{host}/mcp/mcp` with a per-user key from `ApiKeyStore`, and no stdio servers.

Where it is applied:

- **Web session** (`Session.initialize_agent`, `openhands/server/session/session.py`): merges `settings.mcp_config` into `config.mcp`, then appends the default SHTTP server and its stdio servers.
- **Headless** (`run_controller`, `openhands/core/main.py`): if `agent.config.enable_mcp`, adds only the default stdio servers to `runtime.config.mcp.stdio_servers`.

## How tools are added to an agent

`add_mcp_tools_to_agent(agent, runtime, memory)` (`openhands/mcp/utils.py`) is called after the runtime is connected and **before** the controller is created, so the MCP tools are part of the system message:

- `AgentSession.start` → `openhands/server/session/agent_session.py` (`if self.runtime and runtime_connected and agent.config.enable_mcp`)
- `run_controller` → `openhands/core/main.py`
- CLI → `openhands/cli/main.py`

```mermaid
sequenceDiagram
    participant S as Session setup
    participant U as add_mcp_tools_to_agent
    participant M as Memory
    participant R as Runtime
    participant AES as Action Execution Server
    participant F as fetch_mcp_tools_from_config
    participant AG as Agent

    S->>U: (agent, runtime, memory)
    U->>M: get_microagent_mcp_tools()
    M-->>U: MCPConfig list from repo microagents
    U->>R: get_mcp_config(extra_stdio_servers)
    R->>AES: POST /update_mcp_server (new stdio servers)
    AES->>AES: MCPProxyManager.update_and_remount
    R-->>U: MCPConfig with sse_servers + proxy at /mcp/sse
    U->>F: fetch_mcp_tools_from_config(config, use_stdio = CLIRuntime?)
    F->>F: create_mcp_clients, then list_tools
    F-->>U: list of tool dicts
    U->>AG: set_mcp_tools(tools)
```

Step details:

1. **Microagent tools.** `memory.get_microagent_mcp_tools()` returns `mcp_tools` from every repo microagent. Their `stdio_servers` are collected without duplicates. SSE servers from microagents only produce a warning. See [Microagents](7.3-Microagents.md).
2. **Runtime MCP config.** `runtime.get_mcp_config(extra_stdio_servers)`:
   - `ActionExecutionClient.get_mcp_config` copies `self.config.mcp` and adds the extra stdio servers. It compares the result with `_last_updated_mcp_stdio_servers`. If there are new servers, it POSTs the sorted union to `{action_execution_server_url}/update_mcp_server`. Whenever stdio servers are tracked, it appends an `MCPSSEServerConfig(url=<action server>/mcp/sse, api_key=session_api_key)` so the in-sandbox proxy is reachable. Stdio servers therefore run **inside the sandbox**, not on the host.
   - `CLIRuntime.get_mcp_config` changes `self.config.mcp.stdio_servers` in place and returns it. Stdio servers run **locally** as subprocesses.
3. **Tool discovery.** `fetch_mcp_tools_from_config(mcp_config, conversation_id, use_stdio)` calls `create_mcp_clients(sse, shttp, conversation_id, stdio if use_stdio else [])`, then `convert_mcp_clients_to_tools`, which calls `MCPClientTool.to_param()` for each tool. `use_stdio` is `True` only for `CLIRuntime`.
4. **Attach.** `Agent.set_mcp_tools(tools)` wraps each dict as `ChatCompletionToolParam`, skips names already in `self.mcp_tools`, and appends the rest to `self.tools`.

On Windows (`sys.platform == 'win32'`), every MCP helper returns early: no clients, no tools, and `ErrorObservation` for calls.

### `create_mcp_clients`

For each server:

- **stdio**: skipped with an error log if `shutil.which(command)` fails. Otherwise `MCPClient.connect_stdio(server)` creates a `fastmcp.client.transports.StdioTransport(command, args, env)`.
- **SHTTP**: `MCPClient.connect_http` with `StreamableHttpTransport`.
- **SSE**: `MCPClient.connect_http` with `SSETransport`.

HTTP connections send `Authorization: Bearer <api_key>`, `s: <api_key>` (for the action execution server's router), and `X-Session-API-Key` (for the remote runtime) when an `api_key` is set. They also send `X-OpenHands-ServerConversation-ID` when a conversation id is given. Each client opens its session briefly in `_initialize_and_list_tools` (`async with self.client: list_tools()`), fills `tools` and `tool_map`, and closes it. Failed connections are logged, recorded in `mcp_error_collector`, and skipped. The client is not added.

## Executing an MCP tool call

```mermaid
sequenceDiagram
    participant L as LLM
    participant FC as function_calling.response_to_actions
    participant C as AgentController
    participant ES as EventStream
    participant R as Runtime
    participant U as mcp.utils.call_tool_mcp
    participant S as MCP server

    L-->>FC: tool_call name=X (X in mcp_tool_names)
    FC-->>C: MCPAction(name=X, arguments)
    C->>ES: add MCPAction
    ES->>R: on_event, then _handle_action
    R->>R: call_tool_mcp(action)
    R->>U: create_mcp_clients(...) then call_tool_mcp(clients, action)
    U->>S: client.call_tool_mcp(name, args)
    S-->>U: CallToolResult
    U-->>R: MCPObservation(content=json)
    R->>ES: add observation (with tool_call_metadata)
```

- `CodeActAgent.response_to_actions` passes `mcp_tool_names=list(self.mcp_tools.keys())`. `openhands/agenthub/codeact_agent/function_calling.py` maps any tool call whose name is in that list to `MCPAction(name, arguments)`. Unknown names raise `FunctionCallNotExistsError`. See [CodeAct Agent](5.1-CodeAct-Agent.md).
- `Runtime._handle_action` (`openhands/runtime/base.py`) routes `MCPAction` to the async `call_tool_mcp`. All other actions go to `run_action`.
- `ActionExecutionClient.call_tool_mcp` calls `get_mcp_config()` again and creates fresh clients for SSE and SHTTP servers only. Stdio servers are reached through the proxy's SSE entry. `CLIRuntime.call_tool_mcp` also passes stdio servers. If no servers or clients exist, it returns an `ErrorObservation`.
- `openhands.mcp.utils.call_tool_mcp` finds the first client whose `tools` contains `action.name`. It raises `ValueError` if there are no clients or none matches. It calls the tool and returns `MCPObservation(content=json.dumps(result.model_dump(mode='json')), name, arguments)`. An `McpError` is turned into an `MCPObservation` with `{"isError": true, "error": ..., "content": []}`.
- `ConversationMemory` renders `MCPObservation` as truncated text and pairs it with its tool call (see [Conversation Memory](7.1-Conversation-Memory.md)).

Clients are short-lived. A new connection is opened for each tool call. No session is kept across calls.

## In-sandbox MCP proxy

`MCPProxyManager` (`openhands/runtime/mcp/proxy/manager.py`) runs in the action execution server lifespan (`openhands/runtime/action_execution_server.py`):

- Created with `auth_enabled=bool(SESSION_API_KEY)` and `api_key=SESSION_API_KEY`. `initialize()` does nothing while `config['mcpServers']` is empty.
- `mount_to_app(app)` builds `self.proxy.http_app(path='/sse', transport='sse')`, wraps it with `close_on_double_start` (a workaround for MCP python-sdk issue #883), and mounts it at `/mcp` and `/`.
- `update_and_remount(app, stdio_servers)` sets `config['mcpServers'] = {name: server.model_dump()}`, rebuilds the proxy with `FastMCP.as_proxy(config, auth_enabled, api_key)`, and mounts it again.
- `POST /update_mcp_server` accepts a JSON list of `MCPStdioServerConfig` dicts and calls `update_and_remount(app, tools, ['*'])`. It returns 500 if the manager is missing and does nothing on Windows.

```mermaid
flowchart LR
    subgraph Host["Host / App server"]
        AG["Agent tools"]
        CL["MCPClient (SSE)"]
    end
    subgraph Sandbox["Runtime container"]
        AES["Action Execution Server"]
        PX["FastMCP proxy at /mcp/sse"]
        S1["stdio server: fetch"]
        S2["stdio server: tavily"]
    end
    EXT["External SSE/SHTTP servers"]
    OH["OpenHands app /mcp/mcp"]
    CL -->|"SSE + session key"| PX
    AES --- PX
    PX --> S1
    PX --> S2
    AG -.-> CL
    CL --> EXT
    CL --> OH
```

## OpenHands' own MCP server

`openhands/server/routes/mcp.py` defines `mcp_server = FastMCP('mcp', stateless_http=True, dependencies=get_dependencies(), mask_error_details=True)`. `openhands/server/app.py` mounts it with `mcp_server.http_app(path='/mcp')` under `Mount('/mcp', ...)`, so the full URL is `/mcp/mcp`. The app lifespan is combined with the MCP app lifespan.

| Tool | Provider | Notes |
|---|---|---|
| `create_pr(repo_name, source_branch, target_branch, title, body, draft=True, labels=None)` | GitHub (`GithubServiceImpl`) | |
| `create_mr(id, source_branch, target_branch, title, description, labels)` | GitLab (`GitLabServiceImpl`) | |
| `create_bitbucket_pr(repo_name, source_branch, target_branch, title, description)` | Bitbucket (`BitBucketServiceImpl`) | |

Each tool:

- reads the HTTP request with `get_http_request()`,
- gets the provider tokens, access token, and user id from the request through `openhands.server.user_auth`,
- reads the conversation id from the `X-OpenHands-ServerConversation-ID` header,
- in SaaS mode, appends a "continue refining the PR" link to the body (`get_conversation_link`),
- calls the provider's create-PR API,
- calls `save_pr_metadata`, which parses `pull/N` or `merge_requests/N` from the result and appends it to `ConversationMetadata.pr_number`.

Errors are raised as `ToolError`. See [Git Provider Integrations](13-Git-Provider-Integrations.md).

## Error collection

`mcp_error_collector` is a module-level `MCPErrorCollector`. `MCPClient` and the helpers in `utils.py` call `add_error(server_name, server_type, error_message, exception_details)`. The CLI (`openhands/cli/main.py`, `openhands/cli/tui.py`) clears and enables collection during startup, disables it afterwards, and shows any collected errors to the user.

## Extension points

- **Add an MCP server**: put it in `[mcp]` in `config.toml`, in the user settings (UI), or as `mcp_tools.stdio_servers` in a repo microagent.
- **Change default servers**: subclass `OpenHandsMCPConfig`, override `create_default_mcp_server_config`, and point `OPENHANDS_MCP_CONFIG_CLS` at your class.
- **Expose new platform tools**: add `@mcp_server.tool()` functions in `openhands/server/routes/mcp.py`.
- **Security**: `MCPAction` has a `security_risk` field, but the controller's confirmation check only looks at `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction`, and `FileReadAction`. See [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md).

Related: [Runtime](8-Runtime.md), [Action Execution Server](8.2-Action-Execution-Server.md), [Actions](3.1-Actions.md), [Observations](3.2-Observations.md), [Configuration Reference](17.1-Configuration-Reference.md).
