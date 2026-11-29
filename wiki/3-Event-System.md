3-Event System

# Event System

The event system is the backbone of OpenHands. Every interaction between the user, the agent, and the execution environment is represented as an **event** and appended to a per-conversation, append-only **event stream**. Components never call each other directly to exchange work; instead they publish events to the stream and subscribe to the events they care about. The agent controller, the runtime, the memory (microagent recall) component and the server/websocket layer are all subscribers of the same `EventStream`.

This page gives an overview of the `openhands/events/` package and the enums in `openhands/core/schema/`. Subpages go into detail:

| Page | Covers |
|------|--------|
| [Actions](3.1-Actions.md) | `openhands/events/action/*`: everything an agent or user *asks to happen* |
| [Observations](3.2-Observations.md) | `openhands/events/observation/*`: everything the environment *reports back* |
| [Event Stream and Storage](3.3-Event-Stream-and-Storage.md) | `EventStream`, `EventStore`, filters, subscribers, secret masking, paging |
| [Event Serialization](3.4-Event-Serialization.md) | `event_to_dict` / `event_from_dict`, backward compatibility, trajectories |

## Package layout

| Path | Purpose |
|------|---------|
| `openhands/events/event.py` | `Event` base dataclass, `EventSource`, `FileEditSource`, `FileReadSource`, `RecallType` enums |
| `openhands/events/tool.py` | `ToolCallMetadata` (pydantic model linking an event to an LLM tool call) |
| `openhands/events/action/` | `Action` base class and all concrete action dataclasses |
| `openhands/events/observation/` | `Observation` base class and all concrete observation dataclasses |
| `openhands/events/stream.py` | `EventStream` (pub/sub + persistence) and `EventStreamSubscriber` enum |
| `openhands/events/event_store.py` | `EventStore`: read-only, file-backed event storage with page cache |
| `openhands/events/event_store_abc.py` | `EventStoreABC`: abstract read interface |
| `openhands/events/nested_event_store.py` | `NestedEventStore`: reads events over HTTP from a nested runtime/server |
| `openhands/events/async_event_store_wrapper.py` | `AsyncEventStoreWrapper`: async iteration over a store |
| `openhands/events/event_filter.py` | `EventFilter`: type/source/date/text/hidden filtering |
| `openhands/events/serialization/` | Conversion between events and JSON-compatible dicts |
| `openhands/events/utils.py` | `get_pairs_from_events()`: legacy helper that pairs actions and observations by `cause` |
| `openhands/core/schema/action.py` | `ActionType` string enum |
| `openhands/core/schema/observation.py` | `ObservationType` string enum |
| `openhands/core/schema/agent.py` | `AgentState` string enum |
| `openhands/core/schema/exit_reason.py` | `ExitReason` enum (`INTENTIONAL`, `INTERRUPTED`, `ERROR`) |

## Class hierarchy

```mermaid
classDiagram
    class Event {
        +INVALID_ID = -1
        +id: int
        +timestamp: str
        +source: EventSource
        +cause: int
        +message: str
        +timeout: float
        +llm_metrics: Metrics
        +tool_call_metadata: ToolCallMetadata
        +response_id: str
        +set_hard_timeout(value, blocking)
    }
    class Action {
        +runnable: bool = False
    }
    class Observation {
        +content: str
    }
    class ToolCallMetadata {
        +function_name: str
        +tool_call_id: str
        +model_response: ModelResponse
        +total_calls_in_response: int
    }
    Event <|-- Action
    Event <|-- Observation
    Event ..> ToolCallMetadata
    Action <|-- CmdRunAction
    Action <|-- MessageAction
    Action <|-- FileEditAction
    Action <|-- AgentDelegateAction
    Observation <|-- CmdOutputObservation
    Observation <|-- ErrorObservation
    Observation <|-- AgentDelegateObservation
    Observation <|-- AgentStateChangedObservation
```

Only a few concrete classes are shown; see [Actions](3.1-Actions.md) and [Observations](3.2-Observations.md) for the full lists.

## The `Event` base class

`Event` (`openhands/events/event.py`) is a plain `@dataclass` with **no dataclass fields of its own**. All of its common metadata lives in *underscore-prefixed private attributes* that are set dynamically, and exposed through read-only (or setter-backed) properties:

| Property | Backing attribute | Set by | Meaning |
|----------|-------------------|--------|---------|
| `id` | `_id` | `EventStream.add_event()` | Monotonic integer, unique within a conversation. `Event.INVALID_ID` (`-1`) when unset. |
| `timestamp` | `_timestamp` | `EventStream.add_event()` | ISO-8601 string (`datetime.now().isoformat()`). The setter accepts a `datetime`. |
| `source` | `_source` | `EventStream.add_event()` | `EventSource` of the producer. |
| `cause` | `_cause` | Producer (runtime, memory, controller) | The `id` of the event that caused this one; usually the action an observation answers. |
| `message` | `_message` or subclass override | Subclasses | Human-readable summary (subclasses override this property, e.g. `CmdRunAction.message`). |
| `timeout` | `_timeout` | `set_hard_timeout()` | Hard timeout in seconds for runnable actions. |
| `llm_metrics` | `_llm_metrics` | `AgentController._prepare_metrics_for_frontend()` | Trimmed `Metrics` (accumulated cost/tokens, budget) attached to agent actions for the UI. |
| `tool_call_metadata` | `_tool_call_metadata` | Agent function-calling code, runtime | `ToolCallMetadata` linking the event to the LLM tool call that produced it. |
| `response_id` | `_response_id` | Agent | ID of the LLM response. |

Keeping these out of the dataclass fields matters for two reasons:

1. Subclass dataclasses can declare required positional fields (e.g. `CmdRunAction.command`) without conflicting with defaulted base fields.
2. `dataclasses.asdict()` on an event yields only the *payload*; the serializer handles the underscore metadata separately (see [Event Serialization](3.4-Event-Serialization.md)).

`set_hard_timeout(value, blocking=True)` stores `_timeout` and, if the event has a `blocking` attribute (only `CmdRunAction`), sets it. The runtime calls it with the configured `sandbox.timeout` and `blocking=False` when an action arrives without a timeout (`Runtime._handle_action` in `openhands/runtime/base.py`).

### Equality

Because `Event` is a dataclass and the metadata is not in the fields, `==` compares only the payload fields. The stuck detector relies on this (two `CmdRunAction`s with the same command but different ids compare equal); see [Control Flags, Stuck Detection and Replay](4.2-Control-Flags,-Stuck-Detection-and-Replay.md).

## Event sources

`EventSource` (`openhands/events/event.py`) is a `str` enum:

| Value | Used for |
|-------|----------|
| `AGENT` (`'agent'`) | Actions produced by `Agent.step()`, the system message, controller-generated `ErrorObservation`s, `AgentDelegateObservation`s |
| `USER` (`'user'`) | User `MessageAction`s, `ChangeAgentStateAction`s from the UI, and the `RecallAction` the controller emits on behalf of a user message |
| `ENVIRONMENT` (`'environment'`) | `AgentStateChangedObservation`s, `RecallObservation`s from memory |

Runtime observations take the source of the action they answer (`event.source if event.source else EventSource.AGENT` in `Runtime._handle_action`). The source is assigned by `EventStream.add_event(event, source)`; producers do not set `_source` themselves (with the exception of `Agent.get_system_message()` and `AgentController._step()`, which pre-set `_source = EventSource.AGENT`).

## Causality: ids and causes

Every observation that answers an action carries `cause = action.id`. This is how the system pairs requests and responses:

```mermaid
sequenceDiagram
    participant C as AgentController
    participant S as EventStream
    participant R as Runtime
    C->>S: add_event(CmdRunAction, AGENT)
    Note over S: assigns id=42, timestamp, source
    S-->>R: on_event(CmdRunAction id=42)
    R->>R: run_action()
    R->>S: add_event(CmdOutputObservation cause=42)
    S-->>C: on_event(CmdOutputObservation)
    Note over C: _pending_action.id == cause, clear pending, step agent
```

Key producers of `_cause`:

| Producer | Code | Observation |
|----------|------|-------------|
| Runtime | `Runtime._handle_action()` sets `observation._cause = event.id` | Results of runnable actions |
| Memory | `Memory._on_event()` in `openhands/memory/memory.py` | `RecallObservation` or `NullObservation` answering a `RecallAction` |
| Controller | `AgentController._reset()` | `ErrorObservation` for a pending action that was never executed |

`get_pairs_from_events()` in `openhands/events/utils.py` uses the same rule to rebuild `(Action, Observation)` tuples from a flat history for evaluation tooling.

## Tool call metadata

When an agent uses native function calling (see [Function Calling and Message Formatting](6.2-Function-Calling-and-Message-Formatting.md)), each action produced from an LLM tool call carries a `ToolCallMetadata` (`openhands/events/tool.py`):

| Field | Meaning |
|-------|---------|
| `function_name` | Tool name the LLM called |
| `tool_call_id` | Provider tool call id; needed to send the tool result back |
| `model_response` | The full litellm `ModelResponse` that contained the call |
| `total_calls_in_response` | Number of tool calls in that response (parallel tool calls) |

The runtime copies the action's metadata onto its observation (`observation.tool_call_metadata = event.tool_call_metadata`), and the controller copies it onto synthesized `ErrorObservation`s and `AgentDelegateObservation`s. `ConversationMemory` (see [Conversation Memory](7.1-Conversation-Memory.md)) uses it to reconstruct assistant tool-call messages and their matching tool-result messages.

## Other enums in `event.py`

| Enum | Values | Used by |
|------|--------|---------|
| `FileEditSource` | `LLM_BASED_EDIT`, `OH_ACI` | `FileEditAction.impl_source`, `FileEditObservation.impl_source` |
| `FileReadSource` | `OH_ACI`, `DEFAULT` | `FileReadAction.impl_source`, `FileReadObservation.impl_source` |
| `RecallType` | `WORKSPACE_CONTEXT`, `KNOWLEDGE` | `RecallAction.recall_type`, `RecallObservation.recall_type` |

## Schema enums (`openhands/core/schema/`)

### `ActionType`

String values stored in each action's `action` field and used as the discriminator during deserialization (`ACTION_TYPE_TO_CLASS`). The runtime also dispatches on it: `Runtime.run_action()` calls `getattr(self, action.action)(action)`, so a runtime implements a method named after each runnable action type (`run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`).

| Value | Class |
|-------|-------|
| `message` | `MessageAction` |
| `system` | `SystemMessageAction` |
| `read` / `write` / `edit` | `FileReadAction` / `FileWriteAction` / `FileEditAction` |
| `run` / `run_ipython` | `CmdRunAction` / `IPythonRunCellAction` |
| `browse` / `browse_interactive` | `BrowseURLAction` / `BrowseInteractiveAction` |
| `call_tool_mcp` | `MCPAction` |
| `delegate` | `AgentDelegateAction` |
| `think` | `AgentThinkAction` |
| `finish` / `reject` | `AgentFinishAction` / `AgentRejectAction` |
| `null` | `NullAction` |
| `change_agent_state` | `ChangeAgentStateAction` |
| `recall` | `RecallAction` |
| `condensation` / `condensation_request` | `CondensationAction` / `CondensationRequestAction` |
| `task_tracking` | `TaskTrackingAction` |
| `start`, `pause`, `resume`, `stop`, `push`, `send_pr` | Declared but have no corresponding action class in `openhands/events/action/` |

### `ObservationType`

| Value | Class |
|-------|-------|
| `read` / `write` / `edit` | `FileReadObservation` / `FileWriteObservation` / `FileEditObservation` |
| `browse` | `BrowserOutputObservation` |
| `run` / `run_ipython` | `CmdOutputObservation` / `IPythonRunCellObservation` |
| `delegate` | `AgentDelegateObservation` |
| `error` / `success` / `null` | `ErrorObservation` / `SuccessObservation` / `NullObservation` |
| `think` | `AgentThinkObservation` |
| `agent_state_changed` | `AgentStateChangedObservation` |
| `user_rejected` | `UserRejectObservation` |
| `condense` | `AgentCondensationObservation` |
| `recall` | `RecallObservation` |
| `mcp` | `MCPObservation` |
| `download` | `FileDownloadObservation` |
| `task_tracking` | `TaskTrackingObservation` |
| `chat`, `message` | Declared, no corresponding observation class |

### `AgentState`

The lifecycle state of an agent, held in `State.agent_state` and broadcast via `AgentStateChangedObservation`.

| State | Meaning |
|-------|---------|
| `LOADING` | Initial state; also the state after `State.restore_from_session()` |
| `RUNNING` | The controller steps the agent |
| `AWAITING_USER_INPUT` | Agent sent a `MessageAction` with `wait_for_response=True`, or the user rejected an action |
| `PAUSED` | Paused by the user |
| `STOPPED` | Stopped (also set by `AgentController.close()`) |
| `FINISHED` | Agent emitted `AgentFinishAction` |
| `REJECTED` | Agent emitted `AgentRejectAction` |
| `ERROR` | Exception, stuck loop, or control-flag limit |
| `AWAITING_USER_CONFIRMATION` | Confirmation mode: a risky action waits for approval |
| `USER_CONFIRMED` / `USER_REJECTED` | User's answer to a confirmation request |
| `RATE_LIMITED` | LLM rate limiting, retries still in progress |

See [Agent Controller](4-Agent-Controller.md) for the state machine.

## How the pieces interact

```mermaid
flowchart LR
    U["User / Frontend"] -->|"MessageAction (USER)"| ES[(EventStream)]
    AC[AgentController] -->|"Actions (AGENT)"| ES
    RT[Runtime] -->|"Observations"| ES
    MEM[Memory] -->|"RecallObservation"| ES
    ES -->|AGENT_CONTROLLER| AC
    ES -->|RUNTIME| RT
    ES -->|MEMORY| MEM
    ES -->|SERVER| SRV["Server / websocket"]
    ES -->|write| FS[("FileStore: events/*.json")]
```

1. A user message enters the stream with source `USER`.
2. The controller reacts by emitting a `RecallAction`; `Memory` answers with a `RecallObservation` (workspace context or microagent knowledge).
3. The controller calls `Agent.step(state)`, which returns an action. Runnable actions become the controller's *pending action*.
4. The runtime executes runnable actions and emits observations with `cause` set.
5. The observation unblocks the controller, which steps again.
6. Every event is persisted to the `FileStore` and streamed to the UI via the `SERVER` subscriber.

The end-to-end loop is described in [Core Agent Loop](2.1-Core-Agent-Loop.md).

## Extension points

- **New action / observation type**: subclass `Action` or `Observation` as a `@dataclass`, give it a unique `action` / `observation` string (add it to `ActionType` / `ObservationType`), and register the class in the `actions` tuple in `openhands/events/serialization/action.py` or the `observations` tuple in `openhands/events/serialization/observation.py`. Otherwise it cannot be read back from storage.
- **New runnable action**: set `runnable: ClassVar[bool] = True` and implement a method named after the action type on the runtime (see [Runtime Base and Lifecycle](8.1-Runtime-Base-and-Lifecycle.md)).
- **New subscriber**: add a value to `EventStreamSubscriber` and call `EventStream.subscribe()` (see [Event Stream and Storage](3.3-Event-Stream-and-Storage.md)).
