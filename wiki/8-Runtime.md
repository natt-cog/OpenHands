8-Runtime
# Runtime

The **runtime** is where actions take effect. It runs shell commands, Python cells, file edits, browser actions and MCP tool calls in an isolated environment (usually a Docker container called the *sandbox*) and returns observations to the event stream.

Source: `openhands/runtime/`.

Subpages: [Action Execution Server](8.1-Action%20Execution%20Server.md), [Runtime Implementations](8.2-Runtime%20Implementations.md), [Runtime Image Building](8.3-Runtime%20Image%20Building.md), [Sandbox Plugins and Browser](8.4-Sandbox%20Plugins%20and%20Browser.md).

## Architecture

```mermaid
flowchart LR
    subgraph Host["OpenHands backend process"]
        ES["EventStream"]
        RT["Runtime subclass e.g. DockerRuntime"]
        AEC["ActionExecutionClient (HTTP)"]
    end
    subgraph Sandbox["Sandbox container or process"]
        AES["action_execution_server (FastAPI)"]
        BASH["BashSession (tmux)"]
        JUP["Jupyter kernel gateway"]
        ED["OHEditor (openhands-aci)"]
        BR["BrowserEnv (BrowserGym + Playwright)"]
        MCPP["MCP proxy"]
        VS["OpenVSCode server"]
    end
    ES -- "runnable Action" --> RT
    RT --> AEC
    AEC -- "POST /execute_action" --> AES
    AES --> BASH
    AES --> JUP
    AES --> ED
    AES --> BR
    AES --> MCPP
    AES -. plugin .-> VS
    AEC -- "Observation JSON" --> RT
    RT -- "Observation (cause = action id)" --> ES
```

The split keeps the backend independent from the execution environment: the same client code talks to a local process, a Docker container, a Kubernetes pod or a remote sandbox service.

## The Runtime base class

`Runtime` (`openhands/runtime/base.py`) is abstract. Its constructor receives the `OpenHandsConfig`, the `EventStream`, the `LLMRegistry`, the session id, plugin requirements, environment variables, a `status_callback`, `attach_to_existing`, `headless_mode`, `user_id` and git provider tokens. It subscribes to the stream as `EventStreamSubscriber.RUNTIME`.

Important members:

| Member | Purpose |
|---|---|
| `connect()` (abstract, async) | Start or attach to the sandbox and wait until it is alive |
| `on_event` / `_handle_action` | For runnable actions: refresh provider tokens in the environment, run the action (`call_tool_mcp` for `MCPAction`, otherwise `run_action`), copy `cause` and `tool_call_metadata`, publish the observation as `ENVIRONMENT` |
| `run_action(action)` | Returns `NullObservation` for non-runnable actions and for actions awaiting confirmation, `UserRejectObservation` for rejected ones, handles `AgentThinkAction` and `TaskTrackingAction` locally, otherwise calls the method named by `action.action` (`run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`) |
| `setup_initial_env()` | Exports `sandbox.runtime_startup_env_vars` and configures git user name and email |
| `add_env_vars(env_vars)` | Exports variables in both bash and IPython |
| `clone_or_init_repo(git_provider_tokens, selected_repository, selected_branch)` | Clones the selected repository with an authenticated URL, or initializes an empty git repo |
| `maybe_run_setup_script()` | Runs `.openhands/setup.sh` if present |
| `maybe_setup_git_hooks()` | Installs `.openhands/pre-commit.sh` as a git pre-commit hook |
| `get_microagents_from_selected_repo()` | Loads repository and organization microagents (see [Microagents](7.2-Microagents.md)) |
| `get_git_changes()`, `get_git_diff()` | Used by the server's file and git routes |
| `copy_to`, `copy_from`, `list_files` | File transfer with the sandbox |
| `get_mcp_config()`, `call_tool_mcp()` | MCP integration (see [Model Context Protocol](9-Model%20Context%20Protocol.md)) |
| `vscode_url`, `web_hosts`, `additional_agent_instructions` | Exposed to the UI and the prompt |
| `set_runtime_status()` | Reports `RuntimeStatus` values (`openhands/runtime/runtime_status.py`) to the UI |
| `security_analyzer` | Optional analyzer created from `config.security.security_analyzer` |

## Runtime selection

`openhands/runtime/__init__.py`:

```python
_DEFAULT_RUNTIME_CLASSES = {
    'eventstream': DockerRuntime,
    'docker': DockerRuntime,
    'remote': RemoteRuntime,
    'local': LocalRuntime,
    'kubernetes': KubernetesRuntime,
    'cli': CLIRuntime,
}
```

At import time the module also scans `third_party.runtime.impl` (if installed) with `pkgutil.iter_modules`, imports `<name>.<name>_runtime` and registers classes for optional providers (Daytona, E2B, Modal, Runloop). `get_runtime_cls(name)` returns a registered class, or imports a fully qualified class path. The `runtime` config value (`OpenHandsConfig.runtime`, default `docker`) selects the implementation.

## Runtime startup sequence

```mermaid
sequenceDiagram
    participant S as Setup (core.setup or AgentSession)
    participant R as Runtime
    participant X as Sandbox
    S->>R: runtime_cls(config, event_stream, llm_registry, sid, plugins, ...)
    S->>R: await connect()
    R->>R: build or pick runtime image
    R->>X: start container or process with action_execution_server
    R->>X: poll GET /alive
    R->>R: setup_initial_env()
    S->>R: clone_or_init_repo(...)
    S->>R: maybe_run_setup_script(), maybe_setup_git_hooks()
    S->>R: get_microagents_from_selected_repo()
    S->>R: get_mcp_config(extra stdio servers)
```

`openhands/core/setup.py:initialize_repository_for_runtime` and `AgentSession._create_runtime` perform these steps for the CLI/headless and server paths.

## Other runtime utilities

| Module | Purpose |
|---|---|
| `utils/bash.py` | `BashSession`: persistent tmux-based shell with PS1 metadata parsing and timeouts |
| `utils/windows_bash.py` | `WindowsPowershellSession` for Windows hosts |
| `utils/edit.py` | `FileEditRuntimeMixin` for the LLM-based `edit_file` tool (uses a draft editor LLM) |
| `utils/git_handler.py`, `git_changes.py`, `git_diff.py` | Git status and diffs for the UI |
| `utils/runtime_init.py` | Creates the sandbox user and working directory |
| `utils/command.py` | Builds the action execution server start command |
| `utils/memory_monitor.py`, `system_stats.py` | Resource monitoring in the sandbox |
| `utils/log_streamer.py` | Streams container logs |
| `utils/port_lock.py` | Cross-process port allocation locks |
| `file_viewer_server.py` | Small server to render files (PDF, images) for the browser |
