2-System Architecture

# System Architecture

This page gives a cross-cutting view of how OpenHands is put together at commit `30604c4`: the main runtime components, how they are wired together for each entry point (headless CLI, interactive CLI, web server), and how data moves between them. The step-by-step mechanics of a single agent iteration are covered in [Core Execution Loop](2.1-Core-Execution-Loop.md).

## Architectural style: everything is an event

OpenHands is built around a single, per-conversation **event stream** (`openhands/events/stream.py`, class `EventStream`). Every component that participates in a conversation is a *subscriber* to this stream and communicates with the others **only** by appending `Action` and `Observation` events to it:

- The **agent controller** (`openhands/controller/agent_controller.py`, `AgentController`) drives the agent: it reacts to user messages and observations, calls `Agent.step(state)` to obtain the next `Action`, and publishes it.
- The **runtime** (`openhands/runtime/base.py`, `Runtime`) executes runnable actions (shell, IPython, file edits, browsing, MCP tool calls) inside a sandbox and publishes the resulting observation.
- **Memory** (`openhands/memory/memory.py`, `Memory`) answers `RecallAction`s with `RecallObservation`s containing workspace context and triggered microagent knowledge.
- **Front-ends** (the web `WebSession`, the interactive CLI, or the headless `run_controller` loop) inject user messages and render events.

No component calls another directly to execute an action. The controller does not invoke the runtime; it publishes an action and waits until an observation whose `cause` equals that action's id comes back through the stream.

```mermaid
flowchart LR
    subgraph FE["Front-ends"]
        UI["Web UI (frontend/)"]
        CLI["CLI (openhands/cli/main.py)"]
        HL["Headless (openhands/core/main.py)"]
    end

    subgraph SRV["Server (openhands/server)"]
        SIO["Socket.IO handlers (listen_socket.py)"]
        CM["ConversationManager"]
        WS["WebSession (session/session.py)"]
        AS["AgentSession (session/agent_session.py)"]
    end

    ES[("EventStream<br/>openhands/events/stream.py")]
    FS[("FileStore<br/>openhands/storage")]

    AC["AgentController<br/>controller/agent_controller.py"]
    AG["Agent (agenthub/*)"]
    LLM["LLM (openhands/llm)"]
    MEM["Memory<br/>memory/memory.py"]
    RT["Runtime<br/>runtime/base.py"]
    SB["Sandbox:<br/>action_execution_server.py"]

    UI -- "oh_user_action / oh_event" --> SIO
    SIO --> CM --> WS --> AS
    AS -- creates --> ES
    AS -- creates --> AC
    AS -- creates --> RT
    AS -- creates --> MEM
    CLI -- "create_* (core/setup.py)" --> ES
    HL -- "create_* (core/setup.py)" --> ES

    AC <-- "subscribe / add_event" --> ES
    RT <-- "subscribe / add_event" --> ES
    MEM <-- "subscribe / add_event" --> ES
    WS <-- "subscribe / add_event" --> ES

    AC -- "step(state)" --> AG
    AG -- completion --> LLM
    RT -- "HTTP /execute_action" --> SB
    ES -- "events/*.json, cache pages" --> FS
    AC -- "agent_state.pkl" --> FS
```

## Main components

| Component | Key files / classes | Responsibility | Detailed page |
|---|---|---|---|
| Configuration | `openhands/core/config/openhands_config.py` (`OpenHandsConfig`), `arg_utils.py`, `utils.py` (`parse_arguments`, `setup_config_from_args`) | Load `config.toml`, env vars and CLI args into typed config objects | [Configuration System](3-Configuration-System.md) |
| Component factory | `openhands/core/setup.py` (`create_agent`, `create_runtime`, `create_memory`, `create_controller`, `generate_sid`, `initialize_repository_for_runtime`) | Build and wire the per-conversation objects for CLI/headless use | this page, [Core Execution Loop](2.1-Core-Execution-Loop.md) |
| Event system | `openhands/events/stream.py` (`EventStream`, `EventStreamSubscriber`), `event_store.py` (`EventStore`), `event.py` (`Event`, `EventSource`) | Ordered, persisted, pub/sub log of actions and observations | [Event System](5-Event-System.md) |
| Agent controller | `openhands/controller/agent_controller.py` (`AgentController`), `state/state.py` (`State`), `state/state_tracker.py` (`StateTracker`), `stuck.py` (`StuckDetector`), `replay.py` (`ReplayManager`) | Agent state machine, step scheduling, limits, delegation, confirmation | [Agent Controller](4-Agent-Controller.md) |
| Agents | `openhands/controller/agent.py` (`Agent` registry), `openhands/agenthub/*` | Turn `State` into the next `Action` via the LLM | [Agents](6-Agents.md) |
| LLM layer | `openhands/llm/*` (`LLM`, `LLMRegistry`) | LiteLLM wrapper, retries, function calling, metrics | [LLM Layer](7-LLM-Layer.md) |
| Memory | `openhands/memory/memory.py` (`Memory`), `openhands/memory/condenser` | Microagent recall and context condensation | [Memory and Context Condensation](8-Memory-and-Context-Condensation.md) |
| Runtime | `openhands/runtime/base.py` (`Runtime`), `openhands/runtime/impl/*`, `action_execution_server.py` | Execute actions in a sandbox, clone repos, load repo microagents | [Runtime](9-Runtime.md) |
| Server | `openhands/server/listen.py`, `listen_socket.py`, `conversation_manager/*`, `session/*`, `routes/*` | FastAPI + Socket.IO app, conversation lifecycle, REST API | [Server](10-Server.md) |
| Storage | `openhands/storage/*` (`get_file_store`, `locations.py`) | File stores for events, state, settings, secrets | [Storage](11-Storage.md) |
| Security | `openhands/security/*` | Risk analysis for confirmation mode | [Security Analyzers](14-Security-Analyzers.md) |
| MCP | `openhands/mcp/*` (`add_mcp_tools_to_agent`) | Expose MCP server tools to the agent | [MCP Integration](13-MCP-Integration.md) |

## Event stream subscribers

`EventStreamSubscriber` (`openhands/events/stream.py`) enumerates the well-known subscriber ids. Each subscription is keyed by `(subscriber_id, callback_id)` and gets its **own single-worker `ThreadPoolExecutor` with its own asyncio loop** (`_init_thread_loop`). A daemon thread (`_run_queue_loop` / `_process_queue`) pops events from an internal `queue.Queue` and submits them to every callback, iterating subscriber ids in sorted order.

| Subscriber id | Registered by | Callback | Purpose |
|---|---|---|---|
| `agent_controller` | `AgentController.__init__` (only if not a delegate) | `AgentController.on_event` | Update history, handle state changes, trigger `_step()` |
| `runtime` | `Runtime.__init__` | `Runtime.on_event` | Execute every `Action` and publish its observation |
| `memory` | `Memory.__init__` | `Memory.on_event` | Answer `RecallAction` with `RecallObservation` |
| `server` | `WebSession.__init__`; also `StandaloneConversationManager._start_agent_loop` (callback id `UPDATED_AT_CALLBACK_ID`) | `WebSession.on_event`; conversation-metadata update callback | Forward events to the browser over Socket.IO; update conversation metadata |
| `main` | `run_controller` in `openhands/core/main.py`; `run_session` in `openhands/cli/main.py` | local `on_event` | Supply user input when the agent awaits it; render in the CLI |
| `openhands_resolver` | issue resolver | – | Resolver integration ([Issue Resolver](17-Issue-Resolver.md)) |
| `test` | tests | – | Test hooks |

Because every subscriber runs on its own thread and loop, callbacks such as `AgentController.on_event`, `Runtime.on_event`, `Memory.on_event` and `WebSession.on_event` are synchronous wrappers that call `asyncio.get_event_loop().run_until_complete(self._on_event(event))` on that thread's loop.

### Event sources

Every event gets a `source` (`EventSource` in `openhands/events/event.py`) when it is added:

| Source | Typical events |
|---|---|
| `USER` | user `MessageAction`, `RecallAction` triggered by a user message, `MessageAction("TASK: ...")` for delegates |
| `AGENT` | actions returned by `Agent.step`, `SystemMessageAction`, runtime observations of agent actions, `ErrorObservation`s, `AgentDelegateObservation` |
| `ENVIRONMENT` | `AgentStateChangedObservation`, `ChangeAgentStateAction` injected by `AgentSession`, `RecallObservation` from `Memory` |

## Entry points and how they wire the system

There are three ways to run the core loop. They all create the same four collaborators (event stream, runtime, memory, controller) but differ in who owns them and how user input arrives.

```mermaid
flowchart TB
    subgraph Headless["Headless: python -m openhands.core.main"]
        H1["parse_arguments()<br/>setup_config_from_args()"] --> H2["run_controller()"]
        H2 --> H3["core/setup.py create_*"]
        H3 --> H4["run_agent_until_done()<br/>core/loop.py"]
    end
    subgraph CLI["Interactive CLI: openhands/cli/main.py"]
        C1["run_session()"] --> C2["core/setup.py create_*"]
        C2 --> C3["run_agent_until_done()<br/>end_states = STOPPED, ERROR"]
    end
    subgraph Web["Web server: openhands/server/listen.py"]
        W1["Socket.IO connect<br/>listen_socket.py"] --> W2["ConversationManager<br/>.maybe_start_agent_loop()"]
        W2 --> W3["WebSession.initialize_agent()"]
        W3 --> W4["AgentSession.start()"]
    end
    H4 --> CORE["EventStream + AgentController + Runtime + Memory"]
    C3 --> CORE
    W4 --> CORE
```

### 1. Headless (`openhands/core/main.py`)

`python -m openhands.core.main -t "task"` parses arguments with `parse_arguments()` (`-t/--task`, `-f/--file`, `-n/--name`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--no-auto-continue`, `--selected-repo`, …), builds an `OpenHandsConfig` with `setup_config_from_args`, generates a session id with `generate_sid(config, args.name)`, and calls `run_controller(...)`. By default `fake_user_response_fn=auto_continue_response`, which answers every `AWAITING_USER_INPUT` with a canned "Please continue…" message. The same `run_controller` function is reused by the issue resolver (`openhands/resolver/issue_resolver.py`) and evaluation harnesses (e.g. `evaluation/benchmarks/swe_bench/run_infer.py`), which pass their own `runtime` and `fake_user_response_fn`.

### 2. Interactive CLI (`openhands/cli/main.py`)

`run_session` uses the same factories from `openhands/core/setup.py` (`create_agent`, `create_runtime`, `create_controller`, `create_memory`), subscribes a `MAIN` callback that renders events and prompts the user, streams shell output via `runtime.subscribe_to_shell_stream`, and finally awaits `run_agent_until_done(controller, runtime, memory, [AgentState.STOPPED, AgentState.ERROR])`. See [CLI](15-CLI.md).

### 3. Web server (`openhands/server`)

`openhands/server/listen.py` wraps the FastAPI app from `openhands/server/app.py` in `socketio.ASGIApp(sio, other_asgi_app=base_app)` and optionally serves the built frontend (`SERVE_FRONTEND`, default `true`). The Socket.IO handlers in `openhands/server/listen_socket.py` (`connect`, `oh_user_action`, legacy `oh_action`, `disconnect`) delegate to the configured `ConversationManager` (`server_config.conversation_manager_class`, overridable with the `CONVERSATION_MANAGER_CLASS` env var; the default is `StandaloneConversationManager`, which runs agent loops in the server process, while `DockerNestedConversationManager` runs the agent loops inside the docker containers).

The server-side ownership chain for one conversation is:

```mermaid
classDiagram
    class ConversationManager {
        <<abstract>>
        +maybe_start_agent_loop(sid, settings, user_id, initial_user_msg, replay_json)
        +join_conversation(...)
        +send_to_event_stream(connection_id, data)
        +close_session(sid)
    }
    class StandaloneConversationManager {
        -_local_agent_loops_by_sid
        -_start_agent_loop(...)
    }
    class WebSession {
        +sid
        +sio
        +agent_session
        +initialize_agent(settings, initial_message, replay_json)
        +dispatch(data)
        +on_event(event)
        +queue_status_message(...)
    }
    class AgentSession {
        +event_stream: EventStream
        +controller: AgentController
        +runtime: Runtime
        +memory: Memory
        +start(...)
        +close()
    }
    class ServerConversation {
        +event_stream
        +runtime
        +connect()
        +disconnect()
    }
    ConversationManager <|-- StandaloneConversationManager
    StandaloneConversationManager "1" o-- "*" WebSession : _local_agent_loops_by_sid
    WebSession "1" *-- "1" AgentSession
    AgentSession "1" *-- "1" EventStream
    AgentSession "1" *-- "0..1" AgentController
    AgentSession "1" *-- "0..1" Runtime
    AgentSession "1" *-- "0..1" Memory
    ServerConversation --> EventStream
    ServerConversation --> Runtime
```

- `StandaloneConversationManager._start_agent_loop` enforces `config.max_concurrent_conversations` (closing the oldest conversations and emitting `AGENT_ERROR$TOO_MANY_CONVERSATIONS`), builds an `LLMRegistry` and `ConversationStats` via `create_registry_and_conversation_stats`, creates a `WebSession` (`Session` is a backward-compatible alias), and schedules `session.initialize_agent(...)` as a task.
- `WebSession.initialize_agent` emits `AgentStateChangedObservation(LOADING)`, applies user `Settings` onto the config (agent, `confirmation_mode`, `security_analyzer`, sandbox images, `max_iterations`, `max_budget_per_task`, MCP config, default condenser pipeline), instantiates the agent via `Agent.get_cls(...)`, and calls `AgentSession.start(...)`.
- `AgentSession.start` creates and connects the runtime (`_create_runtime`), clones the repository, runs setup scripts and git hooks, registers git-provider and custom secrets with the event stream for masking, creates `Memory` (`_create_memory`), adds MCP tools to the agent, creates the `AgentController` (`_create_controller`, restoring `State` if one exists), and finally adds the initial `MessageAction` plus `ChangeAgentStateAction(RUNNING)` — or `ChangeAgentStateAction(AWAITING_USER_INPUT)` when there is no initial message.
- `ServerConversation` (`openhands/server/session/conversation.py`) is a lighter object used by REST routes to attach to an existing conversation's event stream and runtime (`attach_to_existing=True`) without creating a controller.

Details live in [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md) and [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md).

## Web request flow (end to end)

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant SIO as listen_socket.py
    participant CM as ConversationManager
    participant WS as WebSession
    participant ES as EventStream
    participant AC as AgentController
    participant MEM as Memory
    participant RT as Runtime
    participant SB as Sandbox

    B->>SIO: oh_user_action {action: "message", ...}
    SIO->>CM: send_to_event_stream(connection_id, data)
    CM->>WS: dispatch(data)
    WS->>ES: add_event(MessageAction, USER)
    ES-->>AC: on_event(MessageAction)
    AC->>ES: add_event(RecallAction, USER)
    ES-->>MEM: on_event(RecallAction)
    MEM->>ES: add_event(RecallObservation, ENVIRONMENT)
    ES-->>AC: on_event(RecallObservation) -> _step()
    AC->>AC: agent.step(state) -> CmdRunAction
    AC->>ES: add_event(CmdRunAction, AGENT)
    ES-->>RT: on_event(CmdRunAction)
    RT->>SB: run_action -> HTTP /execute_action
    SB-->>RT: CmdOutputObservation
    RT->>ES: add_event(CmdOutputObservation, AGENT)
    ES-->>AC: on_event(observation) -> _step()
    ES-->>WS: on_event(...) for every event
    WS-->>B: oh_event (via _publish_queue)
```

`WebSession._on_event` forwards events whose source is `AGENT` or `USER`; for `ENVIRONMENT` it forwards only `CmdOutputObservation`, `AgentStateChangedObservation` and `RecallObservation` (re-labelled with `source=agent`), plus any `ErrorObservation`. `NullAction` and `NullObservation` are never sent. Outgoing messages go through an `asyncio.Queue` (`_publish_queue`) drained by `_monitor_publish_queue`, which emits `oh_event` to room `ROOM_KEY.format(sid=...)`.

## Status and error propagation

Besides events, there is an out-of-band **status callback** channel with signature `(msg_type: str, runtime_status: RuntimeStatus, msg: str)`. `RuntimeStatus` (`openhands/runtime/runtime_status.py`) enumerates values such as `STATUS$BUILDING_RUNTIME`, `STATUS$READY`, `STATUS$ERROR_RUNTIME_DISCONNECTED`, `STATUS$ERROR_LLM_AUTHENTICATION`, `STATUS$ERROR_LLM_OUT_OF_CREDITS`, `STATUS$LLM_RETRY` and `STATUS$ERROR_MEMORY`.

| Producer | When | Consumer (web) | Consumer (CLI/headless) |
|---|---|---|---|
| `Runtime.set_runtime_status` | runtime startup, disconnects, action errors in `_handle_action` | `WebSession.queue_status_message` → `status_update` message; `msg_type == 'error'` moves agent to `ERROR` | `status_callback` installed by `run_agent_until_done` |
| `AgentController._react_to_exception` | LLM / agent exceptions | same | same |
| `Memory.set_runtime_status` | exceptions in recall handling (`ERROR_MEMORY`) | same | same |
| `LLMRegistry.retry_listner` | LLM retries | `WebSession._notify_on_llm_retry` → `LLM_RETRY` | – |

## Persistence

All persistence goes through a `FileStore` (`openhands/storage`, chosen by `file_store` / `file_store_path`). Paths are computed in `openhands/storage/locations.py`:

| Data | Path (relative to the store) | Written by |
|---|---|---|
| Events | `.../conversations/{sid}/events/{id}.json` (or `users/{user_id}/conversations/{sid}/...`) | `EventStream.add_event` |
| Event cache pages (25 events, `EventStore.cache_size`) | under the conversation dir | `EventStream._store_cache_page` |
| Agent state | `{conversation_dir}agent_state.pkl` (base64 pickle, history excluded) | `State.save_to_session` via `StateTracker.save_state` |
| Conversation stats | `{conversation_dir}conversation_stats.pkl` | `ConversationStats.save_metrics` |
| Task list | `{conversation_dir}TASKS.md` | `Runtime.run_action` for `TaskTrackingAction` |

Because `State.__getstate__` drops `history`, the controller always rebuilds history from the event stream on start (`StateTracker._init_history`). This is what makes conversations resumable. See [Event Stream Store and Serialization](5.2-Event-Stream-Store-and-Serialization.md) and [Storage](11-Storage.md).

## Secrets masking

`EventStream.set_secrets` / `update_secrets` register secret values. `EventStream._replace_secrets` replaces them with `<secret_hidden>` in every string field of the serialized event before it is persisted and before subscribers see it. Top-level metadata fields (`timestamp`, `id`, `source`, `cause`, `action`, `observation`, `message`) are skipped. `AgentSession.start` registers git-provider tokens (`ProviderHandler.set_event_stream_secrets`) and custom secrets (`UserSecrets.set_event_stream_secrets`). `Runtime._export_latest_git_provider_tokens` refreshes them when a command references a provider token.

## Extension points (summary)

| Extension point | Mechanism | Where |
|---|---|---|
| New agent | Subclass `Agent`, call `Agent.register(name, cls)`; select via `default_agent` / `-c` | `openhands/controller/agent.py` ([Agents](6-Agents.md)) |
| New runtime | Subclass `Runtime`; `get_runtime_cls(name)` resolves built-in names (`docker`, `eventstream`, `remote`, `local`, `kubernetes`, `cli`), auto-discovered `third_party.runtime.impl.*` packages, or a fully-qualified class via `get_impl` | `openhands/runtime/__init__.py` ([Runtime](9-Runtime.md)) |
| Conversation manager | `server_config.conversation_manager_class` resolved with `get_impl` | `openhands/server/conversation_manager/conversation_manager.py` |
| Security analyzer | `security.security_analyzer` looked up in `options.SecurityAnalyzers` | `Runtime.__init__` ([Security Analyzers](14-Security-Analyzers.md)) |
| Microagents | Markdown files in repo `.openhands/microagents`, `~/.openhands/microagents`, global `microagents/` | `Memory`, `Runtime.get_microagents_from_selected_repo` ([Microagents](8.1-Microagents.md)) |
| MCP tools | `[mcp]` config + `add_mcp_tools_to_agent` | [MCP Integration](13-MCP-Integration.md) |
| Event subscribers | `EventStream.subscribe(EventStreamSubscriber.X, callback, callback_id)` | `openhands/events/stream.py` |

See [Extension Points](20-Extension-Points.md) for the full list.

## Key source files

| File | Role |
|---|---|
| `openhands/core/main.py` | Headless entry point, `run_controller`, `auto_continue_response`, `load_replay_log` |
| `openhands/core/loop.py` | `run_agent_until_done` — waits for a terminal `AgentState`, installs status callbacks |
| `openhands/core/setup.py` | Factories: `create_runtime`, `create_agent`, `create_memory`, `create_controller`, `generate_sid` |
| `openhands/events/stream.py` | `EventStream`, `EventStreamSubscriber`, secret masking, dispatch threads |
| `openhands/controller/agent_controller.py` | `AgentController` |
| `openhands/runtime/base.py` | `Runtime` abstract base, action dispatch, repo cloning, microagent loading |
| `openhands/memory/memory.py` | `Memory` recall subscriber |
| `openhands/server/session/agent_session.py` | `AgentSession` — server-side wiring of runtime/memory/controller |
| `openhands/server/session/session.py` | `WebSession` — Socket.IO bridge |
| `openhands/server/session/conversation.py` | `ServerConversation` — attach to an existing runtime |
| `openhands/server/listen.py`, `openhands/server/listen_socket.py` | ASGI app and Socket.IO event handlers |
