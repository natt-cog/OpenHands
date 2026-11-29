4-Agent Controller
# Agent Controller

`AgentController` (`openhands/controller/agent_controller.py`) drives an agent through a conversation. It subscribes to the `EventStream`, decides when the agent should take a step, enforces iteration and budget limits, detects loops, handles confirmation mode and delegation, and publishes agent state changes.

Subpages: [State and Control Flags](4.1-State%20and%20Control%20Flags.md), [Stuck Detection and Replay](4.2-Stuck%20Detection%20and%20Replay.md), [Agent Delegation](4.3-Agent%20Delegation.md).

## Construction

`openhands/core/setup.py:create_controller` builds a controller from an `Agent`, a `Runtime`, the `OpenHandsConfig` and a `ConversationStats`:

- tries `State.restore_from_session(sid, file_store)` to resume a conversation;
- passes `iteration_delta=config.max_iterations`, `budget_per_task_delta=config.max_budget_per_task`, `confirmation_mode=config.security.confirmation_mode`, the runtime's `security_analyzer` and optional `replay_events`.

In the constructor the controller:

1. subscribes as `EventStreamSubscriber.AGENT_CONTROLLER` unless it is a delegate;
2. creates a `StateTracker` and an initial `State` (new, restored, or inherited from a parent);
3. creates a `StuckDetector` and a `ReplayManager`;
4. publishes the agent's `SystemMessageAction` (system prompt plus tool definitions) if the stream does not already contain one.

## Event handling

```mermaid
flowchart TD
    E["on_event(event)"] --> D{"active delegate?"}
    D -- "yes, still running" --> F["delegate._on_event(event)"]
    D -- "yes, finished or errored" --> G["end_delegate()"]
    D -- no --> H["_on_event(event)"]
    H --> I{"hidden?"}
    I -- yes --> Z["ignore"]
    I -- no --> J["state_tracker.add_history(event)"]
    J --> K{"Action or Observation"}
    K -- Action --> L["_handle_action"]
    K -- Observation --> M["_handle_observation"]
    L --> N{"should_step(event)?"}
    M --> N
    N -- yes --> O["_step_with_exception_handling"]
    N -- no --> Z
```

`_handle_action`:

- `ChangeAgentStateAction` sets the requested state (pause, resume, stop, confirm, reject from the UI);
- `MessageAction` from the user creates a `RecallAction` (`WORKSPACE_CONTEXT` for the first user message, `KNOWLEDGE` afterwards), makes it the pending action and moves to `RUNNING`; an agent message with `wait_for_response` moves to `AWAITING_USER_INPUT`;
- `AgentDelegateAction` starts a delegate;
- `AgentFinishAction` / `AgentRejectAction` store `outputs` and move to `FINISHED` / `REJECTED`.

`_handle_observation` clears `_pending_action` when `observation.cause` matches it, and resolves the confirmation states (`USER_CONFIRMED` to `RUNNING`, `USER_REJECTED` to `AWAITING_USER_INPUT`).

`should_step` returns true for user messages, agent messages while not awaiting input, delegate and condensation actions, and for any observation except `AgentStateChangedObservation` and the `NullObservation` that answers a user-message recall (cause 0); a `NullObservation` caused by a later `RecallAction` does trigger a step.

## The step

`_step()` runs only when the state is `RUNNING` and there is no pending action:

```mermaid
flowchart TD
    S["_step()"] --> A["sync_budget_flag_with_metrics"]
    A --> B{"_is_stuck()?"}
    B -- yes --> X["_react_to_exception(AgentStuckInLoopError)"]
    B -- no --> C["run_control_flags (iteration and budget)"]
    C -- "limit hit" --> X2["_react_to_exception -> ERROR"]
    C --> D{"replay mode?"}
    D -- yes --> E["action = replay_manager.step()"]
    D -- no --> F["action = agent.step(state)"]
    F -- "malformed or no action" --> G["publish ErrorObservation"]
    F -- "context window exceeded" --> H{"enable_history_truncation?"}
    H -- yes --> I["publish CondensationRequestAction"]
    H -- no --> J["raise LLMContextWindowExceedError"]
    E --> K{"action.runnable?"}
    F --> K
    K -- yes --> L["confirmation mode: security analysis, maybe AWAITING_CONFIRMATION"]
    L --> M["_pending_action = action"]
    K -- no --> N
    M --> N["attach metrics, publish action"]
```

When confirmation mode is on, `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction` and `FileReadAction` are passed to `_handle_security_analyzer`. A `HIGH` risk, or `UNKNOWN` risk with no analyzer configured, marks the action `AWAITING_CONFIRMATION` and the state becomes `AWAITING_USER_CONFIRMATION`. In CLI mode (`agent.config.cli_mode`) every such action awaits confirmation and the CLI applies its own policy. The runtime returns a `NullObservation` for actions still awaiting confirmation; when the user confirms, `set_agent_state_to(USER_CONFIRMED)` re-publishes the action with `confirmation_state=CONFIRMED`.

## Error handling

`_step_with_exception_handling` wraps `_step`. `_react_to_exception` records `state.last_error` and maps LiteLLM exceptions to `RuntimeStatus` values sent through `status_callback`:

| Exception | Runtime status |
|---|---|
| `AuthenticationError` | `ERROR_LLM_AUTHENTICATION` |
| `ServiceUnavailableError`, `APIConnectionError`, `APIError` | `ERROR_LLM_SERVICE_UNAVAILABLE` |
| `InternalServerError` | `ERROR_LLM_INTERNAL_SERVER_ERROR` |
| `BadRequestError` containing `ExceededBudget` | `ERROR_LLM_OUT_OF_CREDITS` |
| `ContentPolicyViolationError` | `ERROR_LLM_CONTENT_POLICY_VIOLATION` |
| `RateLimitError` | state `RATE_LIMITED` while retrying; `ERROR` with `AGENT_RATE_LIMITED_STOPPED_MESSAGE` after the last retry |

Then the state becomes `ERROR`. On `STOPPED` or `ERROR`, `_reset()` publishes an `ErrorObservation` for a pending tool call that never got a result, so the LLM conversation stays well-formed, and calls `agent.reset()`.

## State changes

`set_agent_state_to(new_state)` updates `state.agent_state`, resets on stop/error, raises control limits when moving from `ERROR` back to `RUNNING` (`maybe_increase_control_flags_limits`), re-publishes the pending action on confirm/reject, publishes `AgentStateChangedObservation` (with `reason=last_error` for errors) and saves state via `StateTracker.save_state()`.

## Running to completion

Callers wait for a terminal state. `openhands/core/loop.py:run_agent_until_done` installs a shared `status_callback` on the runtime, controller and memory, then polls once per second until the state is in `end_states` (`FINISHED`, `REJECTED`, `ERROR`, `PAUSED`, `STOPPED` in headless mode).
