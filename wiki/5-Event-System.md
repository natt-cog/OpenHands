5-Event System

# Event System

The event system is the backbone of every OpenHands conversation. Everything that happens in a conversation is an `Event`: the user's message, the agent's command, the command's output, a state change, a condenser decision. Events go into a per-conversation `EventStream`, which is an append-only log. The stream gives each event an ID and a timestamp, removes secrets, saves the event through a `FileStore`, and hands it to every subscriber on a background thread.

Components do not call each other directly. The [Agent Controller](4-Agent-Controller.md), [Runtime](9-Runtime.md), [Memory](8-Memory-and-Context-Condensation.md) and [Server](10-Server.md) session each subscribe to the same stream and react to the events they care about. The link between a request and its reply is the observation's `cause` field, which holds the ID of the action that produced it.

This page is an overview. The detailed pages are:

| Page | Covers |
|------|--------|
| [5.1 Actions and Observations](5.1-Actions-and-Observations.md) | The `Event` base class, every `Action` and `Observation` subclass, `ActionType` / `ObservationType`, confirmation and security-risk enums |
| [5.2 Event Stream Store and Serialization](5.2-Event-Stream-Store-and-Serialization.md) | `EventStream`, `EventStore`, `NestedEventStore`, `EventFilter`, the on-disk layout and page cache, secret masking, and the JSON wire format |

## Purpose and responsibilities

| Responsibility | Where it happens |
|----------------|------------------|
| Define a common, typed vocabulary of things that can happen | `openhands/events/event.py`, `openhands/events/action/*`, `openhands/events/observation/*`, `openhands/core/schema/*` |
| Assign monotonically increasing IDs, timestamps and source | `EventStream.add_event()` in `openhands/events/stream.py` |
| Hide secrets before anything is saved or sent | `EventStream._replace_secrets()` |
| Save every event (one JSON file per event plus a page cache) | `EventStream.add_event()` / `_store_cache_page()` through `openhands/storage` `FileStore` |
| Fan out events to decoupled components | `EventStream.subscribe()` / `_process_queue()` |
| Read history back with filtering and pagination | `EventStore.search_events()`, `EventFilter` |
| Read history from a nested (sandboxed) conversation server | `NestedEventStore` (HTTP `GET /events`) |
| Convert events to and from JSON for storage, WebSocket, REST and trajectories | `openhands/events/serialization/*` |

## High-level architecture

```mermaid
flowchart LR
    subgraph Producers
        U["User via Server Session / CLI"]
        AC["AgentController"]
        RT["Runtime"]
        MEM["Memory"]
    end

    subgraph ES["EventStream (openhands/events/stream.py)"]
        ADD["add_event(event, source)"]
        SEC["_replace_secrets()"]
        Q["queue.Queue"]
        PQ["_process_queue() thread"]
    end

    FS[("FileStore<br/>events/N.json<br/>event_cache/S-E.json")]

    subgraph Subscribers
        S1["AGENT_CONTROLLER"]
        S2["MEMORY"]
        S3["RUNTIME"]
        S4["SERVER"]
        S5["MAIN / RESOLVER / TEST"]
    end

    U --> ADD
    AC --> ADD
    RT --> ADD
    MEM --> ADD
    ADD --> SEC --> FS
    ADD --> Q --> PQ
    PQ --> S1
    PQ --> S2
    PQ --> S3
    PQ --> S4
    PQ --> S5

    FS --> RD["EventStore.search_events()"]
    RD --> REST["REST GET /events, trajectory, WebSocket replay"]
```

## Core concepts

### Event, Action, Observation

`Event` (`openhands/events/event.py`) is a dataclass with no public fields of its own. Its metadata is kept in private attributes (`_id`, `_timestamp`, `_source`, `_cause`, `_timeout`, `_llm_metrics`, `_tool_call_metadata`, `_response_id`) and read through properties. There are two subclass families:

- **`Action`** (`openhands/events/action/action.py`): a request to do something. Each subclass has an `action` string from `ActionType` and a class-level `runnable` flag. Runnable actions are run by the Runtime.
- **`Observation`** (`openhands/events/observation/observation.py`): a result or a notification. Each has a `content: str` field and an `observation` string from `ObservationType`.

The full catalogue is on [Actions and Observations](5.1-Actions-and-Observations.md).

### EventSource

`EventSource` says who produced an event: `AGENT`, `USER` or `ENVIRONMENT`. `add_event()` always takes a source and overwrites `_source`. For example, the Runtime adds observations with the source of the action that caused them, and `AgentController` adds `AgentStateChangedObservation` with `EventSource.ENVIRONMENT`.

### Causality

The `cause` property links an observation to the action that triggered it. `Runtime._handle_action()` (`openhands/runtime/base.py`) sets `observation._cause = event.id` and copies `tool_call_metadata` from the action. `Memory._on_event()` (`openhands/memory/memory.py`) does the same for `RecallObservation`. `AgentController.should_step()` uses `cause` to decide whether a `NullObservation` should wake the agent (only when `cause > 0`, which means it answers a `RecallAction`).

### Subscribers

`EventStreamSubscriber` (`openhands/events/stream.py`) lists the known subscriber IDs:

| Subscriber ID | Value | Registered by |
|---------------|-------|---------------|
| `AGENT_CONTROLLER` | `agent_controller` | `AgentController.__init__` (`openhands/controller/agent_controller.py`) |
| `RESOLVER` | `openhands_resolver` | defined for the [Issue Resolver](17-Issue-Resolver.md) |
| `SERVER` | `server` | `Session.__init__` (`openhands/server/session/session.py`), conversation managers |
| `RUNTIME` | `runtime` | `Runtime.__init__` (`openhands/runtime/base.py`) |
| `MEMORY` | `memory` | `Memory.__init__` (`openhands/memory/memory.py`) |
| `MAIN` | `main` | `openhands/core/main.py`, `openhands/cli/main.py`, `openhands/resolver/issue_resolver.py` |
| `TEST` | `test` | unit tests |

Each `(subscriber_id, callback_id)` pair gets its own single-worker `ThreadPoolExecutor` with its own asyncio loop. One slow subscriber therefore does not block another. Callbacks for one subscriber run in the order the events were added.

## The basic request/response cycle

```mermaid
sequenceDiagram
    participant User as "Server Session"
    participant ES as "EventStream"
    participant AC as "AgentController"
    participant MEM as "Memory"
    participant RT as "Runtime"

    User->>ES: "add_event(MessageAction, USER)"
    ES-->>AC: "on_event(MessageAction)"
    AC->>ES: "add_event(RecallAction, USER)"
    ES-->>MEM: "on_event(RecallAction)"
    MEM->>ES: "add_event(RecallObservation cause=id, ENVIRONMENT)"
    ES-->>AC: "on_event(RecallObservation) -> step()"
    AC->>ES: "add_event(CmdRunAction, AGENT)"
    ES-->>RT: "on_event(CmdRunAction)"
    RT->>RT: "run_action()"
    RT->>ES: "add_event(CmdOutputObservation cause=id, AGENT)"
    ES-->>AC: "on_event(CmdOutputObservation) -> step()"
    ES-->>User: "on_event(...) -> WebSocket oh_event"
```

1. A user message enters through `Session._on_event` / `Session.dispatch` (`openhands/server/session/session.py`), the CLI, or `openhands/core/main.py`, and is added with `EventSource.USER`.
2. `AgentController._handle_message_action` adds a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, otherwise `KNOWLEDGE`). `Memory` answers it with a `RecallObservation` or a `NullObservation` whose `_cause` is the recall action's ID. See [Microagents](8.1-Microagents.md).
3. The controller calls `agent.step()` and adds the returned action (`AgentController._step`). See [Core Execution Loop](2.1-Core-Execution-Loop.md).
4. `Runtime.on_event` runs any `Action` it receives in `_handle_action()`. It applies the default `sandbox.timeout` if no timeout is set. It adds the observation unless it is a `NullObservation`.
5. `Session._on_event` sends agent and user events, plus some environment events (`CmdOutputObservation`, `AgentStateChangedObservation`, `RecallObservation`, re-labelled as `agent`), to the client as `oh_event`. See [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md).

## Persistence and replay

Every event is written to `FileStore` under the conversation directory (see [Storage](11-Storage.md)):

```
[users/{user_id}/]conversations/{sid}/events/{id}.json
[users/{user_id}/]conversations/{sid}/event_cache/{start}-{end}.json
```

So a conversation can be reloaded at any time. `EventStore` works out the next ID from the files that already exist. Readers include:

- the REST `GET /api/conversations/{conversation_id}/events` route (`openhands/server/routes/conversation.py`);
- the WebSocket connect handler, which replays history with `AsyncEventStoreWrapper` (`openhands/server/listen_socket.py`);
- the trajectory export route `openhands/server/routes/trajectory.py` (`event_to_trajectory`);
- `ReplayManager.get_replay_events` (`openhands/controller/replay.py`), which rebuilds events from a saved trajectory and resets `_id` so they can be added again.

Details are on [Event Stream Store and Serialization](5.2-Event-Stream-Store-and-Serialization.md).

## Class overview

```mermaid
classDiagram
    class Event {
        +id: int
        +timestamp: str
        +source: EventSource
        +cause: int
        +timeout: float
        +llm_metrics: Metrics
        +tool_call_metadata: ToolCallMetadata
        +response_id: str
        +set_hard_timeout(value, blocking)
    }
    class Action {
        +runnable: ClassVar~bool~
    }
    class Observation {
        +content: str
    }
    class EventStoreABC {
        <<abstract>>
        +search_events()
        +get_event(id)
        +get_latest_event()
        +get_latest_event_id()
    }
    class EventStore {
        +sid
        +file_store
        +user_id
        +cache_size = 25
        +cur_id
    }
    class EventStream {
        +secrets
        +add_event(event, source)
        +subscribe(id, cb, cb_id)
        +unsubscribe(id, cb_id)
        +set_secrets()
        +close()
    }
    class NestedEventStore {
        +base_url
        +session_api_key
    }
    Event <|-- Action
    Event <|-- Observation
    EventStoreABC <|-- EventStore
    EventStore <|-- EventStream
    EventStoreABC <|-- NestedEventStore
```

## Schema enums (`openhands/core/schema`)

`openhands/core/schema/__init__.py` exports three enums that the event system uses:

| Enum | File | Role |
|------|------|------|
| `ActionType` | `openhands/core/schema/action.py` | Value of `Action.action`; the key used to deserialize actions |
| `ObservationType` | `openhands/core/schema/observation.py` | Value of `Observation.observation`; the key used to deserialize observations |
| `AgentState` | `openhands/core/schema/agent.py` | Carried in `ChangeAgentStateAction.agent_state` and `AgentStateChangedObservation.agent_state` (see [State Management](4.1-State-Management-and-Stuck-Detection.md)) |

`openhands/core/schema/exit_reason.py` also defines `ExitReason` (`INTENTIONAL`, `INTERRUPTED`, `ERROR`), which is not an event type.

## Configuration touchpoints

The event system itself reads no config file. The settings that affect it are:

| Setting | Effect on events |
|---------|------------------|
| `sandbox.timeout` (`SandboxConfig`) | Default hard timeout that `Runtime._handle_action` applies to actions without `timeout` (with `blocking=False`) |
| `file_store` / `file_store_path` (`OpenHandsConfig`) | Picks the `FileStore` backend where events are saved (see [Storage](11-Storage.md)) |
| Provider tokens and custom secrets | Passed to `EventStream.set_secrets()` by `UserSecrets` (`openhands/storage/data_models/user_secrets.py`) and `ProviderHandler.set_event_stream_secrets` (`openhands/integrations/provider.py`) so their values are masked as `<secret_hidden>` |
| `EventStore.cache_size` | Dataclass field, default `25`; the number of events per cache page |

## Extension points

- **New event types**: subclass `Action` or `Observation` as a `@dataclass`, add a value to `ActionType`/`ObservationType`, and register the class in the `actions` / `observations` tuples in `openhands/events/serialization/action.py` / `observation.py`. If you skip the registration, the event cannot be read back. See [Actions and Observations](5.1-Actions-and-Observations.md).
- **New subscribers**: call `EventStream.subscribe(EventStreamSubscriber.X, callback, callback_id)`. Add a member to `EventStreamSubscriber` if needed.
- **Alternative stores**: implement `EventStoreABC` (as `NestedEventStore` does) and return it in `AgentLoopInfo.event_store` (`openhands/server/data_models/agent_loop_info.py`). The enterprise `ClusteredConversationManager` also uses `EventStoreABC` (`enterprise/server/clustered_conversation_manager.py`).
- **Storage backend**: any `FileStore` implementation works (see [Storage](11-Storage.md)).

See also [Extension Points](20-Extension-Points.md).

## Key source files

| File | Key contents |
|------|--------------|
| `openhands/events/event.py` | `Event`, `EventSource`, `FileEditSource`, `FileReadSource`, `RecallType` |
| `openhands/events/action/` | `Action` and all action subclasses |
| `openhands/events/observation/` | `Observation` and all observation subclasses |
| `openhands/events/stream.py` | `EventStream`, `EventStreamSubscriber`, `session_exists()` |
| `openhands/events/event_store_abc.py` | `EventStoreABC` interface |
| `openhands/events/event_store.py` | `EventStore`, `_CachePage` |
| `openhands/events/nested_event_store.py` | `NestedEventStore` (HTTP-backed) |
| `openhands/events/async_event_store_wrapper.py` | `AsyncEventStoreWrapper` |
| `openhands/events/event_filter.py` | `EventFilter` |
| `openhands/events/serialization/` | `event_to_dict`, `event_from_dict`, `event_to_trajectory`, `action_from_dict`, `observation_from_dict` |
| `openhands/events/tool.py` | `ToolCallMetadata` |
| `openhands/events/utils.py` | `get_pairs_from_events()` |
| `openhands/core/schema/` | `ActionType`, `ObservationType`, `AgentState`, `ExitReason` |
