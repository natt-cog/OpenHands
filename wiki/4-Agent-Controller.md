4-Agent Controller
# Agent Controller

`openhands/controller/agent_controller.py` defines `AgentController`, the component that drives an agent. It subscribes to the `EventStream`, keeps the conversation `State`, decides when the agent should take a step, applies limits and security policies, and publishes the agent's actions.

# Construction

```python
AgentController(
    agent, event_stream, conversation_stats, iteration_delta,
    budget_per_task_delta=None, agent_to_llm_config=None, agent_configs=None,
    sid=None, file_store=None, user_id=None, confirmation_mode=False,
    initial_state=None, is_delegate=False, headless_mode=True,
    status_callback=None, replay_events=None, security_analyzer=None,
)
```

On creation the controller:

- subscribes to `EventStreamSubscriber.AGENT_CONTROLLER` (delegates do not subscribe; their parent forwards events);
- creates a `StateTracker` and calls `set_initial_state` (restoring a saved `State` when given);
- creates a `StuckDetector` and a `ReplayManager`;
- publishes the agent's `SystemMessageAction` (`_add_system_message`) if the history does not already start with one.

# Event handling

```mermaid
flowchart TB
    E[EventStream callback on_event] --> D{delegate active?}
    D -- yes, delegate running --> F[forward to delegate._on_event]
    D -- delegate finished --> END[end_delegate]
    D -- no --> H{event.hidden?}
    H -- yes --> X[ignore]
    H -- no --> A[state_tracker.add_history]
    A --> T{Action or Observation?}
    T -- Action --> HA[_handle_action]
    T -- Observation --> HO[_handle_observation]
    HA --> S{should_step?}
    HO --> S
    S -- yes --> STEP[_step_with_exception_handling → _step]
```

## `_handle_action`

| Action | Behaviour |
|---|---|
| `ChangeAgentStateAction` | `set_agent_state_to(new_state)` |
| `MessageAction` from user | Emits a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, `KNOWLEDGE` afterwards), stores it as the pending action, sets state to `RUNNING` |
| `MessageAction` from agent with `wait_for_response` | Sets state to `AWAITING_USER_INPUT` |
| `AgentDelegateAction` | `start_delegate(action)` and publishes a `MessageAction("TASK: ...")` for the delegate |
| `AgentFinishAction` | Stores outputs, sets `FINISHED` |
| `AgentRejectAction` | Stores outputs, sets `REJECTED` |

## `_handle_observation`

- If the observation's `cause` equals the pending action id, the pending action is cleared (unless it is still awaiting confirmation).
- `USER_CONFIRMED` resumes `RUNNING`; `USER_REJECTED` moves to `AWAITING_USER_INPUT`.

## `should_step(event)`

The controller steps when it receives: a user `MessageAction`; an agent `MessageAction` that does not wait for input; an `AgentDelegateAction`; a `CondensationAction` or `CondensationRequestAction`; or any observation except `AgentStateChangedObservation` and `NullObservation` (a `NullObservation` with a positive `cause` does trigger a step).

# The step: `_step()`

```mermaid
flowchart TB
    S0([_step]) --> C1{state RUNNING<br/>and no pending action?}
    C1 -- no --> R0([return])
    C1 -- yes --> B[sync budget flag with metrics]
    B --> ST{_is_stuck?}
    ST -- yes --> ERR1[AgentStuckInLoopError → ERROR]
    ST -- no --> CF[run_control_flags<br/>iteration / budget limits]
    CF --> RP{replay active?}
    RP -- yes --> A1[action = replay_manager.step]
    RP -- no --> A2[action = agent.step state]
    A2 -.LLM / parse errors.-> EO[publish ErrorObservation]
    A2 -.context window error.-> CR{enable_history_truncation?}
    CR -- yes --> CRA[publish CondensationRequestAction]
    CR -- no --> ERR2[raise LLMContextWindowExceedError]
    A1 & A2 --> RUN{runnable action?}
    RUN -- yes --> CONF{confirmation_mode and<br/>CmdRun / IPython / BrowseInteractive /<br/>FileEdit / FileRead?}
    CONF -- yes --> SA[security analyzer → risk]
    SA --> RISK{HIGH, or UNKNOWN<br/>without analyzer?}
    RISK -- yes --> AW[confirmation_state = AWAITING_CONFIRMATION]
    RUN -- yes --> PEND[set _pending_action]
    AW --> STATE[state → AWAITING_USER_CONFIRMATION]
    PEND --> M[attach llm_metrics for frontend]
    M --> PUB[event_stream.add_event action, AGENT]
```

Errors that the agent can recover from (`LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `FunctionCallValidationError`, `FunctionCallNotExistsError`) become `ErrorObservation`s so the LLM sees and fixes its mistake on the next step.

# State transitions

`set_agent_state_to(new_state)`:

- `STOPPED` / `ERROR` → `_reset()`: if a tool-call action was pending, an `ErrorObservation` is emitted so that the LLM history stays consistent (every tool call has a result).
- `ERROR` → `RUNNING` (user resumes) → `state_tracker.maybe_increase_control_flags_limits(headless_mode)`.
- `USER_CONFIRMED` / `USER_REJECTED` → the pending action is re-published with `confirmation_state` `CONFIRMED` / `REJECTED`.
- Always publishes `AgentStateChangedObservation` (source `ENVIRONMENT`) and calls `save_state()`.

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> AWAITING_USER_INPUT
    LOADING --> RUNNING
    AWAITING_USER_INPUT --> RUNNING: user message
    RUNNING --> AWAITING_USER_INPUT: agent asks
    RUNNING --> AWAITING_USER_CONFIRMATION
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED
    AWAITING_USER_CONFIRMATION --> USER_REJECTED
    USER_CONFIRMED --> RUNNING
    USER_REJECTED --> AWAITING_USER_INPUT
    RUNNING --> PAUSED
    PAUSED --> RUNNING
    RUNNING --> FINISHED
    RUNNING --> REJECTED
    RUNNING --> ERROR
    RUNNING --> RATE_LIMITED
    RATE_LIMITED --> RUNNING
    ERROR --> RUNNING: user resumes
    RUNNING --> STOPPED
```

# Exception mapping

`_react_to_exception(e)` records `state.last_error`, sets `ERROR` (or `RATE_LIMITED` for `RateLimitError` while retries remain) and calls `status_callback` with a `RuntimeStatus` such as `ERROR_LLM_AUTHENTICATION`, `ERROR_LLM_SERVICE_UNAVAILABLE`, `ERROR_LLM_INTERNAL_SERVER_ERROR`, `ERROR_LLM_OUT_OF_CREDITS` or `ERROR_LLM_CONTENT_POLICY_VIOLATION`, which the server forwards to the UI.

# Other public methods

| Method | Purpose |
|---|---|
| `get_state()`, `get_agent_state()` | Accessors |
| `get_trajectory(include_screenshots)` | Serialized history for export |
| `save_state()` | Persist `State` via `StateTracker` |
| `close(set_stop_state=True)` | Stop, unsubscribe, persist |
| `_first_user_message()` | Cached lookup used for recall type and user intent |

Sub-pages: 4.1-State and Control Flags, 4.2-Delegation Replay and Stuck Detection.
