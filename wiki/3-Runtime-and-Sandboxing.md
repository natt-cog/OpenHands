3-Runtime & Sandboxing
# Runtime & Sandboxing

The **runtime** is where agent actions actually run: shell commands, Python cells, file reads/edits, browser actions and MCP tool calls. `openhands/runtime/` defines the abstract `Runtime`, several implementations (Docker, remote, Kubernetes, local, CLI, third-party), the in-sandbox **action execution server**, the runtime image builder, and plugins.

## Big picture

```mermaid
graph LR
    subgraph Host["OpenHands backend process"]
        ES["EventStream"] -->|"Action (runnable)"| RT["Runtime (e.g. DockerRuntime)"]
        RT -->|Observation| ES
    end
    subgraph Sandbox["Sandbox (container / pod / local process)"]
        AES["action_execution_server.py (FastAPI)"]
        AES --> Bash["BashSession (tmux)"]
        AES --> Jup["Jupyter kernel plugin"]
        AES --> Ed["OH-ACI file editor"]
        AES --> Br["BrowserEnv (BrowserGym + Playwright)"]
        AES --> MCPP["MCP proxy (stdio servers)"]
        AES --> VSC["OpenVSCode server plugin"]
    end
    RT -->|"HTTP POST /execute_action"| AES
    RT -.->|"SSE / SHTTP MCP"| ExtMCP["External MCP servers"]
```

## `Runtime` base class (`runtime/base.py`)

- Constructed with `config`, `event_stream`, `llm_registry`, `sid`, `plugins`, `env_vars`, `status_callback`, `attach_to_existing`, `headless_mode`, `user_id`, `git_provider_tokens`.
- Subscribes to the event stream as `EventStreamSubscriber.RUNTIME`. `on_event()` schedules `_handle_action()` for every runnable `Action`.
- `_handle_action()` sets a default hard timeout (`sandbox.timeout`), refreshes git provider tokens in the sandbox env, dispatches to `call_tool_mcp()` (for `MCPAction`) or `run_action()`, stamps `observation._cause = action.id`, copies `tool_call_metadata`, and publishes the observation. Network errors set `RuntimeStatus.ERROR_RUNTIME_DISCONNECTED`.
- `run_action()` handles non-runnable actions locally (`AgentThinkAction` → `AgentThinkObservation`, `TaskTrackingAction` → writes/reads `TASKS.md` in the conversation directory), enforces confirmation (`UserRejectObservation`), and dispatches by `action.action` to `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`.
- Workspace setup: `setup_initial_env()` (env vars, git config), `clone_or_init_repo()`, `maybe_run_setup_script()` (`.openhands/setup.sh`), `maybe_setup_git_hooks()` (`.openhands/pre-commit.sh`).
- Microagents: `get_microagents_from_selected_repo()` and `get_microagents_from_org_or_user()` (loads the org/user `.openhands` repository).
- Git helpers for the UI: `get_git_changes()`, `get_git_diff()`, `get_workspace_branch()` via `GitHandler`.
- File transfer: `copy_to()`, `copy_from()`, `list_files()`; `vscode_url`, `web_hosts` and `session_api_key` properties.
- `FileEditRuntimeMixin` (`utils/edit.py`) adds the LLM-based edit path with optional linting.
- `security_analyzer` is created from `config.security.security_analyzer`.

## Selection

`get_runtime_cls(name)` (`runtime/__init__.py`) maps `config.runtime`:

| Name | Class |
| --- | --- |
| `docker` (also `eventstream`) | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `local` | `LocalRuntime` |
| `cli` | `CLIRuntime` |
| `daytona`, `e2b`, `modal`, `runloop` | discovered from `third_party/runtime/impl/<name>/<name>_runtime.py` if their dependencies are installed |
| any other string | resolved as a dotted path to a `Runtime` subclass (`get_impl`) |

## Lifecycle

```mermaid
sequenceDiagram
    participant S as Session / main
    participant RT as Runtime
    participant B as RuntimeBuilder
    participant SB as Sandbox
    S->>RT: create (get_runtime_cls(config.runtime))
    S->>RT: await connect()
    RT->>B: build_runtime_image() if no runtime_container_image
    RT->>SB: start container / pod / process with action_execution_server
    RT->>SB: wait_until_alive (GET /alive)
    RT->>SB: setup_initial_env()
    S->>RT: clone_or_init_repo(), maybe_run_setup_script(), get_microagents...
    S->>RT: add_mcp_tools_to_agent (get_mcp_config)
    loop conversation
        RT->>SB: POST /execute_action
    end
    S->>RT: close() (stop or pause, keep_runtime_alive / pause_closed_runtimes)
```

## Subpages

- [Action Execution Protocol](3.1-Action-Execution-Protocol.md)
- [Runtime Implementations](3.2-Runtime-Implementations.md)
- [Runtime Image Building](3.3-Runtime-Image-Building.md)
- [Shell, Editing & Git Utilities](3.4-Shell-Editing-and-Git-Utilities.md)
- [Plugins: Jupyter, VSCode, AgentSkills, Browser](3.5-Plugins-Jupyter-VSCode-AgentSkills-Browser.md)
- [MCP Integration](3.6-MCP-Integration.md)
