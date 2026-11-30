4-Event System

# Event System

The event system (`openhands/events/`) is the backbone of OpenHands. Every interaction between the user, the agent and the sandbox is recorded as an `Event` and published on a per-conversation `EventStream`. Components never call each other directly for the main loop; they subscribe to the stream and react to events.

## Core types

| Type | File | Role |
|---|---|---|
| `Event` | `openhands/events/event.py` | Dataclass base. Private attributes `_id`, `_timestamp`, `_source`, `_cause`, `_timeout`, `_llm_metrics`, `_tool_call_metadata`, `_response_id` are exposed as properties. |
| `EventSource` | `openhands/events/event.py` | `AGENT`, `USER`, `ENVIRONMENT`. Set by `EventStream.add_event`. |
| `Action` | `openhands/events/action/action.py` | Something an actor wants to do. Class attribute `runnable` marks actions the runtime executes. |
| `Observation` | `openhands/events/observation/observation.py` | Result of an action or a change in the environment. Has `content`. |
| `RecallType` | `openhands/events/event.py` | `WORKSPACE_CONTEXT` or `KNOWLEDGE`, used by `RecallAction`. |
| `ToolCallMetadata` | `openhands/events/tool.py` | Links an action and its observation to the LLM tool call that produced it. |

The `cause` field of an observation holds the `id` of the action it answers. The controller uses this to decide when a pending action has completed.

## EventStream

`EventStream` (`openhands/events/stream.py`) extends `EventStore` and adds publish/subscribe.

```mermaid
flowchart LR
    P1[AgentController] -- add_event --> ES
    P2[Runtime] -- add_event --> ES
    P3[Memory] -- add_event --> ES
    P4[Session / WebSocket] -- add_event --> ES
    ES[EventStream] --> W[(FileStore<br/>events/N.json)]
    ES --> Q[queue.Queue]
    Q --> T[_process_queue thread]
    T --> S1[agent_controller callback]
    T --> S2[runtime callback]
    T --> S3[memory callback]
    T --> S4[server callback]
    T --> S5[main / resolver / test]
```

`add_event(event, source)`:

1. Rejects events that already have an id (this prevents a handler from re-publishing the event it received).
2. Sets `_timestamp`, `_source` and assigns the next id under a lock.
3. Serializes with `event_to_dict`, masks secrets with `_replace_secrets` (every registered secret value becomes `<secret_hidden>`, top-level metadata fields are skipped), and deserializes again so subscribers only see masked data.
4. Writes `events/<id>.json` to the `FileStore`. Every 25 events (`cache_size`) a page file is also written so that reads of long histories are fast.
5. Puts the event on an internal queue.

A daemon thread runs `_process_queue`. For each event it calls every subscriber callback, sorted by subscriber id. Each `(subscriber_id, callback_id)` pair has its own single-worker `ThreadPoolExecutor` with its own asyncio loop, so a slow subscriber does not block the others, while each subscriber still sees events in order.

Subscriber ids are defined in `EventStreamSubscriber`: `AGENT_CONTROLLER`, `RESOLVER`, `SERVER`, `RUNTIME`, `MEMORY`, `MAIN`, `TEST`.

## EventStore and reading history

`EventStore` (`openhands/events/event_store.py`) implements `EventStoreABC`:

- `cur_id` is computed lazily by listing the `events/` directory, which lets a conversation resume after a restart.
- `search_events(start_id, end_id, reverse, filter, limit)` iterates events using cached pages when available.
- `get_event`, `get_latest_event`, `get_latest_event_id`, `filtered_events_by_source`.

`EventFilter` (`openhands/events/event_filter.py`) filters by type (include/exclude), source, date range, hidden flag and a case-insensitive text query.

`NestedEventStore` (`openhands/events/nested_event_store.py`) implements the same ABC by reading events over HTTP from a nested OpenHands server. It is used by the Docker nested conversation manager. `AsyncEventStoreWrapper` lets async code iterate an event store.

## Storage layout

Paths come from `openhands/storage/locations.py`:

| Path | Content |
|---|---|
| `sessions/<sid>/` or `users/<user_id>/conversations/<sid>/` | Conversation directory |
| `.../events/<id>.json` | One serialized event |
| `.../event_cache/<start>-<end>.json` | Page of 25 events |
| `.../metadata.json` | `ConversationMetadata` |
| `.../agent_state.pkl` | Pickled `State` |
| `.../conversation_stats.pkl` | Per-service LLM metrics |
| `.../init.json`, `exp_config.json`, `llm_registry.json` | Init data and experiment config |

## Serialization

`openhands/events/serialization/` converts events to and from dictionaries:

- `event_to_dict` puts `id`, `timestamp`, `source`, `message`, `cause`, `tool_call_metadata`, `llm_metrics` at the top level. Actions get `action` plus an `args` dict. Observations get `observation`, `content` and an `extras` dict.
- `event_from_dict` dispatches to `action_from_dict` or `observation_from_dict`, which look up the class through `ACTION_TYPE_TO_CLASS` and `OBSERVATION_TYPE_TO_CLASS` and handle deprecated field names.
- `event_to_trajectory` produces the format written by `save_trajectory_path` and read by trajectory replay (screenshots are removed unless requested).
- `truncate_content` cuts very long observation text in the middle.

The same JSON format is sent to the browser over Socket.IO, so the frontend types in `frontend/src/types/core/` mirror it.

## Related pages

- [4.1-Actions and Observations](4.1-Actions_and_Observations.md)
- [5-Agent Controller](5-Agent_Controller.md)
