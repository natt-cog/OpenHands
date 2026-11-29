4-Event System
# Event System

The event system (`openhands/events/`) is the backbone of OpenHands. Components communicate by appending typed events to a conversation's `EventStream` and reacting to events from others.

## Event base class

`openhands/events/event.py` defines `Event`, a dataclass whose metadata is kept in underscore attributes and exposed through properties:

| Property | Meaning |
|----------|---------|
| `id` | Sequential integer assigned by `EventStream.add_event` (`INVALID_ID = -1` before that) |
| `timestamp` | ISO timestamp set when added |
| `source` | `EventSource.AGENT`, `USER` or `ENVIRONMENT` |
| `cause` | ID of the event that caused this one. Observations point to their action |
| `timeout` / `set_hard_timeout()` | Execution timeout for runnable actions. Setting it can also make the action `blocking` |
| `llm_metrics` | Snapshot of `Metrics` (cost, tokens) attached for the frontend |
| `tool_call_metadata` | `ToolCallMetadata` linking an action to the LLM tool call (`function_name`, `tool_call_id`, `model_response`, `total_calls_in_response`) |
| `response_id` | LLM response ID |

Two subclasses split the hierarchy:

```mermaid
classDiagram
    Event <|-- Action
    Event <|-- Observation
    class Event {
        id
        timestamp
        source
        cause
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
```

* **Action**: a request to do something. `runnable = True` means the runtime should run it. The `action` string field is the type discriminator (see `openhands/core/schema/action.py::ActionType`).
* **Observation**: the result of an action or an environment change. `observation` is the discriminator (`ObservationType`). `content` holds the main text.

The full catalog is in [Actions and Observations](4.1-Actions-and-Observations.md).

## Other enums

* `EventSource`: `agent`, `user`, `environment`.
* `RecallType`: `workspace_context` (first user message: repository and runtime info plus microagents) and `knowledge` (keyword-triggered microagents).
* `FileEditSource` (`llm_based_edit`, `oh_aci`) and `FileReadSource` (`oh_aci`, `default`) choose the editing or reading implementation.
* `ActionConfirmationStatus`: `confirmed`, `rejected`, `awaiting_confirmation`.
* `ActionSecurityRisk`: `UNKNOWN = -1`, `LOW = 0`, `MEDIUM = 1`, `HIGH = 2`.

## Serialization

`openhands/events/serialization/`:
* `event_to_dict(event)` produces `{id, timestamp, source, message, cause, action|observation, args|content+extras, tool_call_metadata, llm_metrics, …}`. Action fields go under `args`. Observation fields other than `content` go under `extras`.
* `event_from_dict(data)` dispatches on the presence of `action` or `observation` to `action_from_dict` / `observation_from_dict`, using the `ACTION_TYPE_TO_CLASS` and `OBSERVATION_TYPE_TO_CLASS` maps, then restores the underscore metadata.
* `event_to_trajectory(event, include_screenshots)` strips heavy browser fields (`dom_object`, `axtree_object`, optionally `screenshot` and `set_of_marks`) for trajectory export.

This JSON shape is the wire format used by Socket.IO (`oh_event` / `oh_user_action`), the storage format on disk, and the format of trajectory files.

## Filtering

`EventFilter` (`event_filter.py`) supports `include_types`, `exclude_types`, `source`, `start_date`, `end_date`, `query` (text search) and `exclude_hidden`. The controller's `StateTracker` uses an `agent_history_filter` to keep backend-only events out of the agent's history (for example `NullAction`, `NullObservation`, `ChangeAgentStateAction`, `AgentStateChangedObservation`).

## Sub-pages

* [Actions and Observations](4.1-Actions-and-Observations.md): every event type and who produces and consumes it.
* [Event Stream and Persistence](4.2-Event-Stream-and-Persistence.md): pub/sub mechanics, secrets masking, on-disk layout, paging cache.
