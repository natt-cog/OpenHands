10-Runtime

# Runtime

The runtime is the sandbox where the agent's actions actually run: a shell, a Python kernel, a file system, a browser and MCP tools. `openhands/runtime/` contains an abstract `Runtime` class, several implementations, and the **action execution server** that runs inside the sandbox.

## Role in the system

```mermaid
flowchart LR
    ES[EventStream] -- runnable Action --> RT[Runtime.on_event]
    RT --> RA[run_action]
    RA -->|HTTP POST /execute_action| AES[action_execution_server<br/>inside sandbox]
    AES --> B[BashSession tmux]
    AES --> J[Jupyter kernel]
    AES --> F[OHEditor / file ops]
    AES --> BR[BrowserEnv BrowserGym]
    AES --> MCP[MCP proxy]
    AES -- Observation JSON --> RA
    RT -- Observation cause=action.id --> ES
```

The runtime subscribes to the event stream as `EventStreamSubscriber.RUNTIME`. Only `Action` events are handled.

## Runtime base class

`Runtime` (`openhands/runtime/base.py`, mixes in `FileEditRuntimeMixin` for LLM-based edits).

Main responsibilities:

| Method | Purpose |
|---|---|
| `connect()` | Start or attach to the sandbox (implementation specific) |
| `setup_initial_env()` | Set environment variables (`sandbox.runtime_startup_env_vars`, provider tokens) and git config |
| `on_event` / `_handle_action` | Apply the default hard timeout (`sandbox.timeout`), refresh git provider tokens if the command references them, call `run_action` (or `call_tool_mcp` for `MCPAction`), set `cause` and `tool_call_metadata`, publish the observation |
| `run_action(action)` | Dispatch on `action.action` to `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`; handles non-runnable `AgentThinkAction` and `TaskTrackingAction` (`TASKS.md` in the conversation directory); returns `NullObservation` while awaiting confirmation and `UserRejectObservation` if rejected |
| `clone_or_init_repo(tokens, repo, branch)` | Clone the selected repository with an authenticated URL, or `git init` an empty workspace |
| `maybe_run_setup_script()` | Runs `.openhands/setup.sh` |
| `maybe_setup_git_hooks()` | Installs `.openhands/pre-commit.sh` as a pre-commit hook |
| `get_microagents_from_selected_repo(repo)` | Loads org-level and repository microagents (see [9-Microagents](9-Microagents.md)) |
| `get_mcp_config(extra_stdio_servers)` | Returns the MCP config for the agent, registering stdio servers in the sandbox |
| `copy_to`, `copy_from`, `list_files` | File transfer between host and sandbox |
| `get_git_changes`, `get_git_diff`, `get_workspace_branch` | Used by the UI "Changes" tab |
| `vscode_url`, `web_hosts` | URLs for the VS Code tab and for apps the agent starts |
| `subscribe_to_shell_stream` | Live shell output (CLI) |
| `setup(config)` / `teardown(config)` | Class-level hooks run once per process |
| `delete(conversation_id)` | Remove sandbox resources for a conversation |

Errors: `PermissionError` becomes an `ErrorObservation`; network errors and `AgentRuntimeDisconnectedError` set `RuntimeStatus.ERROR_RUNTIME_DISCONNECTED`; other exceptions set `RuntimeStatus.ERROR`. Status changes are reported through `status_callback` to the server and UI.

## Runtime status

`RuntimeStatus` (`openhands/runtime/runtime_status.py`) values are i18n keys shown in the UI: `STATUS$STOPPED`, `STATUS$BUILDING_RUNTIME`, `STATUS$STARTING_RUNTIME`, `STATUS$RUNTIME_STARTED`, `STATUS$SETTING_UP_WORKSPACE`, `STATUS$SETTING_UP_GIT_HOOKS`, `STATUS$READY`, plus error states such as `STATUS$ERROR_RUNTIME_DISCONNECTED`, `STATUS$ERROR_LLM_AUTHENTICATION`, `STATUS$ERROR_LLM_OUT_OF_CREDITS`, `STATUS$GIT_PROVIDER_AUTHENTICATION_ERROR`, `STATUS$LLM_RETRY` and `STATUS$ERROR_MEMORY`.

## Selection

`get_runtime_cls(name)` (`openhands/runtime/__init__.py`) maps `config.runtime` to a class:

| Name | Class |
|---|---|
| `docker` (default) | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | Discovered from `third_party/runtime/impl/<name>/<name>_runtime.py` if the package is installed |

Any other value is imported as a fully qualified class name, so external runtimes can be plugged in.

## Startup sequence

```mermaid
sequenceDiagram
    participant S as create_runtime / AgentSession
    participant R as Runtime
    participant SB as Sandbox
    S->>R: get_runtime_cls(config.runtime)(config, event_stream, sid, plugins, ...)
    S->>R: await connect()
    R->>R: build or pull runtime image if needed
    R->>SB: start container / pod / process with action_execution_server
    R->>SB: poll /alive
    R->>SB: setup_initial_env
    R-->>S: RuntimeStatus.READY
    S->>R: clone_or_init_repo, maybe_run_setup_script, maybe_setup_git_hooks
    S->>R: get_microagents_from_selected_repo
```

## Sub-pages

- [10.1-Action Execution Server](10.1-Action_Execution_Server.md)
- [10.2-Runtime Implementations](10.2-Runtime_Implementations.md)
- [10.3-Runtime Images and Plugins](10.3-Runtime_Images_and_Plugins.md)
