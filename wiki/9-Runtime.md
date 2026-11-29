9-Runtime
# Runtime

The **runtime** (`openhands/runtime/`) is where actions run. It provides a sandbox with a bash shell, a file system, a Jupyter kernel, a headless browser, MCP servers and an optional VS Code server. The goal is that LLM-generated code never runs in the OpenHands server process.

## Architecture

```mermaid
flowchart LR
    subgraph Host["OpenHands backend process"]
        ES[(EventStream)]
        RTC[Runtime subclass<br/>e.g. DockerRuntime]
        AEC[ActionExecutionClient<br/>HTTP client]
    end
    subgraph Box["Sandbox (container / pod / VM / local process)"]
        AES[action_execution_server.py<br/>FastAPI :3xxxx]
        AE[ActionExecutor]
        BS[BashSession tmux]
        JP[JupyterPlugin<br/>kernel gateway]
        ASK[AgentSkills]
        BE[BrowserEnv<br/>BrowserGym + Chromium]
        FE[openhands-aci file editor]
        MCPX[MCPProxyManager<br/>/mcp/sse]
        VSC[VSCodePlugin<br/>openvscode-server]
        FV[file_viewer_server]
    end

    ES -- Action --> RTC
    RTC --> AEC
    AEC -- "POST /execute_action" --> AES
    AES --> AE
    AE --> BS & JP & BE & FE
    JP --> ASK
    AES --- MCPX
    AES --- VSC
    AES --- FV
    AE -- Observation JSON --> AEC
    RTC -- Observation --> ES
```

## `Runtime` base class (`runtime/base.py`)

`Runtime(FileEditRuntimeMixin)` is the abstract interface. Responsibilities:

| Area | Methods |
|------|---------|
| Lifecycle | `__init__`, `connect()` (abstract), `close()`, `delete(conversation_id)`, `setup(config)` / `teardown(config)` class hooks |
| Event handling | `on_event` → `_handle_action`: sets the default hard timeout (`sandbox.timeout`), refreshes Git tokens when the command references them, sends `MCPAction` to `call_tool_mcp` and everything else to `run_action`, sets `cause` and `tool_call_metadata`, and publishes the observation (except `NullObservation`) |
| Dispatch | `run_action(action)`: non-runnable actions → `AgentThinkObservation`, `TaskTrackingObservation` (reads/writes `TASKS.md` in the file store) or `NullObservation`. Actions awaiting confirmation → `NullObservation`. Rejected → `UserRejectObservation`. Otherwise calls the method named by `action.action` (`run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`) |
| Abstract action methods | `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`, `call_tool_mcp`, `copy_to`, `copy_from`, `list_files`, `get_mcp_config` |
| Environment | `setup_initial_env()` (env vars, git config), `add_env_vars()` (exports into bash and the IPython kernel), `_default_env_vars` (`SANDBOX_ENV_*`) |
| Workspace | `clone_or_init_repo()`, `maybe_run_setup_script()` (`.openhands/setup.sh`), `maybe_setup_git_hooks()` (`.openhands/pre-commit.sh` → `.git/hooks/pre-commit`), `workspace_root` |
| Microagents | `get_microagents_from_selected_repo()`, `get_microagents_from_org_or_user()` |
| Git | `get_git_changes(cwd)`, `get_git_diff(path, cwd)`, `get_workspace_branch()` through `GitHandler` (runs git commands through the sandbox shell) |
| Info | `vscode_url`, `web_hosts`, `session_api_key`, `additional_agent_instructions()`, `runtime_status` |
| Security | Builds the configured `SecurityAnalyzer` (`security.security_analyzer`) and exposes it as `runtime.security_analyzer` |
| Providers | `ProviderHandler` builds env vars such as `GITHUB_TOKEN` from the user's Git provider tokens |

`set_runtime_status(status, msg)` reports progress (`STATUS$BUILDING_RUNTIME`, `STARTING_RUNTIME`, `SETTING_UP_WORKSPACE`, `SETTING_UP_GIT_HOOKS`, `READY`, errors) through `status_callback`. The UI shows these.

## `ActionExecutionClient` (`impl/action_execution/action_execution_client.py`)

Shared base for every runtime that talks to an `action_execution_server` over HTTP:

* `send_action_for_execution(action)` → `POST {url}/execute_action {"action": event_to_dict(action)}`. The HTTP timeout is the action timeout plus a margin. Blocking or non-blocking timeouts are handled by the server.
* `check_if_alive()` → `GET /alive`.
* `list_files`, `copy_to` (`POST /upload_file`, zipped for directories), `copy_from` (`GET /download_files`).
* `get_vscode_token` → `GET /vscode/connection_token`.
* `get_mcp_config(extra_stdio_servers)` posts new stdio servers to `POST /update_mcp_server`, then adds the sandbox's MCP proxy (`{url}/mcp/sse`) as an SSE server. See [MCP Integration](10-MCP-Integration.md).
* `call_tool_mcp(action)` creates MCP clients from the updated config and calls the tool.
* Adds the `X-Session-API-Key` header when `session_api_key` is set.

## Runtime selection

`openhands/runtime/__init__.py::get_runtime_cls(name)`:

| `runtime =` | Class |
|-------------|-------|
| `docker` (default), `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | Third-party classes found automatically under `third_party/runtime/impl/<name>/<name>_runtime.py` if their dependencies are installed |
| any dotted path | Imported with `get_impl(Runtime, name)` |

## Sub-pages

* [Action Execution Server](9.1-Action-Execution-Server.md): the in-sandbox server.
* [Runtime Implementations](9.2-Runtime-Implementations.md): Docker, Remote, Kubernetes, Local, CLI, third-party.
* [Runtime Image Build](9.3-Runtime-Image-Build.md): how sandbox images are built and cached.
* [Plugins, Shell and Browser](9.4-Plugins-Shell-and-Browser.md): bash, Jupyter, AgentSkills, VS Code, browser, file editing.
