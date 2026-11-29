3-Agent Controller
# Agent Controller

Package: `openhands/controller/`

| File | Responsibility |
|------|----------------|
| `agent_controller.py` | `AgentController`: event handling, stepping, state transitions, confirmation, delegation |
| `agent.py` | `Agent` abstract base class and agent registry |
| `state/state.py` | `State` dataclass: history, flags, metrics, persistence |
| `state/state_tracker.py` | `StateTracker`: history initialization, saving, control-flag checks |
| `state/control_flags.py` | `IterationControlFlag`, `BudgetControlFlag` |
| `stuck.py` | `StuckDetector`: loop/monologue detection |
| `replay.py` | `ReplayManager`: deterministic trajectory replay |
| `action_parser.py` | Legacy text response parsers |

## AgentController

Constructor highlights (`agent_controller.py`):

- Subscribes to the stream as `EventStreamSubscriber.AGENT_CONTROLLER`, except when it is a delegate.
- Builds a `StateTracker` and an initial `State`. That state is restored from a previous session, inherited from a parent, or fresh.
- Creates a `StuckDetector` and a `ReplayManager`.
- Stores the `SecurityAnalyzer` taken from the runtime.
- Publishes the agent's `SystemMessageAction`: the system prompt plus tool schemas (`_add_system_message`).

### Event handling

```mermaid
flowchart TD
    E["on_event(event)"] --> D{"delegate active?"}
    D -- "yes, still running" --> FWD["delegate._on_event(event)"]
    D -- "yes, finished/errored" --> END["end_delegate()"]
    D -- no --> H["_on_event"]
    H --> HIST["state_tracker.add_history"]
    HIST --> T{"Action or Observation?"}
    T -- Action --> HA["_handle_action"]
    T -- Observation --> HO["_handle_observation"]
    HA --> S{"should_step?"}
    HO --> S
    S -- yes --> STEP["_step_with_exception_handling -> _step"]
```

`_handle_action` dispatches on the action type:
- `ChangeAgentStateAction` calls `set_agent_state_to`.
- `MessageAction` from the user emits a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, `KNOWLEDGE` afterwards), sets it as pending, and moves to `RUNNING`. From the agent with `wait_for_response`, it moves to `AWAITING_USER_INPUT`.
- `AgentDelegateAction` starts a delegate (see below).
- `AgentFinishAction` / `AgentRejectAction` store `outputs` and move to `FINISHED` / `REJECTED`.

### The `_step()` pipeline

1. Guard: state must be `RUNNING` and no `_pending_action`.
2. `state_tracker.sync_budget_flag_with_metrics()`: refresh spend from all LLMs.
3. `_is_stuck()`: if stuck, raise `AgentStuckInLoopError` and move to `ERROR`.
4. `state_tracker.run_control_flags()`: raise if the iteration or budget limit has been hit.
5. Obtain the action. In replay mode it comes from `ReplayManager.step()`. Otherwise it is `agent.step(state)`.
   - `LLMMalformedActionError`, `LLMNoActionError`, `FunctionCallValidationError`, and similar errors become an `ErrorObservation` that is fed back to the agent.
   - Context-window errors become a `CondensationRequestAction` if history truncation is enabled.
6. For runnable actions in confirmation mode: run the security analyzer, then mark the action `AWAITING_CONFIRMATION` if its risk is `HIGH`, or `UNKNOWN` with no analyzer configured. In CLI mode every action is marked.
7. Set `_pending_action`, attach metrics for the frontend (`_prepare_metrics_for_frontend`), and publish the action.

### Exception handling
`_react_to_exception` maps errors to a `RuntimeStatus`, such as `ERROR_LLM_AUTHENTICATION`, `ERROR_LLM_SERVICE_UNAVAILABLE`, `ERROR_LLM_OUT_OF_CREDITS`, or `ERROR_LLM_CONTENT_POLICY_VIOLATION`, and then moves the agent to `ERROR`. A `RateLimitError` moves the agent to `RATE_LIMITED` while retries are still in progress, and to `ERROR` once they are exhausted. The error text is stored in `state.last_error` and reported through `status_callback`, so the UI can show it. `_reset()` makes sure a pending tool-call action receives a synthetic `ErrorObservation`. This keeps tool-call/tool-result pairs valid for the LLM.

## State

`State` (`state/state.py`) is a dataclass that is pickled to the file store. Its fields include:

- `session_id`, `user_id`
- `iteration_flag: IterationControlFlag`, `budget_flag: BudgetControlFlag | None`
- `history: list[Event]`, `start_id`, `end_id`: the slice of the stream this agent owns
- `agent_state`, `resume_state`, `last_error`, `confirmation_mode`
- `delegate_level`, `parent_metrics_snapshot`, `parent_iteration`
- `metrics: Metrics`, `extra_data` (for example condenser metadata), `inputs`, `outputs`
- the `view` property (via `memory/view.py`), which applies condensation semantics to `history`

`RESUMABLE_STATES` (`RUNNING`, `PAUSED`, `AWAITING_USER_INPUT`, `FINISHED`) determine whether a restored state is resumed.

## Control flags

`control_flags.py` defines generic limits:

- `IterationControlFlag`: increments on every step. When it reaches `max_value` it raises. In interactive mode the user can continue, and `increase_limit` adds `limit_increase_amount`.
- `BudgetControlFlag`: tracks accumulated USD cost against `max_budget_per_task`.

When the agent goes from `ERROR` back to `RUNNING`, `StateTracker.maybe_increase_control_flags_limits(headless_mode)` raises the limits. It does so only in non-headless mode.

## Stuck detection

`StuckDetector.is_stuck(headless_mode)` checks the history. In interactive mode it only looks at events after the last user message. It detects:

1. the same action producing the same observation 4 times;
2. the same action producing errors 3 times (including repeated syntax errors);
3. an agent monologue: 3 identical consecutive agent `MessageAction`s with no observation in between;
4. an alternating A-B-A-B action/observation pattern over 6 steps;
5. repeated context-window-error condensation loops.

## Delegation (multi-agent)

```mermaid
sequenceDiagram
    participant P as Parent controller
    participant ES as EventStream
    participant D as Delegate controller
    P->>P: AgentDelegateAction(agent="BrowsingAgent", inputs)
    P->>D: start_delegate(): new Agent + State(delegate_level+1, start_id=latest+1)
    P->>ES: MessageAction("TASK: ...", source=USER)
    loop while delegate not finished
        ES-->>P: on_event
        P->>D: forward to delegate._on_event
    end
    D-->>P: FINISHED / REJECTED / ERROR
    P->>P: end_delegate(): merge iteration count, close delegate
    P->>ES: AgentDelegateObservation(outputs)
```

The delegate does not subscribe to the stream itself; the parent forwards events to it. The delegate shares the parent's iteration and budget flags and its global `Metrics`, so limits apply to the whole task.

## Replay

When `replay_trajectory_path` is set, or `replay_json` is passed to the server, `ReplayManager` takes a serialized trajectory and yields the recorded agent actions in place of calls to the LLM. Tests and debugging use this.

## Agent registry

`Agent.register(name, cls)` / `Agent.get_cls(name)` keep a class-level registry. Built-in agents register themselves when `openhands.agenthub` is imported. Custom agents can be registered from config via `[agent.<Name>] classpath = "pkg.module.Class"` (`core/config/utils.py:register_custom_agents`).
