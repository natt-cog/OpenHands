6-Runtime
# Runtime

The runtime (`openhands/runtime/`) is where actions are executed: shell commands, Python cells, file operations, browsing and MCP tool calls. It isolates the agent from the host, typically inside a Docker container, and converts every action into an observation.

# Responsibilities

| Responsibility | Where |
|---|---|
| Subscribe to actions and publish observations | `Runtime.on_event` / `_handle_action` (`base.py`) |
| Start/attach/stop the sandbox | Runtime implementations (`impl/*`) |
| Execute actions inside the sandbox | `action_execution_server.py` (`ActionExecutor`) |
| Repository setup | `clone_or_init_repo`, `maybe_run_setup_script`, `maybe_setup_git_hooks` |
| Microagent discovery in the workspace | `get_microagents_from_selected_repo`, `get_microagents_from_org_or_user` |
| Provider token injection | `_export_latest_git_provider_tokens` |
| File transfer and listing | `copy_to`, `copy_from`, `list_files` |
| Git status for the UI | `get_git_changes`, `get_git_diff` (`utils/git_handler.py`) |
| VS Code and app ports | `vscode_url`, `web_hosts` |
| Runtime image builds | `utils/runtime_build.py`, `builder/` |
| Plugins | `plugins/` (Jupyter, agent skills, VS Code) |

# Class hierarchy

```mermaid
classDiagram
    class Runtime {
      <<abstract>>
      +connect()
      +run_action(action) Observation
      +run(CmdRunAction)
      +run_ipython(IPythonRunCellAction)
      +read(FileReadAction)
      +write(FileWriteAction)
      +edit(FileEditAction)
      +browse(BrowseURLAction)
      +browse_interactive(BrowseInteractiveAction)
      +call_tool_mcp(MCPAction)
      +copy_to() copy_from() list_files()
      +get_mcp_config()
      +close()
    }
    class FileEditRuntimeMixin
    class ActionExecutionClient {
      +action_execution_server_url
      +send_action_for_execution()
      +check_if_alive()
    }
    FileEditRuntimeMixin <|-- Runtime
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- KubernetesRuntime
    ActionExecutionClient <|-- ThirdPartyRuntimes
```

`FileEditRuntimeMixin` (`runtime/utils/edit.py`) implements the LLM-based draft editor used by `edit_file` (`enable_llm_editor`).

# Action handling

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant R as Runtime
    participant P as ProviderHandler
    participant S as Sandbox (action_execution_server)

    ES->>R: on_event(Action)
    R->>R: set_hard_timeout(sandbox.timeout) if no timeout
    R->>P: check command references provider tokens? export fresh tokens as env vars
    alt MCPAction
        R->>R: call_tool_mcp(action)
    else other
        R->>R: run_action(action) in thread
        alt non-runnable (think, task tracking)
            R-->>R: AgentThinkObservation / TaskTrackingObservation (TASKS.md)
        else awaiting confirmation
            R-->>R: NullObservation
        else rejected by user
            R-->>R: UserRejectObservation
        else
            R->>S: POST /execute_action
            S-->>R: Observation JSON
        end
    end
    R->>R: obs.cause = action.id, copy tool_call_metadata
    R->>ES: add_event(observation, ENVIRONMENT)
```

Errors are converted into `ErrorObservation`s or a runtime status (`RuntimeStatus`, `runtime_status.py`, e.g. `ERROR_RUNTIME_DISCONNECTED`) reported through `status_callback`, which moves the controller to `ERROR`.

# Workspace initialization

`initialize_repository_for_runtime()` and the server's `AgentSession._create_runtime()` call:

1. `clone_or_init_repo(git_provider_tokens, selected_repository, selected_branch)` — clones with an authenticated URL from `ProviderHandler.get_authenticated_git_url`, checks out or creates the branch; or initializes an empty git repo when `init_git_in_empty_workspace` is set.
2. `maybe_run_setup_script()` — runs `.openhands/setup.sh` if present.
3. `maybe_setup_git_hooks()` — installs `.openhands/pre-commit.sh` as a pre-commit hook.
4. `_setup_git_config()` — sets `git_user_name` / `git_user_email`.

# Runtime selection

`get_runtime_cls(name)` (`runtime/__init__.py`):

| Name | Class |
|---|---|
| `docker`, `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | Discovered from `third_party/runtime/impl/<name>/<name>_runtime.py` if the optional dependency group is installed |
| anything else | Treated as a fully qualified class path and loaded with `get_impl(Runtime, name)` |

Subpages: [6.1-Action Execution Server](6.1-Action%20Execution%20Server.md), [6.2-Runtime Implementations](6.2-Runtime%20Implementations.md), [6.3-Runtime Images and Plugins](6.3-Runtime%20Images%20and%20Plugins.md).
