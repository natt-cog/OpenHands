7-Model Context Protocol
# Model Context Protocol (MCP)

Docs: `docs/usage/mcp.mdx` (Overview, Configuration, SSE/SHTTP/Stdio servers, proxy servers, Transport Protocols, Troubleshooting) and `docs/usage/search-engine-setup.mdx`.

OpenHands is both an **MCP client** (agents can call tools from external MCP servers) and an **MCP server** (the app exposes Git-provider tools to its own agents). Implementation is spread across `openhands/mcp/` (client side), `openhands/runtime/mcp/` (stdio proxy inside the sandbox), `openhands/core/config/mcp_config.py` (config) and `openhands/server/routes/mcp.py` (built-in server).

## Configuration and transports

`MCPConfig` has three lists, one per transport:

| TOML key | Model | Fields | Transport class (FastMCP) |
|---|---|---|---|
| `sse_servers` | `MCPSSEServerConfig` | `url`, optional `api_key` (a bare string is accepted as `url`) | `SSETransport` |
| `shttp_servers` | `MCPSHTTPServerConfig` | `url`, optional `api_key` | `StreamableHttpTransport` |
| `stdio_servers` | `MCPStdioServerConfig` | `name`, `command`, `args` (list), `env` (dict) | `StdioTransport` |

```toml
[mcp]
sse_servers = ["http://localhost:8080/sse", {url = "https://api.example.com/mcp/sse", api_key = "key"}]
shttp_servers = [{url = "https://api.example.com/mcp", api_key = "key"}]
stdio_servers = [{name = "fetch", command = "uvx", args = ["mcp-server-fetch"], env = {DEBUG = "true"}}]
```

Validation in `MCPConfig`: URLs must have scheme and netloc (`validate_servers`), duplicates are rejected, and `MCPStdioServerConfig.__eq__` compares name/command/args/env so the same server is not added twice. `MCPConfig.from_toml_section` builds the config from `[mcp]`. In the GUI, the Settings → MCP page edits `Settings.mcp_config`, which replaces `config.mcp` for the user's sessions. Env vars `MCP_SSE_SERVERS`, `MCP_SHTTP_SERVERS`, `MCP_STDIO_SERVERS` are parsed with `literal_eval`.

`OpenHandsMCPConfig` (selectable via `OPENHANDS_MCP_CONFIG_CLS`) contributes defaults:
- `create_default_mcp_server_config(host, config, user_id)` returns an SHTTP server `http://{mcp_host}/mcp/mcp` (the built-in server) plus extra stdio servers.
- `add_search_engine(app_config)` adds a `tavily` stdio server (`npx -y tavily-mcp@0.2.1`, `TAVILY_API_KEY` env) when `search_api_key` starts with `tvly-` (`docs/usage/search-engine-setup.mdx`).

## How tools reach the agent

```mermaid
sequenceDiagram
    participant AS as AgentSession / CLI main
    participant U as mcp.utils.add_mcp_tools_to_agent
    participant M as Memory (microagents)
    participant RT as Runtime.get_mcp_config
    participant AES as action_execution_server (sandbox)
    participant PX as MCPProxyManager
    participant C as MCPClient
    AS->>U: after runtime is initialized
    U->>M: get_microagent_mcp_tools() (stdio servers from microagents)
    U->>RT: get_mcp_config(extra_stdio_servers)
    RT->>AES: POST /update_mcp_server (all stdio servers)
    AES->>PX: rebuild FastMCP proxy, mount /mcp/sse
    RT-->>U: MCPConfig (+ SSE server {sandbox}/mcp/sse with session API key)
    U->>C: fetch_mcp_tools_from_config(use_stdio = runtime is CLIRuntime)
    C-->>U: tool schemas
    U->>AS: agent.set_mcp_tools(tools)
```

Key rules:

- **Stdio servers run inside the sandbox** for every runtime except `CLIRuntime`. `ActionExecutionClient.get_mcp_config` posts new stdio servers to the action-execution server's `/update_mcp_server`; there `MCPProxyManager` (`openhands/runtime/mcp/proxy/manager.py`) builds a FastMCP proxy over them and mounts it at `/mcp/sse`. The client then sees them as one more SSE server authenticated with `X-Session-API-Key`.
- **CLI runtime** (`CLIRuntime.get_mcp_config`) has no sandbox, so `fetch_mcp_tools_from_config(..., use_stdio=True)` spawns stdio servers directly on the host.
- SSE/SHTTP servers are contacted from the OpenHands backend (`create_mcp_clients`); `MCPClient.connect_http` sends `Authorization: Bearer <api_key>`, `X-Session-API-Key`, and `X-OpenHands-ServerConversation-ID` (conversation id) headers.
- Stdio servers whose command is not on `PATH` are skipped with a warning.
- MCP is disabled on Windows (`sys.platform == 'win32'`) in all of these paths.
- `AgentConfig.enable_mcp = false` hides MCP tools from the agent.
- Microagents may declare `mcp_tools` (stdio only; SSE entries are warned about and ignored).

## Executing a tool call

`convert_mcp_clients_to_tools` turns each `MCPClientTool` into an OpenAI function schema. When the LLM calls one, `CodeActAgent`'s `response_to_actions` emits `MCPAction(name, arguments)`. The runtime's `call_tool_mcp` (`ActionExecutionClient.call_tool_mcp` or `CLIRuntime.call_tool_mcp`) re-creates clients from the current config and calls `mcp.utils.call_tool_mcp`, which finds the client exposing the tool, calls `MCPClient.call_tool`, and wraps the JSON result in `MCPObservation(content, name, arguments)`. `MCPAction` is runnable and carries `security_risk`.

## Built-in OpenHands MCP server

`openhands/server/routes/mcp.py` defines `mcp_server = FastMCP('mcp', stateless_http=True, ...)`, mounted by `openhands/server/app.py` at `/mcp` (SHTTP endpoint `/mcp/mcp`). Tools:

| Tool | Provider | Behaviour |
|---|---|---|
| `create_pr` | GitHub (`GithubServiceImpl`) | Opens a PR from a branch; body gets a "continue refining" link in SaaS. |
| `create_mr` | GitLab (`GitLabServiceImpl`) | Opens a merge request. |
| `create_bitbucket_pr` | Bitbucket (`BitBucketServiceImpl`) | Opens a pull request. |

Each tool reads the user's provider tokens through `get_provider_tokens`/`get_access_token` dependencies (keyed by the `X-OpenHands-ServerConversation-ID` header), and `save_pr_metadata` records the PR number on the `ConversationMetadata` (`pr_number`). This lets agents open PRs without having raw tokens in the sandbox.
