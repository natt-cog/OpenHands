1-Overview

# Overview

OpenHands (formerly OpenDevin) is a platform for AI software-development agents. In the project's own words (`README.md`), "OpenHands agents can do anything a human developer can: modify code, run commands, browse the web, call APIs". The repository holds:

- the Python backend package `openhands-ai` (folder `openhands/`),
- a React web UI (`frontend/`) and a reusable component library (`openhands-ui/`),
- a terminal UI / launcher (`openhands/cli/`),
- sandbox container definitions (`containers/`) and a runtime image builder,
- a GitHub issue resolver (`openhands/resolver/`),
- a benchmark harness (`evaluation/`),
- a source-available enterprise / SaaS server layered on top of the open-source code (`enterprise/`).

This page explains what the system does, its main parts, and the ways to run it. Later pages cover each subsystem in depth.

## What OpenHands does

A user gives OpenHands a task in natural language, through the web UI, the CLI or headless mode. An **Agent** (by default `CodeActAgent`) calls an **LLM** and turns the reply into **Actions**: run a shell command, edit a file, browse a page, call an MCP tool, send a message, and so on. A **Runtime**, usually a Docker sandbox, executes each Action and sends back an **Observation**. All Actions and Observations are **Events** on a per-session **EventStream**. The **AgentController** listens to that stream, keeps track of **State** (iterations, budget, history, metrics) and moves the agent forward one step at a time until it reaches a terminal state.

`openhands/README.md` describes the loop this way:

```python
while True:
  prompt = agent.generate_prompt(state)
  response = llm.completion(prompt)
  action = agent.parse_response(response)
  observation = runtime.run(action)
  state = state.update(action, observation)
```

In the real code this exchange goes through the EventStream instead of direct calls (see [Core Execution Loop](2.1-Core-Execution-Loop.md)).

## High-level component map

```mermaid
flowchart TB
    subgraph Clients
        UI["Web UI (frontend/)"]
        CLI["CLI / TUI (openhands/cli)"]
        Headless["Headless (openhands/core/main.py)"]
        Resolver["Issue Resolver (openhands/resolver)"]
        Eval["Evaluation (evaluation/)"]
    end

    subgraph Server["Server (openhands/server)"]
        API["FastAPI app + Socket.IO (listen.py)"]
        CM["ConversationManager"]
        Sess["Session / AgentSession"]
    end

    subgraph Core["Agent core"]
        Ctrl["AgentController (openhands/controller)"]
        Agent["Agent (openhands/agenthub)"]
        LLM["LLM / LLMRegistry (openhands/llm)"]
        Mem["Memory + Condenser (openhands/memory)"]
        ES["EventStream (openhands/events)"]
    end

    subgraph Exec["Execution"]
        RT["Runtime (openhands/runtime)"]
        AES["Action Execution Server (in sandbox)"]
    end

    Store["Storage (openhands/storage)"]
    Git["Git providers (openhands/integrations)"]
    MCP["MCP (openhands/mcp)"]
    Sec["Security analyzers (openhands/security)"]

    UI --> API
    API --> CM --> Sess
    Sess --> Ctrl
    CLI --> Ctrl
    Headless --> Ctrl
    Resolver --> Ctrl
    Eval --> Ctrl
    Ctrl <--> ES
    Ctrl --> Agent --> LLM
    Mem <--> ES
    Agent --> Mem
    ES <--> RT
    RT --> AES
    ES --> Store
    RT --> Git
    Agent --> MCP
    Ctrl --> Sec
```

| Component | Main location | Role | Wiki page |
|---|---|---|---|
| Configuration | `openhands/core/config/` | `OpenHandsConfig`, `LLMConfig`, `AgentConfig`, `SandboxConfig`, TOML/env/CLI loading | [Configuration System](3-Configuration-System.md) |
| Agent Controller | `openhands/controller/` | `AgentController`, `State`, stuck detection, replay | [Agent Controller](4-Agent-Controller.md) |
| Events | `openhands/events/` | `EventStream`, Actions, Observations, serialization | [Event System](5-Event-System.md) |
| Agents | `openhands/agenthub/` | `CodeActAgent`, `BrowsingAgent`, `ReadOnlyAgent`, `LocAgent`, ... | [Agents](6-Agents.md) |
| LLM layer | `openhands/llm/` | LiteLLM wrapper, function-calling conversion, retries, metrics | [LLM Layer](7-LLM-Layer.md) |
| Memory | `openhands/memory/`, `openhands/microagent/` | conversation memory, condensers, microagents | [Memory and Context Condensation](8-Memory-and-Context-Condensation.md) |
| Runtime | `openhands/runtime/` | sandbox backends, action execution server, plugins, image builder | [Runtime](9-Runtime.md) |
| Server | `openhands/server/` | REST + WebSocket API, conversation manager, sessions | [Server](10-Server.md) |
| Storage | `openhands/storage/` | file stores (local, memory, S3, GCS), settings/secrets/conversation stores | [Storage](11-Storage.md) |
| Git integrations | `openhands/integrations/` | GitHub, GitLab, Bitbucket services | [Git Provider Integrations](12-Git-Provider-Integrations.md) |
| MCP | `openhands/mcp/`, `openhands/runtime/mcp/` | MCP clients and tools | [MCP Integration](13-MCP-Integration.md) |
| Security | `openhands/security/` | security analyzers, confirmation mode | [Security Analyzers](14-Security-Analyzers.md) |
| CLI | `openhands/cli/` | `openhands` entry point, TUI, `serve` launcher | [CLI](15-CLI.md) |
| Frontend | `frontend/`, `openhands-ui/` | React Router app, `@openhands/ui` components | [Frontend](16-Frontend.md) |
| Resolver | `openhands/resolver/` | fix GitHub/GitLab issues and open PRs | [Issue Resolver](17-Issue-Resolver.md) |
| Evaluation | `evaluation/` | SWE-bench, WebArena, GAIA and other benchmarks | [Evaluation Framework](18-Evaluation-Framework.md) |
| Enterprise | `enterprise/` | SaaS server (auth, billing, integrations) | [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md) |

For how these parts depend on each other, see [System Architecture](2-System-Architecture.md).

## Entry points

The repository has several ways to start an agent. They share the same core objects: config, `LLMRegistry`, `Agent`, `Runtime`, `Memory`, `AgentController`.

| Entry point | Code | How to start it | Notes |
|---|---|---|---|
| `openhands` console script | `openhands/cli/entry.py` → `main()` | `uvx --python 3.12 --from openhands-ai openhands` | Registered in `pyproject.toml` under `[tool.poetry.scripts]`. With no subcommand it inserts `cli`. |
| `openhands serve` | `openhands/cli/gui_launcher.py` → `launch_gui_server()` | `openhands serve [--mount-cwd] [--gpu]` | Pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik` and runs the `openhands:<version>` app image on port 3000. |
| `openhands cli` | `openhands/cli/main.py` → `run_cli_command()` | `openhands` / `openhands cli` | Interactive terminal UI built on prompt-toolkit. |
| Web server (ASGI) | `openhands/server/listen.py` → `app` | `uvicorn openhands.server.listen:app` or `python -m openhands.server` | Wraps the FastAPI app in `socketio.ASGIApp`. Serves `./frontend/build` when `SERVE_FRONTEND` is `true` (the default). |
| Headless | `openhands/core/main.py` → `run_controller()` | `python -m openhands.core.main -t "task"` | Used by scripts and evaluation. Auto-continues unless `--no-auto-continue` is set. |
| Resolver | `openhands/resolver/resolve_issue.py` | `python -m openhands.resolver.resolve_issue ...` | See [Issue Resolver](17-Issue-Resolver.md). |
| Enterprise server | `enterprise/saas_server.py` | `uvicorn saas_server:app` (see `enterprise/Makefile`) | Imports `openhands.server.app` and adds SaaS routes. |

### Fast help path

`openhands/cli/entry.py` calls `handle_fast_commands()` from `openhands/cli/fast_help.py` before anything else. This module builds a small `argparse` parser that only knows `serve` and `cli`. `openhands --help` and `openhands --version` can then answer without importing the whole package (the module docstring cites issue #10698, where `--help` took about 20 seconds).

## Headless run: end-to-end flow

`openhands/core/main.py` shows the full lifecycle in its simplest form. The server's `AgentSession` does the same steps with more bookkeeping (see [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md)).

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Main as "core/main.py"
    participant Cfg as "core/config"
    participant Setup as "core/setup.py"
    participant RT as Runtime
    participant Mem as Memory
    participant Ctrl as AgentController
    participant ES as EventStream

    User->>Main: python -m openhands.core.main -t "task"
    Main->>Cfg: parse_arguments() / setup_config_from_args()
    Main->>Main: read_task() -> MessageAction
    Main->>Main: generate_sid(config, args.name)
    Main->>Setup: create_registry_and_conversation_stats()
    Main->>Setup: create_agent(config, llm_registry)
    Main->>Setup: create_runtime(config, ...)
    Setup-->>Main: Runtime (with its EventStream)
    Main->>RT: connect()
    opt sandbox.selected_repo set
        Main->>Setup: initialize_repository_for_runtime()
    end
    Main->>Setup: create_memory(runtime, event_stream, ...)
    opt agent.config.enable_mcp
        Main->>Main: add_mcp_tools_to_agent()
    end
    Main->>Setup: create_controller(agent, runtime, config, ...)
    Main->>ES: add_event(initial MessageAction, USER)
    Main->>ES: subscribe(MAIN, on_event)
    Main->>Main: run_agent_until_done(controller, runtime, memory, end_states)
    loop until FINISHED / REJECTED / ERROR / PAUSED / STOPPED
        Ctrl->>ES: Actions
        ES->>RT: execute Action
        RT->>ES: Observation
        ES->>Ctrl: on_event
    end
    Main->>Main: save state, controller.close(), save trajectory
```

Details from `run_controller()`:

- **Session id.** `generate_sid()` in `openhands/core/setup.py` hashes the session name together with `jwt_secret` (SHA-256) and cuts the result to 32 characters, so Kubernetes resource names stay under 63 characters.
- **Git tokens.** `get_provider_tokens()` reads `GITHUB_TOKEN`, `GITLAB_TOKEN` and `BITBUCKET_TOKEN` from the environment.
- **MCP.** When `agent.config.enable_mcp` is true, the default OpenHands MCP stdio server from `OpenHandsMCPConfigImpl.create_default_mcp_server_config(config.mcp_host, ...)` is added to `runtime.config.mcp.stdio_servers` before `add_mcp_tools_to_agent()` runs.
- **Replay.** If `replay_trajectory_path` is set, `load_replay_log()` uses `ReplayManager.get_replay_events()`. The first event must be a `MessageAction` and becomes the initial action.
- **Resuming after an error.** If the restored `State` has `last_error`, a "Let's get back on track..." `MessageAction` is sent instead of the original task.
- **Answering "awaiting user input".** When an `AgentStateChangedObservation` reports `AWAITING_USER_INPUT`, `on_event` sends `/exit` (if `exit_on_message`), or the result of `fake_user_response_fn`, or reads from stdin with `read_input()`. The default `auto_continue_response()` tells the agent to keep going and never ask for a human response.
- **Shutdown.** If `file_store` is not `memory`, `State.save_to_session()` persists the state. If `save_trajectory_path` is set, `controller.get_trajectory()` is written as JSON.

`run_agent_until_done()` in `openhands/core/loop.py` attaches one `status_callback` to the runtime, the controller and the memory. On an `error` message it sets `controller.state.last_error` and moves the agent to `AgentState.ERROR`. It then checks the agent state once per second until it reaches one of the end states.

## Key concepts

| Concept | Class / module | Summary |
|---|---|---|
| Event | `openhands/events/event.py` (`Event`) | Base of everything on the stream. Has `id`, `timestamp`, `source` (`EventSource.USER`/`AGENT`/`ENVIRONMENT`), `cause`. |
| Action | `openhands/events/action/` | Something to do: `CmdRunAction`, `FileEditAction`, `BrowseInteractiveAction`, `MessageAction`, `AgentFinishAction`, ... |
| Observation | `openhands/events/observation/` | The result of an Action: `CmdOutputObservation`, `FileReadObservation`, `ErrorObservation`, `AgentStateChangedObservation`, ... |
| EventStream | `openhands/events/stream.py` | Per-session pub/sub hub stored in a `FileStore`. Subscribers are identified by `EventStreamSubscriber`. |
| Agent | `openhands/controller/agent.py` (`Agent`) | Abstract base. Agents register by name (`Agent.register`) and are looked up with `Agent.get_cls()`. |
| AgentController | `openhands/controller/agent_controller.py` | Runs the step loop and enforces `max_iterations` and `max_budget_per_task`. |
| State | `openhands/controller/state/state.py` | Iteration/budget flags, history, metrics. Can be saved to and restored from a session. |
| Runtime | `openhands/runtime/base.py` (`Runtime`) | Runs Actions. Implementations are chosen by the `runtime` key (`docker`, `remote`, `local`, `kubernetes`, `cli`, plus third-party ones). |
| Memory | `openhands/memory/memory.py` | Adds workspace context and microagent knowledge to the stream. |
| Microagent | `openhands/microagent/`, `microagents/` | Markdown files with prompt extensions, triggered by keywords or always loaded for a repo. |

## Agents registered at import time

`openhands/agenthub/__init__.py` calls `load_dotenv()` and imports each agent package. Each package registers itself on the `Agent` registry: `codeact_agent`, `browsing_agent`, `visualbrowsing_agent`, `readonly_agent`, `loc_agent` and `dummy_agent`. `openhands/core/main.py` imports `openhands.agenthub` for this side effect only. The default agent is `CodeActAgent` (`OH_DEFAULT_AGENT` in `openhands/core/config/config_utils.py`). Custom agents can be registered from config through `[agent.<Name>] classpath = "..."` (`register_custom_agents()` in `openhands/core/config/utils.py`). See [Agents](6-Agents.md) and [Extension Points](20-Extension-Points.md).

## Runtimes

`openhands/runtime/__init__.py` maps names to runtime classes in `_DEFAULT_RUNTIME_CLASSES`:

| `runtime` value | Class |
|---|---|
| `docker`, `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |

Third-party runtimes (`daytona`, `e2b`, `modal`, `runloop`) are found at import time under `third_party/runtime/impl/` with `pkgutil.iter_modules`. They load only when the optional `third_party_runtimes` extra is installed. The default is `runtime = 'docker'` (`OpenHandsConfig.runtime`). See [Runtime Implementations](9.1-Runtime-Implementations.md).

## Versioning

- The package version is `0.56.0` (`[tool.poetry] version` in `pyproject.toml`). `frontend/package.json` also has `"version": "0.56.0"`.
- `openhands/__init__.py` sets `__version__` with `get_version()`. It tries, in order:
  1. a `version =` line in `pyproject.toml` at the repo root or in `openhands/pyproject.toml` (the wheel copies `pyproject.toml` into the package: `{ include = "pyproject.toml", to = "openhands" }`),
  2. `importlib.metadata.version('openhands_ai')`,
  3. `pkg_resources.get_distribution`,
  4. the string `'unknown'`.
- CI script `.github/scripts/check_version_consistency.py` (run by `lint.yml`) checks that version strings in the docs match.

## Licensing and repository layout

The core is MIT-licensed (`LICENSE`). The `enterprise/` directory uses the Polyform Free Trial License (`enterprise/README.md`). It is excluded from the root pre-commit hooks and has its own `pyproject.toml`, which depends on `openhands-ai = { path = "../", develop = true }`. For a guided tour of every top-level folder see [Repository Structure](1.1-Repository-Structure.md). To build and run from source see [Development Setup and Build](1.2-Development-Setup-and-Build.md).

## Where to go next

- [System Architecture](2-System-Architecture.md) for how the components depend on each other.
- [Core Execution Loop](2.1-Core-Execution-Loop.md) for the step-by-step event flow.
- [Configuration System](3-Configuration-System.md) for `config.toml`, environment variables and precedence.
- [Deployment](22-Deployment.md) for Docker images, Kubernetes and the SaaS setup.

## Key source files

| File | What it contains |
|---|---|
| `README.md` | Project description, local run options (uvx launcher, Docker) |
| `openhands/README.md` | Backend architecture summary and pseudocode loop |
| `openhands/__init__.py` | `__package_name__ = 'openhands_ai'`, `get_version()`, `__version__` |
| `openhands/cli/entry.py` | `openhands` console script `main()` with `serve` / `cli` subcommands |
| `openhands/cli/fast_help.py` | Lightweight parser for `--help` / `--version` |
| `openhands/core/main.py` | Headless `run_controller()`, `auto_continue_response()`, `load_replay_log()` |
| `openhands/core/setup.py` | `create_runtime`, `create_agent`, `create_memory`, `create_controller`, `generate_sid`, `get_provider_tokens` |
| `openhands/core/loop.py` | `run_agent_until_done()` |
| `openhands/server/listen.py` | ASGI `app` (FastAPI + Socket.IO + static frontend) |
| `openhands/agenthub/__init__.py` | Imports and registers the built-in agents |
| `openhands/runtime/__init__.py` | Runtime name → class registry, third-party discovery |
| `pyproject.toml` | Package metadata, dependencies, extras, scripts |
