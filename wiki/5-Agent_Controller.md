5-Agent Controller

# Agent Controller

`AgentController` (`openhands/controller/agent_controller.py`) drives one agent through a conversation. It subscribes to the `EventStream`, decides when the agent should take a step, enforces limits, handles confirmation and security checks, runs delegates, and publishes the resulting actions.

## Responsibilities

- Keep the agent's `State` through a `StateTracker` (history, metrics, iteration and budget flags).
- Add the agent's `SystemMessageAction` at the start of a conversation (`_add_system_message`).
- Turn each user `MessageAction` into a `RecallAction` so `Memory` can inject context.
- Call `agent.step(state)` and publish the returned action.
- Hold a single `_pending_action` until its observation arrives (matched by `observation.cause`).
- Map exceptions to agent states and runtime status messages.
- Run sub-agents (delegation).
- Persist state on every state change.

## Construction

Created by `create_controller` in `openhands/core/setup.py` (CLI and headless) or by `AgentSession._create_controller` in `openhands/server/session/agent_session.py` (web server). Main arguments: `agent`, `event_stream`, `conversation_stats`, `iteration_delta` (max iterations), `budget_per_task_delta`, `agent_to_llm_config`, `agent_configs`, `confirmation_mode`, `initial_state`, `headless_mode`, `replay_events`, `security_analyzer`.

A root controller subscribes as `EventStreamSubscriber.AGENT_CONTROLLER`; delegates do not subscribe and receive events from their parent.

## Event handling

```mermaid
flowchart TD
    E[on_event] --> D{delegate active?}
    D -- yes, running --> FD[forward to delegate._on_event]
    D -- yes, finished or error --> ED[end_delegate]
    D -- no --> H[_on_event]
    H --> HID{hidden?}
    HID -- yes --> X[ignore]
    HID -- no --> AH[add to history]
    AH --> T{Action or Observation}
    T -- Action --> HA[_handle_action]
    T -- Observation --> HO[_handle_observation]
    HA --> SS{should_step?}
    HO --> SS
    SS -- yes --> ST[_step_with_exception_handling]
```

`_handle_action`:

- `ChangeAgentStateAction` sets the agent state.
- `MessageAction` from the user creates a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, `KNOWLEDGE` afterwards), makes it the pending action, and sets the state to `RUNNING`. A message from the agent with `wait_for_response` sets `AWAITING_USER_INPUT`.
- `AgentDelegateAction` starts a delegate and posts `TASK: ...` as a user message.
- `AgentFinishAction` and `AgentRejectAction` store outputs and set `FINISHED` or `REJECTED`.

`should_step` returns true for user messages, agent messages when not waiting for input, delegate and condensation actions, and every observation except `AgentStateChangedObservation` and `NullObservation` (a `NullObservation` caused by a recall does trigger a step).

## The step

`_step` runs only when the state is `RUNNING` and there is no pending action. It:

1. Syncs the budget flag with accumulated LLM cost.
2. Runs the `StuckDetector`; if stuck, raises `AgentStuckInLoopError`.
3. Steps control flags (iteration and budget); hitting a limit raises an error.
4. Gets the next action, from the `ReplayManager` if replaying a trajectory, otherwise from `agent.step(state)`.
5. Converts LLM parsing errors (`LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `FunctionCallValidationError`, `FunctionCallNotExistsError`) to an `ErrorObservation` so the agent can retry.
6. On a context window error, emits `CondensationRequestAction` if `enable_history_truncation` is on, otherwise raises `LLMContextWindowExceedError`.
7. For runnable actions in confirmation mode, calls the security analyzer and sets `confirmation_state=AWAITING_CONFIRMATION` for `HIGH` risk, or for `UNKNOWN` risk when no analyzer is configured. In CLI mode every such action awaits confirmation.
8. Publishes the action with metrics attached for the UI (`_prepare_metrics_for_frontend`).

## Agent states

`AgentState` (`openhands/core/schema/agent.py`): `LOADING`, `RUNNING`, `AWAITING_USER_INPUT`, `PAUSED`, `STOPPED`, `FINISHED`, `REJECTED`, `ERROR`, `AWAITING_USER_CONFIRMATION`, `USER_CONFIRMED`, `USER_REJECTED`, `RATE_LIMITED`.

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> AWAITING_USER_INPUT
    LOADING --> RUNNING
    AWAITING_USER_INPUT --> RUNNING: user message
    RUNNING --> AWAITING_USER_INPUT: agent asks
    RUNNING --> AWAITING_USER_CONFIRMATION: risky action
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED
    AWAITING_USER_CONFIRMATION --> USER_REJECTED
    USER_CONFIRMED --> RUNNING: observation arrives
    USER_REJECTED --> AWAITING_USER_INPUT
    RUNNING --> PAUSED
    PAUSED --> RUNNING
    RUNNING --> RATE_LIMITED
    RATE_LIMITED --> RUNNING
    RUNNING --> FINISHED
    RUNNING --> REJECTED
    RUNNING --> ERROR
    ERROR --> RUNNING: user continues, limits raised
    RUNNING --> STOPPED
```

`set_agent_state_to` updates the state, calls `_reset` on `STOPPED` or `ERROR` (which emits an `ErrorObservation` for a pending tool call so the tool-call history stays valid), raises control limits when moving from `ERROR` back to `RUNNING`, re-publishes the pending action with its confirmation status when the user confirms or rejects, emits `AgentStateChangedObservation`, and saves state.

## Error mapping

`_react_to_exception` stores `state.last_error` and reports a `RuntimeStatus` through `status_callback`:

| Exception | Status |
|---|---|
| `AuthenticationError` | `ERROR_LLM_AUTHENTICATION` |
| `ServiceUnavailableError`, `APIConnectionError`, `APIError` | `ERROR_LLM_SERVICE_UNAVAILABLE` |
| `InternalServerError` | `ERROR_LLM_INTERNAL_SERVER_ERROR` |
| `BadRequestError` containing `ExceededBudget` | `ERROR_LLM_OUT_OF_CREDITS` |
| `ContentPolicyViolationError` | `ERROR_LLM_CONTENT_POLICY_VIOLATION` |
| `RateLimitError` | `RATE_LIMITED` state while retrying, `ERROR` after the last retry |

## Delegation

`start_delegate` creates a new agent from the registry (`Agent.get_cls(action.agent)`) and a child `AgentController` with `is_delegate=True`, sid `<parent>-delegate`, `delegate_level + 1`, shared metrics and iteration flag, and `start_id` at the next event id. While the delegate runs, the parent forwards all events to it. When the delegate reaches `FINISHED`, `REJECTED` or `ERROR`, `end_delegate` copies the iteration count back, closes the delegate and emits an `AgentDelegateObservation` linked to the original tool call. CodeActAgent uses this for its `delegate_to_browsing_agent` tool.

## Trajectory replay

`ReplayManager` (`openhands/controller/replay.py`) loads events from `replay_trajectory_path`, drops `ENVIRONMENT` events and `NullObservation`s, and returns the recorded actions one by one instead of calling the LLM. After the replay ends the agent continues normally.

## Related pages

- [5.1-State, Control Flags and Stuck Detection](5.1-State_Control_Flags_and_Stuck_Detection.md)
- [6-Agents](6-Agents.md)
- [12-Security Analysis](12-Security_Analysis.md)
