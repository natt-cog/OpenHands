7-Runtime
# Runtime

The **runtime** executes actions and returns observations. The base class is `Runtime` in `openhands/runtime/base.py` (it also mixes in `FileEditRuntimeMixin` for LLM-based edits).

# Responsibilities

- Subscribe to the `EventStream` as `EventStreamSubscriber.RUNTIME` and run each runnable action.
- Start, connect to, pause, resume and close the sandbox (`connect()`, `close()`, `setup()` / `teardown()` classmethods).
- Prepare the workspace: `clone_or_init_repo`, `maybe_run_setup_script` (`.openhands/setup.sh`), `maybe_setup_git_hooks` (`.openhands/pre-commit.sh`).
- Load repository and organization microagents (`get_microagents_from_selected_repo`, `get_microagents_from_org_or_user`).
- Expose sandbox environment variables and Git provider tokens (`add_env_vars`, `_export_latest_git_provider_tokens`).
- File transfer and listing (`copy_to`, `copy_from`, `list_files`), Git info (`get_git_changes`, `get_git_diff`), `vscode_url`, `web_hosts`.
- Report status through `status_callback` and `RuntimeStatus`.

# Action handling

```mermaid
flowchart TD
    EV[on_event: Action] --> RUN{runnable?}
    RUN -- no --> SKIP[ignore]
    RUN -- yes --> TO[set default hard timeout = sandbox.timeout if not set]
    TO --> TOK{command references a provider token?}
    TOK -- yes --> EXP[refresh and export latest tokens]
    TOK -- no --> DISP
    EXP --> DISP{MCPAction?}
    DISP -- yes --> MCP[call_tool_mcp]
    DISP -- no --> RA[run_action]
    RA --> CONF{confirmation_state}
    CONF -- awaiting --> NULL[NullObservation]
    CONF -- rejected --> REJ[UserRejectObservation]
    CONF -- confirmed/none --> DO["getattr(self, action.action)(action)<br/>run / run_ipython / read / write / edit / browse / browse_interactive"]
    MCP --> OBS[Observation]
    DO --> OBS
    OBS --> CAUSE[obs.cause = action.id, copy tool_call_metadata]
    CAUSE --> ADD[event_stream.add_event obs, ENVIRONMENT]
```

- Non-sandbox actions are answered by the runtime directly. `AgentThinkAction` gives `AgentThinkObservation`. `TaskTrackingAction` reads or writes the task list as `TASKS.md` in the conversation directory of the file store and returns a `TaskTrackingObservation`.
- Errors such as `AgentRuntimeDisconnectedError` or a timeout become an `ErrorObservation` and/or a runtime status error, so the controller can stop with a clear message.

# Class hierarchy

```mermaid
classDiagram
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- KubernetesRuntime
    ActionExecutionClient <|-- ThirdPartyRuntimes
    class ThirdPartyRuntimes {
      Daytona, E2B, Modal, Runloop
    }
```

Most runtimes are **clients**. They start an Action Execution Server inside a sandbox and send it actions over HTTP (see 7.2). `CLIRuntime` runs commands directly on the host.

# Selecting a runtime

`get_runtime_cls(name)` in `openhands/runtime/__init__.py`:

| `runtime` value | Class |
|---|---|
| `docker` (default), `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | found by scanning `third_party.runtime.impl` with `pkgutil`, when the package and its dependencies are installed |
| any other string | treated as a class path and imported with `get_impl(Runtime, name)` |

See 7.1 for each implementation and 7.3 for sandbox images and plugins.
