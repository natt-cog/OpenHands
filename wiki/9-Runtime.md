9-Runtime

# Runtime

The **Runtime** is the layer that turns agent `Action`s into real side effects — shell commands, file reads/writes/edits, IPython cells, browser interactions and MCP tool calls — and turns the results back into `Observation`s on the event stream. It is the sandbox boundary of OpenHands: the agent never touches the host directly; it emits actions, and a `Runtime` implementation decides *where* and *how* they run (a Docker container, a remote sandbox API, a Kubernetes pod, a local subprocess, or directly on the user's machine).

This page gives the overview. Details live in the subpages:

| Subpage | Covers |
|---|---|
| [9.1 Runtime Implementations](9.1-Runtime-Implementations.md) | `ActionExecutionClient`, `DockerRuntime`, `RemoteRuntime`, `LocalRuntime`, `KubernetesRuntime`, `CLIRuntime`, third-party runtimes, lifecycle and config |
| [9.2 Action Execution Server, Plugins and Browser](9.2-Action-Execution-Server-Plugins-and-Browser.md) | The in-sandbox HTTP server (`openhands/runtime/action_execution_server.py`), plugins (Jupyter, VSCode, agent skills), `BrowserEnv` |
| [9.3 Runtime Image Builder](9.3-Runtime-Image-Builder.md) | `openhands/runtime/builder/` and `openhands/runtime/utils/runtime_build.py`: building the sandbox image from a base image |

## Responsibilities

The abstract base class `Runtime` (`openhands/runtime/base.py`) defines the contract. Its docstring calls it "an extension point in OpenHands that allows applications to customize how agents interact with the external environment". A runtime is responsible for:

- **Subscribing to the event stream** as `EventStreamSubscriber.RUNTIME` and executing every incoming `Action` (`on_event` → `_handle_action`).
- **Dispatching actions** to typed handler methods (`run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`, `call_tool_mcp`) via `run_action`.
- **Publishing observations** back to the event stream, linked to the originating action (`observation._cause = event.id`, `tool_call_metadata` copied over).
- **Environment setup**: exporting env vars (`add_env_vars`, `setup_initial_env`), git identity (`_setup_git_config`), cloning the selected repository (`clone_or_init_repo`), running `.openhands/setup.sh` (`maybe_run_setup_script`) and installing `.openhands/pre-commit.sh` as a git hook (`maybe_setup_git_hooks`).
- **Loading microagents** from the workspace, the repo's `.openhands/microagents`, the legacy `.openhands_instructions` file and org-level `.openhands` (or `openhands-config` on GitLab) repositories (`get_microagents_from_selected_repo`, `get_microagents_from_org_or_user`). See [Microagents](8.1-Microagents.md).
- **File transfer**: `copy_to`, `copy_from` (zip download), `list_files`.
- **Git inspection** for the UI: `get_git_changes`, `get_git_diff`, `get_workspace_branch` through `GitHandler` (`openhands/runtime/utils/git_handler.py`).
- **Exposing endpoints**: `vscode_url`, `web_hosts` (app ports the agent can serve on), `session_api_key`.
- **Status reporting** through `set_runtime_status()` and the `status_callback`, using the `RuntimeStatus` enum.
- **Lifecycle**: `connect()` (async, abstract), `close()`, class-level `setup()`/`teardown()` and `delete(conversation_id)`.

## Architecture overview

```mermaid
flowchart LR
    subgraph Backend["OpenHands backend process"]
        AC["AgentController"]
        ES["EventStream"]
        RT["Runtime (base.py)"]
        AEC["ActionExecutionClient"]
        CLI["CLIRuntime"]
    end
    subgraph Sandbox["Sandbox (container / pod / process)"]
        AES["action_execution_server.py<br/>ActionExecutor"]
        BASH["bash / tmux session"]
        JUP["Jupyter plugin"]
        VS["VSCode plugin"]
        BR["BrowserEnv"]
        MCPR["MCP proxy /mcp/sse"]
    end
    HOST["Host shell + filesystem"]

    AC -- "Action" --> ES
    ES -- "on_event()" --> RT
    RT --> AEC
    RT --> CLI
    AEC -- "HTTP POST /execute_action" --> AES
    AES --> BASH
    AES --> JUP
    AES --> BR
    AES --> VS
    AES --> MCPR
    CLI -- "subprocess / OHEditor" --> HOST
    RT -- "Observation" --> ES
    ES -- "Observation" --> AC
```

Two families of implementations exist:

1. **HTTP client runtimes** — subclasses of `ActionExecutionClient` (`openhands/runtime/impl/action_execution/action_execution_client.py`): `DockerRuntime`, `RemoteRuntime`, `LocalRuntime`, `KubernetesRuntime`, plus the third-party runtimes. They start (or attach to) an *action execution server* somewhere and forward each action as JSON over HTTP. They differ only in how the server is provisioned and reached.
2. **In-process runtime** — `CLIRuntime` (`openhands/runtime/impl/cli/cli_runtime.py`) subclasses `Runtime` directly, running commands with `subprocess` (or a PowerShell session on Windows) and editing files with `OHEditor`, without any server or sandbox.

## Class hierarchy

```mermaid
classDiagram
    class FileEditRuntimeMixin {
        +llm_based_edit(action)
    }
    class Runtime {
        <<abstract>>
        +sid
        +config
        +event_stream
        +plugins
        +connect()*
        +run(action)*
        +run_ipython(action)*
        +read(action)*
        +write(action)*
        +edit(action)*
        +browse(action)*
        +browse_interactive(action)*
        +call_tool_mcp(action)*
        +copy_to()* 
        +copy_from()*
        +list_files()*
        +get_mcp_config()*
        +run_action(action)
        +on_event(event)
        +close()
        +setup(config)$
        +teardown(config)$
        +delete(conversation_id)$
    }
    class ActionExecutionClient {
        +action_execution_server_url
        +send_action_for_execution(action)
        +check_if_alive()
    }
    class DockerRuntime
    class RemoteRuntime
    class LocalRuntime
    class KubernetesRuntime
    class CLIRuntime
    FileEditRuntimeMixin <|-- Runtime
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- KubernetesRuntime
```

`FileEditRuntimeMixin` (`openhands/runtime/utils/edit.py`) adds LLM-based "draft editor" editing: when `enable_llm_editor` is set on the agent config, it obtains a `draft_editor_llm` from the `LLMRegistry` using the `draft_editor` LLM config, and `ActionExecutionClient.send_action_for_execution` routes `FileEditAction`s with `impl_source == FileEditSource.LLM_BASED_EDIT` to `llm_based_edit()` instead of the server.

## Runtime selection and registry

`openhands/runtime/__init__.py` holds the registry and the `get_runtime_cls(name)` resolver. The name comes from the `runtime` key of `OpenHandsConfig` (`[core] runtime`, default `'docker'`).

| `runtime` value | Class |
|---|---|
| `docker`, `eventstream` (legacy alias) | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | Third-party runtimes discovered under `third_party/runtime/impl/` (if their optional dependencies are installed) |
| any dotted path, e.g. `app.my.CustomRuntime` | Resolved with `get_impl(Runtime, name)` from `openhands/utils/import_utils.py` |

Third-party discovery iterates the packages of `third_party.runtime.impl` with `pkgutil.iter_modules`, imports `third_party.runtime.impl.<name>.<name>_runtime` and looks for a class named `<NAME>Runtime` or `<Name>Runtime`. An `ImportError` (dependency not installed) is silently skipped; other errors are logged as warnings. An unknown name raises `ValueError('Runtime ... not supported, known are: ...')`.

## Who creates runtimes

| Caller | File | Notes |
|---|---|---|
| `create_runtime()` | `openhands/core/setup.py` | Used by headless/CLI/evaluation entry points; builds an `EventStream`, gets plugins from `agent_cls.sandbox_plugins`, returns an unconnected runtime. |
| `AgentSession._create_runtime()` | `openhands/server/session/agent_session.py` | Web server path; merges custom secrets and provider tokens into `env_vars`, passes `status_callback`, then calls `connect()`, `clone_or_init_repo()`, `maybe_run_setup_script()`, `maybe_setup_git_hooks()`. |
| `ServerConversation` | `openhands/server/session/conversation.py` | Creates a runtime with `attach_to_existing=True` to inspect an already-running sandbox (files, git) without starting a new one. |
| `StandaloneConversationManager` / `DockerNestedConversationManager` | `openhands/server/conversation_manager/` | Call class-level `setup(config)` on start and `teardown(config)` on exit; the nested manager drives `DockerRuntime` directly. |
| `manage_conversations` routes | `openhands/server/routes/manage_conversations.py` | Call `runtime_cls.delete(conversation_id)` when a conversation is deleted. |
| CLI | `openhands/cli/main.py` | Calls `get_runtime_cls(config.runtime).setup(config)` / `.teardown(config)`. |

See [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md) and [Core Execution Loop](2.1-Core-Execution-Loop.md).

## Action handling flow

```mermaid
sequenceDiagram
    participant C as AgentController
    participant ES as EventStream
    participant R as Runtime
    participant P as ProviderHandler
    participant S as Sandbox / host

    C->>ES: add_event(CmdRunAction)
    ES->>R: on_event(action)
    R->>R: _handle_action(): set_hard_timeout(sandbox.timeout) if none
    R->>P: _export_latest_git_provider_tokens()
    alt MCPAction
        R->>S: call_tool_mcp(action)
    else other action
        R->>R: run_action(action) via call_sync_from_async
        R->>S: getattr(self, action.action)(action)
    end
    S-->>R: Observation
    R->>R: obs._cause = action.id, copy tool_call_metadata
    alt NullObservation
        R-->>R: dropped
    else
        R->>ES: add_event(observation, source)
    end
    ES-->>C: on_event(observation)
```

Key rules in `run_action()`:

- Non-runnable actions: `AgentThinkAction` → `AgentThinkObservation('Your thought has been logged.')`; `TaskTrackingAction` is handled in the backend by writing/reading `TASKS.md` in the conversation directory (`get_conversation_dir`) of the event stream's `file_store`; all others → `NullObservation`.
- Actions in `ActionConfirmationStatus.AWAITING_CONFIRMATION` return `NullObservation` (nothing runs until the user confirms); `REJECTED` returns `UserRejectObservation`.
- Unknown action types or handlers the runtime lacks yield `ErrorObservation`.

Error handling in `_handle_action()`: `PermissionError` becomes an `ErrorObservation` so the agent can continue; `httpx.NetworkError` / `AgentRuntimeDisconnectedError` set `RuntimeStatus.ERROR_RUNTIME_DISCONNECTED`; any other exception sets `RuntimeStatus.ERROR`. In both failure cases no observation is emitted — the controller reacts to the status change. See [Agent Controller](4-Agent-Controller.md) and [Actions and Observations](5.1-Actions-and-Observations.md).

## Runtime lifecycle and status

`RuntimeStatus` (`openhands/runtime/runtime_status.py`) values are i18n keys (e.g. `'STATUS$READY'`) that the frontend renders directly.

```mermaid
stateDiagram-v2
    [*] --> BUILDING_RUNTIME: image missing (Docker/Remote)
    [*] --> STARTING_RUNTIME: connect()
    BUILDING_RUNTIME --> STARTING_RUNTIME
    STARTING_RUNTIME --> RUNTIME_STARTED: container/process launched
    RUNTIME_STARTED --> READY: wait_until_alive + setup_initial_env
    STARTING_RUNTIME --> READY
    READY --> SETTING_UP_WORKSPACE: clone_or_init_repo / setup.sh
    SETTING_UP_WORKSPACE --> SETTING_UP_GIT_HOOKS: pre-commit.sh found
    SETTING_UP_WORKSPACE --> READY
    SETTING_UP_GIT_HOOKS --> READY
    READY --> ERROR_RUNTIME_DISCONNECTED: network error / container gone
    READY --> ERROR: unexpected exception
    READY --> STOPPED: close()
```

| Group | Values |
|---|---|
| Lifecycle | `STOPPED`, `BUILDING_RUNTIME`, `STARTING_RUNTIME`, `RUNTIME_STARTED`, `SETTING_UP_WORKSPACE`, `SETTING_UP_GIT_HOOKS`, `READY` |
| Runtime errors | `ERROR`, `ERROR_RUNTIME_DISCONNECTED`, `ERROR_MEMORY` |
| LLM errors (shared enum) | `ERROR_LLM_AUTHENTICATION`, `ERROR_LLM_SERVICE_UNAVAILABLE`, `ERROR_LLM_INTERNAL_SERVER_ERROR`, `ERROR_LLM_OUT_OF_CREDITS`, `ERROR_LLM_CONTENT_POLICY_VIOLATION`, `LLM_RETRY`, `AGENT_RATE_LIMITED_STOPPED_MESSAGE` |
| Integration errors | `GIT_PROVIDER_AUTHENTICATION_ERROR` |

The enum is reused beyond the runtime (the agent session reports LLM failures with it).

## Environment variables and secrets

At construction, `Runtime.__init__` builds `initial_env_vars` from:

1. Every host env var prefixed `SANDBOX_ENV_` (prefix stripped) — `_default_env_vars()`; plus `ENABLE_AUTO_LINT=true` when `sandbox.enable_auto_lint` is set.
2. The `env_vars` constructor argument (custom secrets from the server).
3. Git provider tokens exported by `ProviderHandler.get_env_vars()` (e.g. `GITHUB_TOKEN`).

`setup_initial_env()` (skipped when `attach_to_existing`) calls `add_env_vars()` with these and with `sandbox.runtime_startup_env_vars`, then `_setup_git_config()` with `git_user_name`/`git_user_email` (skipped for the `cli` runtime to preserve the user's own git config). `add_env_vars()` uppercases keys, sets them in IPython if a `JupyterRequirement` plugin is present, then `export`s them in bash and appends them to `~/.bashrc` (PowerShell `$env:` on Windows). Before each action, `_export_latest_git_provider_tokens()` detects provider-token references in the command and refreshes the tokens, so long sessions do not run with expired credentials. See [Authentication, Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md) and [Git Provider Integrations](12-Git-Provider-Integrations.md).

If `security.security_analyzer` is configured, the runtime instantiates the analyzer class from `openhands.security.options.SecurityAnalyzers` and exposes it as `runtime.security_analyzer` ([Security Analyzers](14-Security-Analyzers.md)).

## MCP integration

`get_mcp_config()` is abstract. For HTTP runtimes, `ActionExecutionClient.get_mcp_config()` pushes any new stdio MCP servers to the sandbox via `POST /update_mcp_server` and, when at least one stdio server is registered, appends the sandbox itself as an SSE server at `<server_url>/mcp/sse` authenticated with `session_api_key`. `call_tool_mcp()` creates MCP clients with `openhands.mcp.utils.create_mcp_clients` and calls `call_tool_mcp`. MCP is disabled on Windows. `CLIRuntime` mutates `config.mcp` directly and also passes stdio servers to the MCP client. See [MCP Integration](13-MCP-Integration.md).

## Configuration summary

The most relevant keys (full details in [9.1](9.1-Runtime-Implementations.md) and [LLM, Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md)):

| Key | Default | Purpose |
|---|---|---|
| `[core] runtime` | `docker` | Which runtime class to use |
| `[sandbox] timeout` | `120` | Default hard timeout (s) applied to actions without one |
| `[sandbox] base_container_image` / `runtime_container_image` | — / `None` | Base image to build from, or a prebuilt runtime image |
| `[sandbox] keep_runtime_alive` | `false` | Leave sandbox running on `close()` |
| `[sandbox] runtime_startup_env_vars` | `{}` | Env vars injected at launch |
| `[sandbox] enable_auto_lint` | `false` | Sets `ENABLE_AUTO_LINT` in the sandbox |
| `[core] workspace_mount_path_in_sandbox` | `/workspace` | Workspace root inside the sandbox (`Runtime.workspace_root`) |
| `[core] init_git_in_empty_workspace` | `false` | `git init` when no repository is selected |
| `[core] enable_browser` | `true` | Passed as `--no-enable-browser` to the server when false |
| `SANDBOX_ENV_*` (env) | — | Forwarded into the sandbox |

## Extension points

- **Custom runtime**: subclass `Runtime` (or `ActionExecutionClient` if you can host the action execution server) and set `runtime = "your.module.YourRuntime"`. Implement `connect`, the action handlers, `copy_to`/`copy_from`/`list_files`, `get_mcp_config`, `call_tool_mcp`.
- **Third-party package**: add `third_party/runtime/impl/<name>/<name>_runtime.py` exposing `<NAME>Runtime` or `<Name>Runtime`; it becomes selectable as `runtime = "<name>"`.
- **Class hooks**: `setup()`/`teardown()` for process-wide initialisation (e.g. `LocalRuntime` warm servers), `delete()` for per-conversation cleanup.
- **Overridable properties**: `additional_agent_instructions` (appended to agent instructions; `CLIRuntime` uses it), `subscribe_to_shell_stream()` (live shell output; `CLIRuntime` implements it), `vscode_url`, `web_hosts`.
- **Plugins**: `PluginRequirement`s from `Agent.sandbox_plugins` are passed in; `VSCodeRequirement` is appended automatically when not `headless_mode`. See [9.2](9.2-Action-Execution-Server-Plugins-and-Browser.md) and [Extension Points](20-Extension-Points.md).

## Key source files

| Path | Contents |
|---|---|
| `openhands/runtime/base.py` | `Runtime` abstract base class, action dispatch, env/git/microagent setup |
| `openhands/runtime/__init__.py` | Runtime registry, third-party discovery, `get_runtime_cls()` |
| `openhands/runtime/runtime_status.py` | `RuntimeStatus` enum |
| `openhands/runtime/impl/action_execution/action_execution_client.py` | `ActionExecutionClient` HTTP client base |
| `openhands/runtime/impl/docker/`, `remote/`, `local/`, `kubernetes/`, `cli/` | Concrete runtimes ([9.1](9.1-Runtime-Implementations.md)) |
| `openhands/runtime/action_execution_server.py` | In-sandbox server ([9.2](9.2-Action-Execution-Server-Plugins-and-Browser.md)) |
| `openhands/runtime/builder/`, `openhands/runtime/utils/runtime_build.py` | Image building ([9.3](9.3-Runtime-Image-Builder.md)) |
| `openhands/runtime/utils/edit.py` | `FileEditRuntimeMixin` |
| `openhands/runtime/utils/git_handler.py` | `GitHandler` used for git changes/diff/branch |
| `openhands/core/setup.py` | `create_runtime()` |
| `openhands/server/session/agent_session.py` | Server-side runtime creation and workspace setup |
| `third_party/runtime/impl/` | Daytona, E2B, Modal, Runloop runtimes |
