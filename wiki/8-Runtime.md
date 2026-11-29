8-Runtime

# Runtime

The **runtime** is the part of OpenHands that actually *does things* in the world on behalf of an agent. Agents only emit `Action` events; a `Runtime` subscribes to the event stream, executes each runnable action inside a sandbox (a Docker container, a Kubernetes pod, a remote cloud sandbox, or the local machine), and publishes the resulting `Observation` back onto the stream.

All runtime code lives in `openhands/runtime/`. This page gives the overall picture; the subpages go into detail:

| Page | Covers |
|------|--------|
| [Runtime Base and Lifecycle](8.1-Runtime-Base-and-Lifecycle.md) | The abstract `Runtime` class, event subscription, action dispatch, repo cloning, microagent loading, env vars, setup scripts |
| [Action Execution Server](8.2-Action-Execution-Server.md) | The FastAPI server that runs *inside* the sandbox, the `ActionExecutionClient` that talks to it, tmux `BashSession`, file editing |
| [Runtime Implementations](8.3-Runtime-Implementations.md) | `DockerRuntime`, `RemoteRuntime`, `KubernetesRuntime`, `LocalRuntime`, `CLIRuntime`, third-party runtimes, sandbox config |
| [Runtime Image Builder](8.4-Runtime-Image-Builder.md) | How sandbox images are generated from a base image, tagged and cached |
| [Runtime Plugins](8.5-Runtime-Plugins.md) | Jupyter, AgentSkills and VSCode plugins |
| [Browser Environment](8.6-Browser-Environment.md) | BrowserGym-based browser used for `BrowseURLAction` / `BrowseInteractiveAction` |

## Directory layout

| Path | Purpose |
|------|---------|
| `openhands/runtime/__init__.py` | Runtime registry and `get_runtime_cls()` |
| `openhands/runtime/base.py` | Abstract `Runtime` base class |
| `openhands/runtime/runtime_status.py` | `RuntimeStatus` enum reported to the UI |
| `openhands/runtime/action_execution_server.py` | In-sandbox HTTP server (`ActionExecutor`) |
| `openhands/runtime/file_viewer_server.py` | Small in-sandbox server that renders PDFs/images/etc. for the browser |
| `openhands/runtime/impl/action_execution/action_execution_client.py` | `ActionExecutionClient`: HTTP client base class for sandboxed runtimes |
| `openhands/runtime/impl/docker/` | `DockerRuntime` and container helpers |
| `openhands/runtime/impl/remote/` | `RemoteRuntime` (talks to a Runtime API service) |
| `openhands/runtime/impl/kubernetes/` | `KubernetesRuntime` |
| `openhands/runtime/impl/local/` | `LocalRuntime` (action server as a local subprocess, no sandbox) |
| `openhands/runtime/impl/cli/` | `CLIRuntime` (in-process subprocess execution, no server) |
| `openhands/runtime/builder/` | `RuntimeBuilder`, `DockerRuntimeBuilder`, `RemoteRuntimeBuilder` |
| `openhands/runtime/plugins/` | Sandbox plugins (`jupyter`, `agent_skills`, `vscode`) |
| `openhands/runtime/browser/` | `BrowserEnv` (BrowserGym) and `browse()` helper |
| `openhands/runtime/mcp/` | In-sandbox MCP proxy (`MCPProxyManager`) and default `config.json` |
| `openhands/runtime/utils/` | Bash/tmux session, PowerShell session, edit mixin, git helpers, image build, port locking, startup command |
| `third_party/runtime/impl/` | Optional community runtimes: Daytona, E2B, Modal, Runloop |
| `containers/runtime/` | `config.sh` used by CI to build/push the published runtime image |

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Backend["OpenHands backend process"]
        ES["EventStream"]
        AC["AgentController"]
        RT["Runtime subclass"]
        AEC["ActionExecutionClient"]
    end
    subgraph Sandbox["Sandbox (container / pod / process)"]
        AES["action_execution_server (FastAPI)"]
        BASH["BashSession (tmux)"]
        JUP["JupyterPlugin"]
        BR["BrowserEnv (BrowserGym)"]
        ED["OHEditor"]
        MCP["MCPProxyManager"]
        VS["VSCodePlugin"]
    end
    AC -- "Action" --> ES
    ES -- "on_event" --> RT
    RT --- AEC
    AEC -- "POST /execute_action" --> AES
    AES --> BASH
    AES --> JUP
    AES --> BR
    AES --> ED
    AES --> MCP
    AES --> VS
    AES -- "Observation JSON" --> AEC
    RT -- "add_event(Observation)" --> ES
```

There are two broad families of runtimes:

1. **Server-based runtimes** derive from `ActionExecutionClient` (`DockerRuntime`, `RemoteRuntime`, `KubernetesRuntime`, `LocalRuntime`, and the third-party runtimes). They start a copy of `openhands/runtime/action_execution_server.py` somewhere and forward every action over HTTP. The sandbox side is described in [Action Execution Server](8.2-Action-Execution-Server.md).
2. **In-process runtimes** implement `Runtime` directly. The only built-in one is `CLIRuntime`, which runs shell commands with `subprocess` and edits files with `OHEditor` inside the OpenHands process itself.

```mermaid
classDiagram
    class FileEditRuntimeMixin
    class Runtime {
        <<abstract>>
        +connect()
        +run_action(action)
        +on_event(event)
        +run(action)
        +run_ipython(action)
        +read(action)
        +write(action)
        +edit(action)
        +browse(action)
        +browse_interactive(action)
        +call_tool_mcp(action)
        +copy_to()
        +copy_from()
        +list_files()
        +get_mcp_config()
    }
    class ActionExecutionClient {
        +send_action_for_execution(action)
        +action_execution_server_url
    }
    FileEditRuntimeMixin <|-- Runtime
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- KubernetesRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- DaytonaRuntime
    ActionExecutionClient <|-- E2BRuntime
    ActionExecutionClient <|-- ModalRuntime
    ActionExecutionClient <|-- RunloopRuntime
```

## The runtime registry: `get_runtime_cls`

`openhands/runtime/__init__.py` maps the string in the `runtime` config key (`OpenHandsConfig.runtime`, default `'docker'`) to a class.

| Name | Class |
|------|-------|
| `eventstream` | `DockerRuntime` (legacy alias) |
| `docker` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |

These live in `_DEFAULT_RUNTIME_CLASSES`. At import time the module also tries to discover **third-party runtimes**:

1. `import third_party.runtime.impl` (silently skipped if the package is absent).
2. `pkgutil.iter_modules` lists sub-packages (e.g. `daytona`, `e2b`, `modal`, `runloop`).
3. For each, it imports `third_party.runtime.impl.<name>.<name>_runtime` and looks for a class named `<NAME>Runtime` (all caps, e.g. `E2BRuntime`) or `<Name>Runtime` (capitalized, e.g. `DaytonaRuntime`).
4. `ImportError` (the optional SDK not installed) is ignored; other exceptions are logged as warnings.

Found classes go into `_THIRD_PARTY_RUNTIME_CLASSES` and are merged into `_ALL_RUNTIME_CLASSES`.

`get_runtime_cls(name)` returns the registered class, or, if the name is not registered, treats it as a fully qualified class path and resolves it with `openhands.utils.import_utils.get_impl(Runtime, name)`. This is the main **extension point**: a custom runtime can be selected with e.g.

```toml
runtime = "app.my.CustomRuntime"
```

If neither lookup works it raises `ValueError` listing the known keys.

## Who creates a runtime

| Caller | File | Notes |
|--------|------|-------|
| `create_runtime()` | `openhands/core/setup.py` | Used by the headless `openhands/core/main.py`, evaluation scripts and the resolver. Builds an `EventStream`, resolves the class with `get_runtime_cls(config.runtime)`, and passes `plugins=agent_cls.sandbox_plugins`. Returns a runtime that is *not yet connected*. |
| `AgentSession._create_runtime()` | `openhands/server/session/agent_session.py` | Used by the web server. Also passes user secrets as `env_vars`, a `status_callback`, and `headless_mode=False` (which enables the VSCode plugin). Then calls `connect()`, `clone_or_init_repo()`, `maybe_run_setup_script()`, `maybe_setup_git_hooks()`. |
| CLI | `openhands/cli/main.py` | Calls `runtime.connect()` and loads microagents with `get_microagents_from_selected_repo(None)`. |

The lifecycle after construction is covered in [Runtime Base and Lifecycle](8.1-Runtime-Base-and-Lifecycle.md). See also [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md) and [Entry Points and Running Modes](1.2-Entry-Points-and-Running-Modes.md).

## Runtime status reporting

`openhands/runtime/runtime_status.py` defines `RuntimeStatus`, an `Enum` whose values are i18n keys displayed by the frontend. Runtimes report status through `Runtime.set_runtime_status()`, which stores it in `self.runtime_status` and calls the optional `status_callback(level, status, msg)` supplied by the session.

| Value | Typical emitter |
|-------|-----------------|
| `STOPPED` | Session/conversation manager |
| `BUILDING_RUNTIME` | `DockerRuntime.maybe_build_runtime_container_image()`, `RemoteRuntime._build_runtime()` |
| `STARTING_RUNTIME` | `connect()` of every runtime |
| `RUNTIME_STARTED` | `DockerRuntime.init_container()`, `CLIRuntime.connect()` |
| `SETTING_UP_WORKSPACE` | `clone_or_init_repo()`, `maybe_run_setup_script()` |
| `SETTING_UP_GIT_HOOKS` | `maybe_setup_git_hooks()` |
| `READY` | End of `connect()` |
| `ERROR`, `ERROR_RUNTIME_DISCONNECTED` | `Runtime._handle_action()` on exceptions; `KubernetesRuntime.connect()` |
| `ERROR_LLM_*`, `LLM_RETRY`, `AGENT_RATE_LIMITED_STOPPED_MESSAGE` | Not runtime-specific; used by the controller/session for LLM errors |
| `GIT_PROVIDER_AUTHENTICATION_ERROR`, `ERROR_MEMORY` | Session-level errors |

## Action-to-method mapping

The runtime dispatches by the action's `action` string, which equals a method name on the runtime (see [Actions](3.1-Actions.md)):

| Action class | `action` value / method | Observation |
|--------------|-------------------------|-------------|
| `CmdRunAction` | `run` | `CmdOutputObservation` |
| `IPythonRunCellAction` | `run_ipython` | `IPythonRunCellObservation` |
| `FileReadAction` | `read` | `FileReadObservation` |
| `FileWriteAction` | `write` | `FileWriteObservation` |
| `FileEditAction` | `edit` | `FileEditObservation` |
| `BrowseURLAction` | `browse` | `BrowserOutputObservation` |
| `BrowseInteractiveAction` | `browse_interactive` | `BrowserOutputObservation` / `FileDownloadObservation` |
| `MCPAction` | `call_tool_mcp` (async, special-cased) | `MCPObservation` |
| `AgentThinkAction` (not runnable) | handled in `run_action` | `AgentThinkObservation` |
| `TaskTrackingAction` (not runnable) | handled in `run_action` | `TaskTrackingObservation` |

## Key configuration knobs

Runtime behaviour is driven mostly by the `[sandbox]` section (`SandboxConfig` in `openhands/core/config/sandbox_config.py`) plus a few top-level keys. Full details are in [Runtime Implementations](8.3-Runtime-Implementations.md) and the [Configuration Reference](17.1-Configuration-Reference.md).

| Key | Default | Effect |
|-----|---------|--------|
| `runtime` | `docker` | Which runtime class to use |
| `sandbox.base_container_image` | `nikolaik/python-nodejs:python3.12-nodejs22` | Base image the runtime image is built from |
| `sandbox.runtime_container_image` | `None` | Prebuilt runtime image; skips building |
| `sandbox.timeout` | `120` | Default hard timeout for actions without one |
| `sandbox.keep_runtime_alive` | `False` | Do not stop the sandbox on `close()` |
| `sandbox.runtime_startup_env_vars` | `{}` | Env vars injected at sandbox start |
| `enable_browser` | `True` | Start BrowserGym in the sandbox and install Playwright in the image |
| `run_as_openhands` | `True` | Run the action server as `openhands` (UID 1000) rather than `root` |
| `workspace_mount_path_in_sandbox` | `/workspace` | Workspace path inside the sandbox |

## Interactions with other components

- **Event stream**: the runtime subscribes as `EventStreamSubscriber.RUNTIME` and writes observations back with `event_stream.add_event()`. See [Event Stream and Storage](3.3-Event-Stream-and-Storage.md).
- **Agent controller**: never calls the runtime directly for normal actions; it only reads observations. See [Agent Controller](4-Agent-Controller.md).
- **Memory / microagents**: `create_memory()` calls `runtime.get_microagents_from_selected_repo()`, and `Memory.set_runtime_info()` reads `runtime.web_hosts` and `runtime.additional_agent_instructions`. See [Microagents](7.3-Microagents.md).
- **MCP**: `Runtime.get_mcp_config()` and `call_tool_mcp()` connect the agent to MCP servers, including stdio servers proxied inside the sandbox. See [MCP Integration](9-MCP-Integration.md).
- **Security**: the runtime instantiates `config.security.security_analyzer` and exposes it as `runtime.security_analyzer` to the controller. See [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md).
- **Git providers**: `ProviderHandler` supplies authenticated clone URLs and token env vars. See [Git Provider Integrations](13-Git-Provider-Integrations.md).
- **Server UI**: `vscode_url`, `web_hosts`, `get_git_changes()`, `get_git_diff()`, `list_files()` and `copy_from()` back the conversation REST routes. See [Application and REST Routes](11.1-Application-and-REST-Routes.md).

## Extension points

- Subclass `Runtime` (or, more usually, `ActionExecutionClient`) and select it via `runtime = "<module.Class>"`; see [Extension Points](20-Extension-Points.md).
- Drop a package into `third_party/runtime/impl/<name>/<name>_runtime.py` to have it auto-registered under `<name>`.
- Override `Runtime.setup()` / `Runtime.teardown()` class methods for one-time, per-process environment preparation (e.g. `LocalRuntime.setup()` pre-starts warm servers).
- Add a new `Plugin`/`PluginRequirement` pair and register it in `ALL_PLUGINS`; see [Runtime Plugins](8.5-Runtime-Plugins.md).
