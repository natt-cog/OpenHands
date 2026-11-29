3-Event System
# Event System

Everything that happens in a conversation is an **event**. Events are the only contract between the controller, the runtime, memory, the server and the UI. The package lives in `openhands/events/`.

# The `Event` base class

`openhands/events/event.py` defines a dataclass whose metadata fields are private (underscore-prefixed) and exposed as properties:

| Property | Meaning |
|---|---|
| `id` | Monotonic integer assigned by `EventStream.add_event` (`-1` until published) |
| `timestamp` | ISO timestamp assigned on publish |
| `source` | `EventSource.AGENT`, `USER` or `ENVIRONMENT` |
| `cause` | Id of the event that caused this one (observations point at their action) |
| `timeout` | Hard timeout for runnable actions (`set_hard_timeout(value, blocking)`) |
| `llm_metrics` | Snapshot of `Metrics` sent to the frontend |
| `tool_call_metadata` | `ToolCallMetadata` linking an action/observation to an LLM tool call |
| `response_id` | Id of the LLM response that produced the action |
| `message` | Human-readable summary (implemented by subclasses) |

Other enums in the same file: `FileEditSource` (`LLM_BASED_EDIT`, `OH_ACI`), `FileReadSource` (`OH_ACI`, `DEFAULT`), and `RecallType` (`WORKSPACE_CONTEXT`, `KNOWLEDGE`).

# Class hierarchy

```mermaid
classDiagram
    class Event {
      id
      timestamp
      source
      cause
      timeout
      tool_call_metadata
      llm_metrics
    }
    class Action {
      runnable: ClassVar[bool]
      action: str
    }
    class Observation {
      content: str
      observation: str
    }
    Event <|-- Action
    Event <|-- Observation
    Action <|-- CmdRunAction
    Action <|-- IPythonRunCellAction
    Action <|-- FileReadAction
    Action <|-- FileEditAction
    Action <|-- BrowseInteractiveAction
    Action <|-- MCPAction
    Action <|-- MessageAction
    Action <|-- AgentFinishAction
    Action <|-- AgentDelegateAction
    Action <|-- RecallAction
    Action <|-- CondensationAction
    Observation <|-- CmdOutputObservation
    Observation <|-- IPythonRunCellObservation
    Observation <|-- FileReadObservation
    Observation <|-- FileEditObservation
    Observation <|-- BrowserOutputObservation
    Observation <|-- MCPObservation
    Observation <|-- ErrorObservation
    Observation <|-- RecallObservation
    Observation <|-- AgentStateChangedObservation
    Observation <|-- AgentDelegateObservation
```

The full list of types is on 3.1-Actions and Observations.

# Causality

Observations are linked to the action that produced them through `cause`:

- `Runtime._handle_action` sets `observation._cause = action.id` and copies `tool_call_metadata`.
- `Memory` sets `cause` of a `RecallObservation` to the `RecallAction` id.
- `AgentController._handle_observation` clears its `_pending_action` when an observation's `cause` matches the pending action id, which unblocks the next step.

```mermaid
flowchart LR
    A1["#12 CmdRunAction<br/>source=agent"] -->|cause=12| O1["#13 CmdOutputObservation<br/>source=agent"]
    U["#14 MessageAction<br/>source=user"] --> R["#15 RecallAction<br/>source=user"]
    R -->|cause=15| RO["#16 RecallObservation<br/>source=environment"]
```

# Serialization

`openhands/events/serialization/` converts events to/from dictionaries:

- `event_to_dict(event)` emits `action` or `observation` type keys, `args`/`content`/`extras`, plus metadata (`id`, `timestamp`, `source`, `cause`, `tool_call_metadata`, `llm_metrics`, …).
- `event_from_dict(data)` dispatches on the `action` or `observation` key to `action_from_dict` / `observation_from_dict`, then restores underscore metadata, rebuilding `EventSource`, `ToolCallMetadata` and `Metrics` objects.
- `event_to_trajectory(event, include_screenshots)` is used for trajectory export (`/trajectory` route, `save_trajectory_path`).
- `truncate_content(content, max_chars)` trims the middle of long observation content.

The same JSON is written to disk, sent over Socket.IO (`oh_event`), and accepted from clients (`oh_user_action`), so the frontend and backend share one wire format.

# Related modules

| Module | Purpose |
|---|---|
| `events/stream.py` | `EventStream` pub/sub + persistence (3.2) |
| `events/event_store.py` | Read-only `EventStore` over persisted events |
| `events/event_store_abc.py` | `EventStoreABC` interface: `search_events`, `get_events`, `get_event`, `get_latest_event`, `get_latest_event_id` |
| `events/nested_event_store.py` | `NestedEventStore` reading events from a nested conversation server over HTTP |
| `events/async_event_store_wrapper.py` | Async iterator used by the Socket.IO replay |
| `events/event_filter.py` | `EventFilter` (exclude hidden, text query, include/exclude types, source, date range) |
| `events/tool.py` | `ToolCallMetadata` |
| `events/utils.py` | Helpers such as pairing actions and observations |
