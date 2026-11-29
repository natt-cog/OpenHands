3-Event System
# Event System

Everything that happens in an OpenHands conversation is an **event**. The agent's decisions, the user's messages, command output, file contents, agent state changes and microagent recalls all travel as events through a single per-conversation `EventStream`. This page covers the event model. The subpages describe the concrete [Actions and Observations](3.1-Actions%20and%20Observations.md) and the [Event Stream and Persistence](3.2-Event%20Stream%20and%20Persistence.md) machinery.

Source: `openhands/events/`, `openhands/core/schema/`.

## The Event base class

`openhands/events/event.py` defines `Event`, a dataclass whose framework-managed fields are private attributes exposed through properties:

| Property | Backing field | Meaning |
|---|---|---|
| `id` | `_id` | Monotonic integer assigned by `EventStream.add_event`; `Event.INVALID_ID` (-1) until stored |
| `timestamp` | `_timestamp` | ISO timestamp set when the event is added |
| `source` | `_source` | `EventSource.AGENT`, `USER` or `ENVIRONMENT` |
| `cause` | `_cause` | The `id` of the action that produced this observation |
| `timeout` | `_timeout` | Hard timeout used by the runtime (`set_hard_timeout`) |
| `llm_metrics` | `_llm_metrics` | Snapshot of accumulated LLM `Metrics`, attached for the frontend |
| `tool_call_metadata` | `_tool_call_metadata` | Links an action or observation to an LLM tool call (`ToolCallMetadata` in `openhands/events/tool.py`) |
| `response_id` | `_response_id` | LLM response id that produced the action |

Related enums in the same file:

- `EventSource`: `agent`, `user`, `environment`.
- `FileEditSource` (`llm_based_edit`, `oh_aci`) and `FileReadSource` (`oh_aci`, `default`): which implementation handled a file operation.
- `RecallType`: `workspace_context` (first user message) and `knowledge` (keyword-triggered microagents).

## Two families: Action and Observation

```mermaid
classDiagram
    class Event {
        +id
        +timestamp
        +source
        +cause
        +timeout
        +tool_call_metadata
        +llm_metrics
    }
    class Action {
        +runnable: ClassVar bool
        +security_risk
        +confirmation_state
    }
    class Observation {
        +content: str
    }
    Event <|-- Action
    Event <|-- Observation
    Action <|-- CmdRunAction
    Action <|-- FileEditAction
    Action <|-- MessageAction
    Action <|-- AgentFinishAction
    Action <|-- MCPAction
    Observation <|-- CmdOutputObservation
    Observation <|-- FileEditObservation
    Observation <|-- ErrorObservation
    Observation <|-- AgentStateChangedObservation
    Observation <|-- RecallObservation
```

- **Actions** (`openhands/events/action/`) express intent. Every action class has a string `action` field whose value comes from `ActionType` (`openhands/core/schema/action.py`). The class variable `runnable` marks actions that a `Runtime` must execute (commands, file operations, browsing, MCP calls). Non-runnable actions (messages, think, finish, delegate, recall, condensation) are handled by the controller, the memory or the agent itself.
- **Observations** (`openhands/events/observation/`) report results. Each has an `observation` field from `ObservationType` (`openhands/core/schema/observation.py`) and a `content` string. The `cause` property ties an observation back to the action that triggered it, which is how the controller knows its pending action is complete.

Security-related fields on actions are defined in `openhands/events/action/action.py`:

- `ActionConfirmationStatus`: `confirmed`, `rejected`, `awaiting_confirmation`.
- `ActionSecurityRisk`: `UNKNOWN` (-1), `LOW` (0), `MEDIUM` (1), `HIGH` (2).

## Agent state schema

`openhands/core/schema/agent.py` defines `AgentState`, the lifecycle the controller publishes through `AgentStateChangedObservation`:

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> RUNNING: first user message
    RUNNING --> AWAITING_USER_INPUT: agent message with wait_for_response
    AWAITING_USER_INPUT --> RUNNING: user message
    RUNNING --> AWAITING_USER_CONFIRMATION: risky action in confirmation mode
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED
    AWAITING_USER_CONFIRMATION --> USER_REJECTED
    USER_CONFIRMED --> RUNNING: observation arrives
    USER_REJECTED --> AWAITING_USER_INPUT
    RUNNING --> PAUSED
    PAUSED --> RUNNING
    RUNNING --> RATE_LIMITED: LLM rate limit, retrying
    RATE_LIMITED --> RUNNING
    RUNNING --> FINISHED: AgentFinishAction
    RUNNING --> REJECTED: AgentRejectAction
    RUNNING --> ERROR: exception or limit hit
    ERROR --> RUNNING: user continues
    RUNNING --> STOPPED
    FINISHED --> [*]
    STOPPED --> [*]
```

## Serialization

`openhands/events/serialization/` converts events to and from JSON-ready dicts:

- `event_to_dict(event)` writes the top-level keys (`id`, `timestamp`, `source`, `message`, `cause`, `action` or `observation`, `tool_call_metadata`, `llm_metrics`, ...). Action fields go under `args`; observation fields go under `content` plus `extras`.
- `event_from_dict(data)` dispatches to `action_from_dict` or `observation_from_dict`, which look up the class in `ACTION_TYPE_TO_CLASS` / `OBSERVATION_TYPE_TO_CLASS` and apply backward-compatibility shims (`handle_action_deprecated_args`, `handle_observation_deprecated_extras`).
- `event_to_trajectory()` produces the trajectory format used by `save_trajectory_path` and replay; `truncate_content()` trims oversized content.

The same dict format is used on disk, over the WebSocket to the frontend, and over HTTP to the sandbox's action execution server, so one serializer serves every boundary.

## Filtering and pairing helpers

- `EventFilter` (`event_filter.py`) filters by type (include/exclude), source, date range, free-text query and `hidden` flag. The controller's `StateTracker` uses it to keep `NullAction`, `NullObservation`, `ChangeAgentStateAction` and `AgentStateChangedObservation` out of agent history.
- `get_pairs_from_events()` (`utils.py`) pairs actions with their observations.
- `NestedEventStore` (`nested_event_store.py`) implements the read API over HTTP against a nested OpenHands server (used by the Docker nested conversation manager).
