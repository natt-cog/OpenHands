5-Agent Controller
# Agent Controller

`AgentController` (`openhands/controller/agent_controller.py`) drives the agent loop. It owns the `State`, listens to the `EventStream`, decides when the agent should take a step, enforces limits, handles confirmation and delegation, and turns exceptions into agent states.

## Construction

```python
AgentController(
    agent, event_stream, conversation_stats,
    iteration_delta,            # max iterations (config.max_iterations or user setting)
    budget_per_task_delta,      # max USD per task
    agent_to_llm_config, agent_configs,  # for delegates
    sid, file_store, user_id,
    confirmation_mode, initial_state,
    is_delegate, headless_mode,
    status_callback, replay_events, security_analyzer,
)
```

On init it:
1. Subscribes `on_event` as `EventStreamSubscriber.AGENT_CONTROLLER`. Delegates do not subscribe; the parent forwards events to them.
2. Creates a `StateTracker`, which builds or restores `State` and rebuilds `state.history` from the event stream.
3. Creates a `StuckDetector` and a `ReplayManager`.
4. Adds the agent's `SystemMessageAction`, unless the history already has a user message or system message.

## Event handling

```mermaid
flowchart TD
    E[on_event] --> D{delegate active?}
    D -- yes, delegate still running --> FWD[delegate._on_event]
    D -- yes, delegate finished/errored --> END[end_delegate]
    D -- no --> H[_on_event]
    H --> HID{hidden?}
    HID -- yes --> X[ignore]
    HID -- no --> ADD[state_tracker.add_history]
    ADD --> T{Action or Observation}
    T -- Action --> HA[_handle_action]
    T -- Observation --> HO[_handle_observation]
    HA --> SS{should_step?}
    HO --> SS
    SS -- yes --> STEP[_step_with_exception_handling]
```

`_handle_action`:
* `ChangeAgentStateAction` → `set_agent_state_to(...)`.
* `MessageAction` from the **user** → emits a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, `KNOWLEDGE` otherwise), marks it as the pending action, and switches to `RUNNING`. A message from the **agent** with `wait_for_response` → `AWAITING_USER_INPUT`.
* `AgentDelegateAction` → `start_delegate` and, if a `task` input is present, posts `MessageAction("TASK: …")` as the user and sets the delegate to `RUNNING`.
* `AgentFinishAction` / `AgentRejectAction` → copies `outputs` and moves to `FINISHED` / `REJECTED`.

`_handle_observation` clears `_pending_action` when an observation's `cause` matches the pending action's ID. It also resolves the confirmation states (`USER_CONFIRMED` → `RUNNING`, `USER_REJECTED` → `AWAITING_USER_INPUT`).

`should_step(event)` returns `True` for: user messages; agent messages while not awaiting input; delegate, condensation and condensation-request actions; any observation except `AgentStateChangedObservation` and `NullObservation`. The exception is a `NullObservation` caused by a `RecallAction` (cause > 0), which does trigger a step.

## The step

```mermaid
flowchart TD
    S[_step] --> R{state == RUNNING?}
    R -- no --> STOP[return]
    R -- yes --> P{pending action?}
    P -- yes --> STOP
    P -- no --> B[sync budget flag with ConversationStats]
    B --> ST{stuck?}
    ST -- yes --> ERR1[AgentStuckInLoopError → ERROR]
    ST -- no --> CF[run_control_flags<br/>iteration +1, budget check]
    CF -- limit hit --> ERR2[RuntimeError → ERROR]
    CF --> RP{replay?}
    RP -- yes --> RA[ReplayManager.step]
    RP -- no --> AS[agent.step state]
    AS -- malformed / no action / bad fn call --> EO[ErrorObservation, return]
    AS -- context window exceeded --> CR[CondensationRequestAction<br/>if history truncation enabled]
    AS --> RUN{action.runnable?}
    RA --> RUN
    RUN -- yes --> CONF[confirmation mode?<br/>security analyzer → risk]
    CONF --> PEND[_pending_action = action]
    RUN -- no --> EMIT
    PEND --> EMIT[add_event action]
    CONF -- needs confirmation --> AUC[state = AWAITING_USER_CONFIRMATION]
    AUC --> EMIT
```

Key points:
* Only one runnable action can be pending at a time. The controller will not step again until its observation arrives.
* `_prepare_metrics_for_frontend` attaches a copy of the combined metrics (accumulated cost, token usage, budget) to the action as `llm_metrics`.
* In CLI mode (`agent.config.cli_mode`), every confirmable action is marked `AWAITING_CONFIRMATION`. The CLI decides what to auto-approve.

## Agent state machine

`AgentState` (`openhands/core/schema/agent.py`):

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> RUNNING: initial message
    LOADING --> AWAITING_USER_INPUT: no initial message
    RUNNING --> AWAITING_USER_INPUT: agent asks a question
    RUNNING --> AWAITING_USER_CONFIRMATION: risky action
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED
    AWAITING_USER_CONFIRMATION --> USER_REJECTED
    USER_CONFIRMED --> RUNNING
    USER_REJECTED --> AWAITING_USER_INPUT
    AWAITING_USER_INPUT --> RUNNING: user message
    RUNNING --> PAUSED: user pause
    PAUSED --> RUNNING: resume
    RUNNING --> FINISHED: AgentFinishAction
    RUNNING --> REJECTED: AgentRejectAction
    RUNNING --> ERROR: exception / limit / stuck
    RUNNING --> RATE_LIMITED: RateLimitError (retrying)
    RATE_LIMITED --> RUNNING
    RATE_LIMITED --> ERROR: retries exhausted
    ERROR --> RUNNING: user continues (limits extended)
    RUNNING --> STOPPED: user stop / close
    FINISHED --> RUNNING: new user message
```

`set_agent_state_to(new_state)`:
* On `STOPPED` or `ERROR`, calls `_reset()`. This adds an `ErrorObservation` for any unanswered tool call and calls `agent.reset()`.
* On `ERROR → RUNNING`, calls `maybe_increase_control_flags_limits` so the user can continue past a limit (interactive mode only, for iterations).
* On `USER_CONFIRMED` / `USER_REJECTED`, re-emits the pending action with the matching `confirmation_state`.
* Always emits `AgentStateChangedObservation(agent_state, reason)` (source `ENVIRONMENT`) and saves state.

## Exception mapping

`_react_to_exception` stores `state.last_error` and reports a `RuntimeStatus` through `status_callback`:

| Exception | Runtime status / state |
|-----------|------------------------|
| `AuthenticationError` | `STATUS$ERROR_LLM_AUTHENTICATION` |
| `ServiceUnavailableError`, `APIConnectionError`, `APIError` | `STATUS$ERROR_LLM_SERVICE_UNAVAILABLE` |
| `InternalServerError` | `STATUS$ERROR_LLM_INTERNAL_SERVER_ERROR` |
| `BadRequestError` containing `ExceededBudget` | `STATUS$ERROR_LLM_OUT_OF_CREDITS` |
| `ContentPolicyViolationError` | `STATUS$ERROR_LLM_CONTENT_POLICY_VIOLATION` |
| `RateLimitError` | `RATE_LIMITED` while retries remain, then `ERROR` |
| anything else | `ERROR` with a generic message |

## Sub-pages

* [State and Control Flags](5.1-State-and-Control-Flags.md)
* [Delegation, Stuck Detection and Replay](5.2-Delegation-Stuck-Detection-and-Replay.md)
