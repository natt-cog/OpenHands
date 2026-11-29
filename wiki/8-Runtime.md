8-Runtime
# Runtime

The **runtime** executes actions in an environment (normally a sandbox container) and produces observations. It lives in `openhands/runtime/`.

# Responsibilities

- Start/connect to the sandbox and report `RuntimeStatus` to the UI.
- Subscribe to the `EventStream` as `EventStreamSubscriber.RUNTIME` and execute runnable actions.
- Prepare the workspace: clone repositories, run setup scripts, install git hooks, load microagents from the workspace.
- Expose files, VS Code, web hosts (ports for apps started by the agent) and git changes to the server.
- Provide MCP tools through the sandbox MCP proxy.

# Base class

`openhands/runtime/base.py` defines `Runtime(ABC)`:

| Area | Members |
|---|---|
| Construction | `Runtime(config, event_stream, llm_registry, sid, plugins, env_vars, status_callback, attach_to_existing, headless_mode, user_id, git_provider_tokens)` |
| Lifecycle | `connect()`, `close()`, `delete(conversation_id)` (class method), `setup_initial_env()` |
| Event handling | `on_event` → `_handle_action` |
| Action execution | `run_action(action)`, abstract `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`, `call_tool_mcp` |
| Files | `copy_to`, `copy_from`, `list_files` |
| Workspace | `clone_or_init_repo`, `maybe_run_setup_script`, `maybe_setup_git_hooks`, `get_microagents_from_selected_repo`, `get_microagents_from_org_or_user`, `get_git_changes`, `get_git_diff` |
| Environment | `add_env_vars`, provider-token export (`GITHUB_TOKEN`, `GITLAB_TOKEN`, ...) |
| Info | `vscode_url`, `web_hosts`, `runtime_status`, `get_mcp_config` |

# Action handling

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant RT as Runtime
    participant EX as Executor (sandbox)
    ES->>RT: on_event(action)
    RT->>RT: skip if not runnable / not confirmed
    RT->>RT: set default timeout (sandbox.timeout)
    RT->>RT: refresh provider tokens in env
    alt MCPAction
        RT->>EX: call_tool_mcp(action)
    else other action
        RT->>RT: run_action → getattr(self, action.action)
        RT->>EX: HTTP /execute_action (ActionExecutionClient)
    end
    EX-->>RT: Observation
    RT->>RT: obs.cause = action.id, tool_call_metadata copied
    RT->>ES: add_event(obs, ENVIRONMENT)
```

- Actions whose `confirmation_state` is `AWAITING_CONFIRMATION` are not executed; `REJECTED` ones produce `UserRejectObservation`.
- `AgentThinkAction` and `TaskTrackingAction` are handled locally (the latter writes `TASKS.md` and returns a `TaskTrackingObservation`).
- Errors become `ErrorObservation`s; fatal sandbox errors (e.g. `AgentRuntimeDisconnectedError`) are reported via `status_callback` with `RuntimeStatus.ERROR_*`.

# Runtime status

`openhands/runtime/runtime_status.py` defines `RuntimeStatus` values such as `STOPPED`, `BUILDING_RUNTIME`, `STARTING_RUNTIME`, `RUNTIME_STARTED`, `SETTING_UP_WORKSPACE`, `SETTING_UP_GIT_HOOKS`, `READY` and `ERROR_*` variants. They are delivered to the frontend as status messages.

# Selection

`openhands/runtime/__init__.py:get_runtime_cls(name)` maps `config.runtime` to a class:

| Name | Class | Page |
|---|---|---|
| `docker` (default) | `DockerRuntime` | 8.2 |
| `remote` | `RemoteRuntime` | 8.2 |
| `local` | `LocalRuntime` | 8.2 |
| `kubernetes` | `KubernetesRuntime` | 8.2 |
| `cli` | `CLIRuntime` | 8.2 |
| `e2b`, `modal`, `runloop`, `daytona` | third-party runtimes from `third_party/runtime/impl/` (if installed) | 8.2 |
| any other | imported as a fully qualified class path | 18 |

Sub-pages: 8.1-Action Execution Server, 8.2-Runtime Implementations, 8.3-Runtime Images and Plugins.
