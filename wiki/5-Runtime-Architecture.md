5-Runtime Architecture
# Runtime Architecture

A **runtime** is the sandbox where agent actions execute. The backend never runs commands itself; it sends `Action` events to a `Runtime`, which returns `Observation` events. Docs: `docs/usage/architecture/runtime.mdx`, `docs/usage/runtimes/*.mdx`.

## Class hierarchy and registry

```mermaid
classDiagram
    class Runtime {
      <<abstract>>
      config, event_stream, sid, plugins
      security_analyzer
      on_event(), run_action()
      clone_or_init_repo()
      get_microagents_from_selected_repo()
      get_mcp_config()
    }
    class ActionExecutionClient {
      action_execution_server_url
      send_action_for_execution()
      copy_to(), copy_from(), list_files()
    }
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- KubernetesRuntime
    ActionExecutionClient <|-- E2BRuntime
    ActionExecutionClient <|-- RunloopRuntime
    ActionExecutionClient <|-- DaytonaRuntime
    ActionExecutionClient <|-- ModalRuntime
```

`get_runtime_cls(name)` in `openhands/runtime/__init__.py` resolves `[core] runtime`:

| Name | Class | File |
|---|---|---|
| `docker` (alias `eventstream`) | `DockerRuntime` | `openhands/runtime/impl/docker/docker_runtime.py` |
| `remote` | `RemoteRuntime` | `openhands/runtime/impl/remote/remote_runtime.py` |
| `local` | `LocalRuntime` | `openhands/runtime/impl/local/local_runtime.py` |
| `kubernetes` | `KubernetesRuntime` | `openhands/runtime/impl/kubernetes/kubernetes_runtime.py` |
| `cli` | `CLIRuntime` | `openhands/runtime/impl/cli/cli_runtime.py` |
| `e2b`, `runloop`, `daytona`, `modal` | `E2BRuntime`, `RunloopRuntime`, `DaytonaRuntime`, `ModalRuntime` | `third_party/runtime/impl/<name>/<name>_runtime.py` |
| any `module.Class` | loaded with `get_impl(Runtime, name)` | custom |

Third-party runtimes are discovered with `pkgutil.iter_modules` over `third_party.runtime.impl`; the class name is tried as `<NAME>Runtime` then `<Name>Runtime`. Missing optional dependencies (`ImportError`) silently drop that runtime.

## Action execution server

Every runtime except `CLIRuntime` runs the same FastAPI app inside the sandbox: `openhands/runtime/action_execution_server.py` (`python -m openhands.runtime.action_execution_server <port> --working-dir ... --plugins ... --username ... --user-id ...`, built by `get_action_execution_server_startup_command` in `openhands/runtime/utils/command.py`).

| Endpoint | Purpose |
|---|---|
| `POST /execute_action` | Deserialize an action, dispatch to `ActionExecutor.run_action`, return the observation JSON. |
| `GET /alive`, `GET /server_info` | Liveness, uptime, idle time, `system_stats`. |
| `POST /upload_file`, `GET /download_files`, `POST /list_files` | File transfer (`copy_to`, `copy_from` zip, `list_files`). |
| `GET /vscode/connection_token` | Token for the VS Code plugin. |
| `POST /update_mcp_server` | Replace stdio MCP servers behind the `/mcp/sse` proxy. |

All requests require `X-Session-API-Key` when `SESSION_API_KEY` is set. `ActionExecutor` holds a `BashSession` (`openhands/runtime/utils/bash.py`, tmux-based; `WindowsPowershellSession` on Windows), a `BrowserEnv` (`openhands/runtime/browser/`, BrowserGym + Playwright, started in the background unless `enable_browser` is false), the plugins, and `OHEditor` (from `openhands-aci`) for `str_replace_editor` edits. A memory monitor (`utils/memory_monitor.py`) and a file viewer server (`openhands/runtime/file_viewer_server.py`, renders PDFs/images for the browser) also run in the sandbox.

## Action round trip

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant RT as Runtime.on_event
    participant AEC as ActionExecutionClient
    participant AES as action_execution_server
    participant EX as ActionExecutor
    ES->>RT: Action (source AGENT)
    RT->>RT: _export_latest_git_provider_tokens, confirmation check
    RT->>AEC: run_action -> send_action_for_execution
    AEC->>AES: POST /execute_action {action}
    AES->>EX: run / run_ipython / read / write / edit / browse
    EX-->>AES: Observation
    AES-->>AEC: JSON
    AEC-->>RT: Observation (cause = action.id)
    RT->>ES: add_event(observation, ENVIRONMENT)
```

Timeouts: `action.set_hard_timeout(sandbox.timeout)` by default; the HTTP call adds a margin. `MCPAction` is handled on the backend (`call_tool_mcp`), and `AgentDelegateAction`/`MessageAction` never reach the runtime.

## Lifecycle

1. `create_runtime` (`openhands/core/setup.py`) or `AgentSession._create_runtime` instantiates the class with config, event stream, `sid`, `plugins=agent.sandbox_plugins`, env vars and provider tokens.
2. `await runtime.connect()` builds/starts the sandbox and waits for `/alive`; status flows through `RuntimeStatus` (`BUILDING_RUNTIME`, `STARTING_RUNTIME`, `RUNTIME_STARTED`, `SETTING_UP_WORKSPACE`, `SETTING_UP_GIT_HOOKS`, `READY`, `ERROR_*`).
3. `setup_initial_env()` exports env vars and `_setup_git_config()` sets `git_user_name`/`git_user_email`.
4. `clone_or_init_repo(provider_tokens, selected_repository, selected_branch)` clones with an authenticated URL (or `git init` when `init_git_in_empty_workspace`), then `maybe_run_setup_script()` and `maybe_setup_git_hooks()` (see [3.4-Microagents and the .openhands Folder]).
5. Git provider tokens are refreshed before every action whose command mentions a provider (`_export_latest_git_provider_tokens`), as `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` env vars.
6. `close()` stops/pauses/deletes per runtime-specific rules (`keep_runtime_alive`, `pause_closed_runtimes`, `rm_all_containers`).

Additional runtime services used by the UI: `get_git_changes`/`get_git_diff` (`utils/git_handler.py`, `git_changes.py`, `git_diff.py`) for the Changes tab, `vscode_url` and `web_hosts` (app ports) for the VS Code and App tabs, `subscribe_to_shell_stream` for CLI streaming.

Subpages:
- [5.1-Docker Runtime]
- [5.2-Remote Runtime]
- [5.3-Local and CLI Runtimes]
- [5.4-Kubernetes Runtime]
- [5.5-Third-Party Runtimes]
- [5.6-Runtime Plugins and Image Build]
