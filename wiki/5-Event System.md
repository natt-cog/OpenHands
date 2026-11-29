5-Event System
# Event System

Package: `openhands/events/`. Schema enums are in `openhands/core/schema/`.

Events are the shared language of OpenHands. The controller, runtime, memory, server, CLI, and frontend exchange only events, and the persisted event log *is* the conversation.

## Event model

```mermaid
classDiagram
    class Event {
        id: int
        timestamp: str
        source: EventSource
        cause: int
        timeout: float
        llm_metrics: Metrics
        tool_call_metadata: ToolCallMetadata
        response_id: str
        message: str
    }
    class Action {
        runnable: ClassVar~bool~
    }
    class Observation {
        content: str
    }
    Event <|-- Action
    Event <|-- Observation
    Action <|-- MessageAction
    Action <|-- CmdRunAction
    Action <|-- IPythonRunCellAction
    Action <|-- FileReadAction
    Action <|-- FileEditAction
    Action <|-- BrowseInteractiveAction
    Action <|-- MCPAction
    Action <|-- AgentDelegateAction
    Action <|-- RecallAction
    Action <|-- CondensationAction
    Observation <|-- CmdOutputObservation
    Observation <|-- FileEditObservation
    Observation <|-- BrowserOutputObservation
    Observation <|-- RecallObservation
    Observation <|-- ErrorObservation
    Observation <|-- AgentStateChangedObservation
```

`Event` (`events/event.py`) is a dataclass. Metadata such as `_id`, `_timestamp`, `_source`, and `_cause` lives in underscore attributes exposed as properties, so subclasses can define their own dataclass fields freely.

- `EventSource`: `AGENT`, `USER`, `ENVIRONMENT`.
- `Action.runnable`: `True` for actions the runtime must execute (command, IPython, file read/write/edit, browse, MCP).
- Actions with side effects carry `security_risk: ActionSecurityRisk` (`UNKNOWN=-1, LOW=0, MEDIUM=1, HIGH=2`) and `confirmation_state: ActionConfirmationStatus` (`confirmed`, `rejected`, `awaiting_confirmation`).

### Action types (`core/schema/action.py`)

| `action` value | Class | Runnable | Notes |
|----------------|-------|----------|-------|
| `message` | `MessageAction` | no | Chat message. Supports `image_urls`, `file_urls`, `wait_for_response` |
| `system` | `SystemMessageAction` | no | System prompt + tool schemas, first event of a conversation |
| `run` | `CmdRunAction` | yes | Bash command. Fields include `is_input`, `blocking`, `cwd` |
| `run_ipython` | `IPythonRunCellAction` | yes | Python cell in the Jupyter plugin |
| `read` / `write` / `edit` | `FileReadAction` / `FileWriteAction` / `FileEditAction` | yes | `impl_source` selects ACI or LLM-based editing |
| `browse` / `browse_interactive` | `BrowseURLAction` / `BrowseInteractiveAction` | yes | BrowserGym actions |
| `call_tool_mcp` | `MCPAction` | yes | MCP tool invocation |
| `delegate` | `AgentDelegateAction` | no | Start a sub-agent |
| `think` | `AgentThinkAction` | no | Logged thought. The runtime replies with `AgentThinkObservation` |
| `finish` / `reject` | `AgentFinishAction` / `AgentRejectAction` | no | Terminate the task |
| `recall` | `RecallAction` | no | Ask `Memory` for context/microagents |
| `condensation` / `condensation_request` | `CondensationAction` / `CondensationRequestAction` | no | History compression |
| `task_tracking` | `TaskTrackingAction` | no | Plan/view the task list. The runtime writes `TASKS.md` to the session dir |
| `change_agent_state` | `ChangeAgentStateAction` | no | Pause, resume, stop, confirm, reject |
| `null` | `NullAction` | no | No-op |

### Observation types (`core/schema/observation.py`)

`run` (`CmdOutputObservation` with `CmdOutputMetadata`: exit code, pid, cwd, prefix/suffix), `run_ipython`, `read`, `write`, `edit` (with diff), `browse` (`BrowserOutputObservation`: URL, screenshot, set-of-marks, axtree), `mcp`, `recall`, `delegate`, `error`, `success`, `null`, `think`, `agent_state_changed`, `user_rejected`, `condense`, `download`, `task_tracking`.

## EventStream

`events/stream.py:EventStream` extends `EventStore` with publishing:

```mermaid
sequenceDiagram
    participant P as Producer
    participant ES as EventStream
    participant FS as FileStore
    participant Q as Queue thread
    participant S1 as Subscriber pool A
    participant S2 as Subscriber pool B
    P->>ES: add_event(event, source)
    ES->>ES: lock, assign id and timestamp, set source
    ES->>ES: event_to_dict, replace secrets, event_from_dict
    ES->>FS: write events/{id}.json (+ cache page every 25)
    ES->>Q: queue.put(event)
    Q->>S1: pool.submit(callback, event)
    Q->>S2: pool.submit(callback, event)
```

Properties:
- `add_event` rejects events that already have an ID. This prevents re-publishing loops.
- Secret masking: `set_secrets` / `update_secrets` register values. `_replace_secrets` swaps them for `<secret_hidden>` in every string field except protected top-level keys.
- Subscription: `subscribe(subscriber_id, callback, callback_id)`. Each callback has its own `ThreadPoolExecutor(max_workers=1)` and asyncio loop, so callbacks for one subscriber run in order and never block other subscribers. Exceptions are logged.
- `close()` stops the queue thread and tears down subscriber loops.

## EventStore (read side)

`events/event_store.py:EventStore` (implements `EventStoreABC`):

- `search_events(start_id, end_id, reverse, filter, limit)` iterates events. It reads cache pages (`event_cache/{start}-{end}.json`) when present and falls back to individual files.
- `get_event`, `get_latest_event`, `get_latest_event_id`, `filtered_events_by_source`.
- `cur_id` is computed lazily by listing the events directory.

Other implementations:
- `NestedEventStore`: reads events over HTTP from a nested OpenHands server (used with nested conversation managers).
- `AsyncEventStoreWrapper`: async iteration over a store. The Socket.IO connect handler uses it to replay history.

`EventFilter` supports `exclude_hidden`, text `query`, `include_types` / `exclude_types`, `source`, and date range.

## Serialization

`events/serialization/`:

- `event_to_dict(event)` produces `{id, timestamp, source, message, cause, action|observation, args|extras, content, tool_call_metadata, llm_metrics, ...}`.
- `event_from_dict(data)` dispatches to `action_from_dict` / `observation_from_dict`, which use the `ACTION_TYPE_TO_CLASS` / `OBSERVATION_TYPE_TO_CLASS` maps.
- `event_to_trajectory(event, include_screenshots)` strips heavy browser fields (DOM, axtree, and optionally screenshots) when exporting trajectories.

The frontend and the REST `/events` endpoints use this same JSON wire format.

## Storage layout

From `storage/locations.py`:

```
sessions/<sid>/                       # or users/<user_id>/conversations/<sid>/
├── events/<id>.json
├── event_cache/<start>-<end>.json    # 25-event pages
├── metadata.json                     # ConversationMetadata (file conversation store)
├── init.json                         # ConversationInitData
├── agent_state.pkl                   # pickled State
├── conversation_stats.pkl            # per-service LLM metrics
├── llm_registry.json                 # location helper defined (get_conversation_llm_registry_filename)
├── exp_config.json                   # experiment overrides
└── TASKS.md                          # task tracker output
```
