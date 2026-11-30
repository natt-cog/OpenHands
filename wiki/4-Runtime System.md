4-Runtime System

# Runtime System

A **runtime** is the execution environment in which agent actions run. Every implementation subclasses `Runtime` (`openhands/runtime/base.py`), subscribes to the `EventStream` as `EventStreamSubscriber.RUNTIME`, executes runnable `Action`s and publishes the resulting `Observation`s. The runtime is selected by `OpenHandsConfig.runtime` (`[core] runtime`, env `RUNTIME`, default `docker`).

## Registry

`openhands/runtime/__init__.py`:

```python
_DEFAULT_RUNTIME_CLASSES: dict[str, type[Runtime]] = {
    'eventstream': DockerRuntime,
    'docker': DockerRuntime,
    'remote': RemoteRuntime,
    'local': LocalRuntime,
    'kubernetes': KubernetesRuntime,
    'cli': CLIRuntime,
}
```

Third-party runtimes are discovered dynamically: `pkgutil.iter_modules` over `third_party.runtime.impl` imports `third_party.runtime.impl.<name>.<name>_runtime` and looks for a class named `<NAME>Runtime` or `<Name>Runtime` (e.g. `E2BRuntime`, `DaytonaRuntime`, `ModalRuntime`, `RunloopRuntime`). Missing optional SDKs are logged and skipped. `get_runtime_cls(name)` returns the class from the merged mapping, or, if the name is not registered, imports it as a fully-qualified class path via `get_impl(Runtime, name)` - so any custom subclass can be configured with `runtime = "my_pkg.MyRuntime"`.

| Name | Class | File | Isolation |
|------|-------|------|-----------|
| `docker` / `eventstream` | `DockerRuntime` | `openhands/runtime/impl/docker/docker_runtime.py` | Local Docker container |
| `remote` | `RemoteRuntime` | `openhands/runtime/impl/remote/remote_runtime.py` | Container managed by a remote Runtime API |
| `kubernetes` | `KubernetesRuntime` | `openhands/runtime/impl/kubernetes/kubernetes_runtime.py` | Pod + Service + PVC (+ Ingress) |
| `local` | `LocalRuntime` | `openhands/runtime/impl/local/local_runtime.py` | None (action server as a host process) |
| `cli` | `CLIRuntime` | `openhands/runtime/impl/cli/cli_runtime.py` | None (in-process subprocess/file ops) |
| `e2b` | `E2BRuntime` | `third_party/runtime/impl/e2b/e2b_runtime.py` | E2B cloud sandbox |
| `runloop` | `RunloopRuntime` | `third_party/runtime/impl/runloop/runloop_runtime.py` | Runloop Devbox |
| `daytona` | `DaytonaRuntime` | `third_party/runtime/impl/daytona/daytona_runtime.py` | Daytona sandbox |
| `modal` | `ModalRuntime` | `third_party/runtime/impl/modal/modal_runtime.py` | Modal sandbox |

## Class hierarchy

```mermaid
classDiagram
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- KubernetesRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- E2BRuntime
    ActionExecutionClient <|-- RunloopRuntime
    ActionExecutionClient <|-- DaytonaRuntime
    ActionExecutionClient <|-- ModalRuntime
    FileEditRuntimeMixin <|-- Runtime
    class Runtime {
      +connect()
      +on_event(event)
      +run_action(action) Observation
      +run() run_ipython() read() write() edit() browse() browse_interactive() call_tool_mcp()
      +copy_to() copy_from() list_files()
      +clone_or_init_repo() maybe_run_setup_script() maybe_setup_git_hooks()
      +get_microagents_from_selected_repo()
      +get_mcp_config()
    }
    class ActionExecutionClient {
      +action_execution_server_url
      +send_action_for_execution()
      +check_if_alive()
    }
```

`ActionExecutionClient` (`openhands/runtime/impl/action_execution/action_execution_client.py`) is the HTTP client for the in-sandbox [action execution server](4.1-Action%20Execution%20Server.md): `run_action` posts the serialized action to `POST /execute_action`; file transfer uses `/upload_file`, `/download_files` and `/list_files`; liveness uses `/alive`; MCP uses `/update_mcp_server`. Subclasses only have to start the sandbox and provide `action_execution_server_url`.

## Action handling

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant RT as Runtime.on_event
    participant AEC as ActionExecutionClient
    participant AES as action_execution_server (sandbox)
    ES->>RT: Action (runnable)
    RT->>RT: _export_latest_git_provider_tokens
    RT->>AEC: run_action(action)
    AEC->>AES: POST /execute_action {action, timeout}
    AES-->>AEC: Observation JSON
    AEC-->>RT: Observation
    RT->>ES: add_event(observation, ENVIRONMENT)
```

`Runtime._handle_action` sets the action timeout (`sandbox.timeout` default 120 s, hard timeouts for blocking commands), refreshes Git provider tokens into the sandbox environment when a command references them (`_export_latest_git_provider_tokens`), dispatches `MCPAction` to `call_tool_mcp`, and otherwise calls `run_action`, which also enforces [confirmation](6.2-Risk%20Levels%20and%20Confirmation%20Mode.md) (`AWAITING_CONFIRMATION` actions are not run, `REJECTED` gives `UserRejectObservation`). `AgentDelegateAction`, `MessageAction` and other non-runnable actions are ignored.

## Lifecycle responsibilities

- `connect()` - start or attach to the sandbox and wait until `/alive` succeeds; `RuntimeStatus` updates (`openhands/runtime/runtime_status.py`) are sent to the UI via `status_callback`.
- `setup_initial_env()` - export `sandbox.runtime_startup_env_vars` and initial env vars (Git tokens, secrets) through `add_env_vars`, which exports them in the bash session (`CmdRunAction`) and, when Jupyter is loaded, in the IPython kernel (`IPythonRunCellAction`).
- `clone_or_init_repo(git_provider_tokens, selected_repository, selected_branch)` - clone through `ProviderHandler.get_authenticated_git_url` or `git init` an empty workspace.
- `maybe_run_setup_script()`, `maybe_setup_git_hooks()` - [.openhands folder](8.1-The%20.openhands%20Folder.md) hooks.
- `close()` - stop or keep the sandbox (`sandbox.keep_runtime_alive`, `sandbox.pause_closed_runtimes`); classmethods `setup()`/`teardown()` and `delete(conversation_id)` support global set-up and conversation deletion.
- `attach_to_existing=True` reconnects to a sandbox of the same `sid` instead of creating a new one.

Subpages: [4.1-Action Execution Server](4.1-Action%20Execution%20Server.md), [4.2-Docker Runtime](4.2-Docker%20Runtime.md), [4.3-Remote Runtime](4.3-Remote%20Runtime.md), [4.4-Local and CLI Runtimes](4.4-Local%20and%20CLI%20Runtimes.md), [4.5-Kubernetes Runtime](4.5-Kubernetes%20Runtime.md), [4.6-Third-Party Runtimes](4.6-Third-Party%20Runtimes.md), [4.7-Runtime Plugins](4.7-Runtime%20Plugins.md), [4.8-Runtime Image Building](4.8-Runtime%20Image%20Building.md).
