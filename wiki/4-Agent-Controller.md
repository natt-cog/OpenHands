4-Agent Controller

# Agent Controller

The **Agent Controller** is the component that drives an agent through a conversation. It subscribes to the [Event Stream](5-Event-System.md), decides when the agent should take a step, calls `Agent.step(state)`, applies safety gates (stuck detection, iteration and budget limits, confirmation mode, security analysis), publishes the resulting action back to the stream, and keeps the agent's `State` in sync and persisted.

The package lives in `openhands/controller/`, and `openhands/controller/__init__.py` exports only `AgentController`. This page covers the controller's lifecycle, the step loop, delegation, confirmation, replay and error handling. The `State` object, control flags, `StateTracker` and `StuckDetector` are covered in depth in [State Management and Stuck Detection](4.1-State-Management-and-Stuck-Detection.md). For how the controller fits into the whole system loop, see [Core Execution Loop](2.1-Core-Execution-Loop.md).

## Responsibilities at a glance

| Responsibility | Where it is implemented |
|---|---|
| Receive events from the stream and route them to handlers | `AgentController.on_event` / `_on_event` |
| Decide whether an event should trigger an agent step | `AgentController.should_step` |
| Run one agent step with guards | `AgentController._step` / `_step_with_exception_handling` |
| Track the single in-flight "pending" action | `_pending_action` property (backed by `_pending_action_info`) |
| Agent state machine transitions and side effects | `AgentController.set_agent_state_to` |
| Multi-agent delegation | `start_delegate` / `end_delegate` |
| Confirmation mode and security risk | `_step` + `_handle_security_analyzer` |
| Trajectory replay | `ReplayManager` (`openhands/controller/replay.py`) |
| Map exceptions to agent/runtime status | `_react_to_exception` |
| State persistence, history and limits | `StateTracker` (see [4.1](4.1-State-Management-and-Stuck-Detection.md)) |
| Loop detection | `StuckDetector` (see [4.1](4.1-State-Management-and-Stuck-Detection.md)) |

## Component overview

```mermaid
flowchart LR
    subgraph Controller["openhands/controller"]
        AC["AgentController"]
        ST["StateTracker"]
        S["State"]
        SD["StuckDetector"]
        RM["ReplayManager"]
    end
    ES["EventStream"]
    AG["Agent (e.g. CodeActAgent)"]
    RT["Runtime"]
    MEM["Memory (microagents)"]
    SA["SecurityAnalyzer"]
    FS["FileStore"]

    ES -- "on_event(event)" --> AC
    AC -- "add_event(action)" --> ES
    AC -- "step(state)" --> AG
    AC --> ST
    ST --> S
    ST -- "save_state()" --> FS
    AC --> SD
    SD -. "reads history" .-> S
    AC --> RM
    AC -- "security_risk(action)" --> SA
    ES -- "Action" --> RT
    RT -- "Observation" --> ES
    ES -- "RecallAction" --> MEM
    MEM -- "RecallObservation" --> ES
```

The controller never calls the runtime directly. It publishes runnable actions to the `EventStream`. The runtime subscribes to the stream, executes the actions, and publishes observations whose `cause` is the action id. The controller sees those observations through `on_event`. Microagent retrieval works the same way through `RecallAction`/`RecallObservation` (see [Memory and Context Condensation](8-Memory-and-Context-Condensation.md)).

## The `Agent` base class

`openhands/controller/agent.py` defines the abstract `Agent` class that every agent in `openhands/agenthub` extends (see [Agents](6-Agents.md)).

| Member | Purpose |
|---|---|
| `_registry: dict[str, type[Agent]]` | Global name → class registry |
| `register(name, agent_cls)` | Adds a class; raises `AgentAlreadyRegisteredError` on duplicates |
| `get_cls(name)` / `list_agents()` | Lookup; raise `AgentNotRegisteredError` |
| `sandbox_plugins: list[PluginRequirement]` | Runtime plugins the agent needs (see [Runtime](9-Runtime.md)) |
| `config_model` | Pydantic config model, defaults to `AgentConfig` |
| `__init__(config, llm_registry)` | Gets its LLM via `llm_registry.get_llm_from_agent_config('agent', config)` |
| `step(state) -> Action` | **Abstract**. Produces the next action from `State` |
| `get_system_message()` | Builds a `SystemMessageAction` from `prompt_manager.get_system_message(cli_mode=...)` plus `self.tools` |
| `reset()` | Clears `_complete`. It does not reset LLM metrics |
| `set_mcp_tools(mcp_tools)` | Adds MCP tool definitions to `self.mcp_tools` and `self.tools`, skipping duplicates (see [MCP Integration](13-MCP-Integration.md)) |

Agents register themselves on import, for example `Agent.register('CodeActAgent', CodeActAgent)` in `openhands/agenthub/codeact_agent/__init__.py`. Other registered names are `BrowsingAgent`, `VisualBrowsingAgent`, `ReadOnlyAgent`, `LocAgent` and `DummyAgent`. `openhands/core/setup.py:create_agent` resolves `config.default_agent` through `Agent.get_cls`. The controller resolves `AgentDelegateAction.agent` the same way.

### Response parsers

`openhands/controller/action_parser.py` provides the older text-parsing extension point:

- `ResponseParser` (abstract): `parse(response)`, `parse_response(response)`, `parse_action(action_str)`. It holds an ordered `action_parsers: list[ActionParser]`.
- `ActionParser` (abstract): `check_condition(action_str)` and `parse(action_str)`.
- `ActionParseError`: an exception carrying an `error` string.

Function-calling agents such as CodeAct convert LLM tool calls in their own modules instead (see [Function Calling, Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md)).

## Construction

`AgentController.__init__` takes these parameters:

| Parameter | Meaning |
|---|---|
| `agent` | The `Agent` instance to drive |
| `event_stream` | Shared `EventStream` |
| `conversation_stats` | `ConversationStats`, used for combined LLM cost and token metrics |
| `iteration_delta` | Initial max iterations, and the amount added each time the limit is raised |
| `budget_per_task_delta` | Initial USD budget, and the amount added each time the limit is raised (optional) |
| `agent_to_llm_config`, `agent_configs` | Per-agent LLM and agent configs for delegates |
| `sid`, `user_id`, `file_store` | Identify where state is persisted |
| `confirmation_mode` | Enables user confirmation of risky actions |
| `initial_state` | A restored `State`, or a pre-built state for a delegate |
| `is_delegate` | Delegates do **not** subscribe to the stream |
| `headless_mode` | `True` for CLI/eval, `False` for the web server; changes stuck detection and limit raising |
| `status_callback` | `(msg_type, RuntimeStatus, msg)` hook for UI or loop status |
| `replay_events` | Events for trajectory replay |
| `security_analyzer` | Optional `SecurityAnalyzer` (see [Security Analyzers](14-Security-Analyzers.md)) |

During construction the controller:

1. Subscribes `on_event` as `EventStreamSubscriber.AGENT_CONTROLLER`, unless it is a delegate.
2. Creates a `StateTracker`, calls `set_initial_state(...)`, then calls `_init_history(event_stream)` so history is always rebuilt from the stream.
3. Creates `StuckDetector(self.state)` and `ReplayManager(replay_events)`.
4. Calls `_add_system_message()`. This scans events from `state.start_id` and adds `agent.get_system_message()` to the stream as an `AGENT` event, unless a `SystemMessageAction` already exists or a user `MessageAction` comes first (a legacy stream).

There are two main creators:

| Caller | Notes |
|---|---|
| `openhands/core/setup.py:create_controller` | CLI/headless runs. Uses `config.max_iterations`, `config.max_budget_per_task`, `config.security.confirmation_mode` and `runtime.security_analyzer`. Tries `State.restore_from_session(sid, file_store)` |
| `openhands/server/session/agent_session.py:AgentSession._create_controller` | Web server. Uses `headless_mode=False`, passes `status_callback`, and restores state through `_maybe_restore_state()` |

Relevant config keys (see [Configuration System](3-Configuration-System.md)):

| Key | Source | Effect on the controller |
|---|---|---|
| `max_iterations` (default `OH_MAX_ITERATIONS = 500`) | `OpenHandsConfig` | `iteration_delta` |
| `max_budget_per_task` | `OpenHandsConfig` | `budget_per_task_delta`. If unset, there is no `BudgetControlFlag` |
| `replay_trajectory_path` | `OpenHandsConfig` | Loaded by `openhands/core/main.py:load_replay_log` into `replay_events` |
| `save_trajectory_path`, `save_screenshots_in_trajectory` | `OpenHandsConfig` | `main.py` writes `controller.get_trajectory(...)` after the run |
| `security.confirmation_mode` | `SecurityConfig` | `confirmation_mode` |
| `security.security_analyzer` | `SecurityConfig` | Selects the runtime's analyzer, which is passed in |
| `agent.enable_history_truncation` (default `True`) | `AgentConfig` | On a context-window error, emits `CondensationRequestAction` instead of raising |
| `agent.cli_mode` | `AgentConfig` | In confirmation mode, every gated action awaits confirmation, and the CLI handles risk |
| `LLMConfig.max_message_chars` | `LLMConfig` | Truncates observations before logging |
| `LOG_ALL_EVENTS` env var | `openhands/core/logger.py` | Logs actions and observations at `info` instead of `debug` |

## Event handling

```mermaid
flowchart TD
    E["EventStream callback: on_event(event)"] --> D{"delegate active?"}
    D -- "yes, delegate not FINISHED/ERROR/REJECTED (or hit iteration/budget limit)" --> F["delegate._on_event(event)"]
    D -- "yes, delegate done" --> END["end_delegate()"]
    D -- "no" --> O["_on_event(event)"]
    O --> H{"event.hidden?"}
    H -- "yes" --> X["ignore"]
    H -- "no" --> AH["state_tracker.add_history(event)"]
    AH --> T{"Action or Observation?"}
    T -- "Action" --> HA["_handle_action"]
    T -- "Observation" --> HO["_handle_observation"]
    HA --> SS{"should_step(event)?"}
    HO --> SS
    SS -- "yes" --> STEP["_step_with_exception_handling()"]
    SS -- "no" --> W["wait for next event"]
```

`on_event` is synchronous because it is an event stream callback. It drives the async `_on_event` with `asyncio.get_event_loop().run_until_complete(...)`.

### `_handle_action`

| Action | Effect |
|---|---|
| `ChangeAgentStateAction` | `set_agent_state_to(action.agent_state)`. The UI, the CLI and `AgentSession` change state this way |
| `MessageAction` (USER) | Emits a `RecallAction` and sets it as the pending action. The recall type is `WORKSPACE_CONTEXT` for the first user message (`_first_user_message()`) and `KNOWLEDGE` for later ones. Then sets state to `RUNNING` |
| `MessageAction` (AGENT, `wait_for_response=True`) | `AWAITING_USER_INPUT` |
| `AgentDelegateAction` | `start_delegate(action)`. If `inputs['task']` exists, posts `MessageAction('TASK: ...')` as USER and sets the delegate to `RUNNING` |
| `AgentFinishAction` | `state.outputs = action.outputs`, then `FINISHED` |
| `AgentRejectAction` | `state.outputs = action.outputs`, then `REJECTED` |

### `_handle_observation`

If the observation's `cause` equals the pending action's id, the controller clears `_pending_action`. There are two exceptions. While the state is `AWAITING_USER_CONFIRMATION`, the observation is ignored. If the state is `USER_CONFIRMED`, it moves to `RUNNING`. If the state is `USER_REJECTED`, it moves to `AWAITING_USER_INPUT`.

### `should_step`

It returns `False` whenever a delegate is active. Otherwise:

| Event | Steps? |
|---|---|
| User `MessageAction` | Yes |
| Agent `MessageAction` when state is not `AWAITING_USER_INPUT` | Yes |
| `AgentDelegateAction`, `CondensationAction`, `CondensationRequestAction` | Yes |
| Other actions | No |
| `NullObservation` with `cause > 0` (reply to a `RecallAction`) | Yes |
| `AgentStateChangedObservation`, other `NullObservation` | No |
| Any other observation | Yes |

## The step

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant AC as AgentController
    participant ST as StateTracker
    participant SD as StuckDetector
    participant AG as Agent
    participant SA as SecurityAnalyzer
    participant RT as Runtime

    ES->>AC: on_event(observation / user message)
    AC->>AC: should_step() == True
    AC->>AC: _step()
    Note over AC: return early unless state == RUNNING and no _pending_action
    AC->>ST: sync_budget_flag_with_metrics()
    AC->>SD: is_stuck(headless_mode)
    alt stuck
        AC->>AC: _react_to_exception(AgentStuckInLoopError)
    end
    AC->>ST: run_control_flags()
    alt limit hit (RuntimeError)
        AC->>AC: _react_to_exception(e) -> ERROR
    end
    alt replay mode
        AC->>AC: action = ReplayManager.step()
    else normal
        AC->>AG: step(state)
        AG-->>AC: Action
    end
    opt action.runnable
        opt confirmation_mode and gated action type
            AC->>SA: security_risk(action)
            SA-->>AC: ActionSecurityRisk
        end
        AC->>AC: _pending_action = action
    end
    opt AWAITING_CONFIRMATION
        AC->>AC: set_agent_state_to(AWAITING_USER_CONFIRMATION)
    end
    AC->>AC: _prepare_metrics_for_frontend(action)
    AC->>ES: add_event(action, AGENT)
    ES->>RT: execute action
    RT->>ES: Observation(cause=action.id)
    ES->>AC: on_event(observation) clears pending action
```

Details of `_step` in `openhands/controller/agent_controller.py`:

- **Preconditions.** The state must be `AgentState.RUNNING` and there must be no `_pending_action`. Otherwise the step is skipped with a debug log (`STEP_BLOCKED_STATE` / `STEP_BLOCKED_PENDING_ACTION`).
- **Guards.** The budget flag is synced from `conversation_stats.get_combined_metrics().accumulated_cost`. Then `_is_stuck()` runs (it also checks the delegate), then `state_tracker.run_control_flags()`. The iteration counter is incremented here. See [4.1](4.1-State-Management-and-Stuck-Detection.md).
- **Recoverable agent errors.** `LLMMalformedActionError`, `LLMNoActionError` (also raised when `step` returns `None`), `LLMResponseError`, `FunctionCallValidationError` and `FunctionCallNotExistsError` become an `ErrorObservation` in the stream. The agent can then correct itself on the next step.
- **Context window errors.** `ContextWindowExceededError`, `BadRequestError` and `OpenAIError` are string-matched against known provider messages such as `prompt is too long` and `context length exceeded`. If `agent.config.enable_history_truncation` is set, a `CondensationRequestAction` is emitted (see [Memory and Context Condensation](8-Memory-and-Context-Condensation.md)). Otherwise `LLMContextWindowExceedError` is raised.
- **Pending action.** Every `action.runnable` action becomes `_pending_action`. The setter stores `(action, time.time())`, and the getter logs `PENDING_ACTION_TIMEOUT` when the action has been pending for more than 60 s. It does not clear the action.
- **Metrics.** `_prepare_metrics_for_frontend` attaches a slim `Metrics` (`accumulated_cost`, accumulated token usage, `max_budget_per_task`) to `action.llm_metrics` before publishing.

## Agent state machine

The states come from `AgentState` in `openhands/core/schema/agent.py`. `set_agent_state_to(new_state)` does the following:

1. Returns early if the state is unchanged.
2. Sets `state.agent_state` **before** side effects.
3. For `STOPPED` or `ERROR`, calls `_reset()`. If the pending action has `tool_call_metadata` and no matching observation exists, it emits an `ErrorObservation` with `ERROR_ACTION_NOT_EXECUTED_STOPPED` (id `AGENT_ERROR$ERROR_ACTION_NOT_EXECUTED_STOPPED`) or `ERROR_ACTION_NOT_EXECUTED_ERROR`. The LLM then sees a tool result for every tool call. `_reset()` also clears the pending action and calls `agent.reset()`.
4. On `ERROR` → `RUNNING`, calls `state_tracker.maybe_increase_control_flags_limits(headless_mode)`. This is how a user's "continue" in the UI raises the iteration or budget limit.
5. On `USER_CONFIRMED` / `USER_REJECTED` with a pending action, sets `confirmation_state` (`CONFIRMED` / `REJECTED`), clears `thought` and `_id`, and **re-publishes** the pending action so the runtime can act on it.
6. Emits `AgentStateChangedObservation('', agent_state, reason)` as `ENVIRONMENT`. `reason` is `state.last_error` for `ERROR`.
7. Calls `save_state()`.

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> RUNNING: "ChangeAgentStateAction / user message"
    LOADING --> AWAITING_USER_INPUT: "no initial message"
    AWAITING_USER_INPUT --> RUNNING: "user MessageAction"
    RUNNING --> AWAITING_USER_INPUT: "agent message wait_for_response"
    RUNNING --> AWAITING_USER_CONFIRMATION: "risky action in confirmation mode"
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED: "user confirms"
    AWAITING_USER_CONFIRMATION --> USER_REJECTED: "user rejects"
    USER_CONFIRMED --> RUNNING: "observation for pending action"
    USER_REJECTED --> AWAITING_USER_INPUT: "observation for pending action"
    RUNNING --> PAUSED: "user pause"
    PAUSED --> RUNNING: "user resume"
    RUNNING --> RATE_LIMITED: "RateLimitError, retries left"
    RUNNING --> FINISHED: "AgentFinishAction"
    RUNNING --> REJECTED: "AgentRejectAction"
    RUNNING --> ERROR: "exception / stuck / limit"
    ERROR --> RUNNING: "user continues, limits raised"
    RUNNING --> STOPPED: "close() / user stop"
    FINISHED --> RUNNING: "new user message"
```

The controller only drives the transitions it emits itself: `RUNNING`, `AWAITING_USER_INPUT`, `AWAITING_USER_CONFIRMATION`, `FINISHED`, `REJECTED`, `ERROR`, `RATE_LIMITED` and `STOPPED` on `close()`. The others, such as `PAUSED`, `USER_CONFIRMED`, `USER_REJECTED` and leaving `RATE_LIMITED`/`ERROR`, arrive as `ChangeAgentStateAction` events from the UI, the CLI or `AgentSession`. In `_step`, any state other than `RUNNING` blocks stepping.

## Confirmation mode and security risk

Inside `_step`, when `self.state.confirmation_mode` is set and the action's exact type is one of `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction` or `FileReadAction`:

1. `_handle_security_analyzer(action)` runs. With an analyzer, it overrides `action.security_risk` with `await security_analyzer.security_risk(action)`, or sets `UNKNOWN` on failure. Without an analyzer, it sets `security_risk = UNKNOWN`.
2. The action is set to `ActionConfirmationStatus.AWAITING_CONFIRMATION` when either of these holds:
   - `agent.config.cli_mode` is true (the CLI decides risk itself in `openhands/cli/main.py`).
   - `self.confirmation_mode` is true and the risk is `HIGH`, or the risk is `UNKNOWN` with no analyzer.
3. The state becomes `AWAITING_USER_CONFIRMATION`. A frontend or CLI answers with `ChangeAgentStateAction(USER_CONFIRMED | USER_REJECTED)`, which triggers the re-publish logic above.

## Delegation

`AgentDelegateAction(agent, inputs)` is emitted, for example, by CodeAct's function calling (`openhands/agenthub/codeact_agent/function_calling.py`). It starts a child controller:

```mermaid
sequenceDiagram
    participant P as Parent AgentController
    participant ES as EventStream
    participant D as Delegate AgentController
    P->>P: _handle_action(AgentDelegateAction)
    P->>P: start_delegate(): Agent.get_cls(action.agent)
    P->>D: AgentController(sid=id+"-delegate", is_delegate=True, initial_state=State(...))
    P->>ES: MessageAction("TASK: ...", USER)
    P->>D: set_agent_state_to(RUNNING)
    loop while delegate active
        ES->>P: on_event(e)
        P->>D: delegate._on_event(e)
        D->>ES: add_event(action)
    end
    D->>D: AgentFinishAction -> FINISHED
    ES->>P: on_event(next event)
    P->>P: end_delegate()
    P->>D: close()
    P->>ES: AgentDelegateObservation(outputs, content)
```

Key points:

- The delegate `State` shares the parent's `iteration_flag`, `budget_flag` and `metrics` objects. It has `delegate_level + 1`, `start_id = latest_event_id + 1`, `parent_metrics_snapshot = state_tracker.get_metrics_snapshot()` and `parent_iteration`.
- The delegate uses `agent_configs.get(action.agent, self.agent.config)` and the parent's `llm_registry`.
- Only the root controller subscribes to the stream. The parent forwards events while the delegate is not `FINISHED`, `ERROR` or `REJECTED`. It also keeps forwarding when the delegate's `last_error` contains the iteration or budget limit message, so the user can raise the limit.
- `end_delegate()` copies the iteration count back, logs `state.get_local_metrics()` and closes the delegate. It then emits `AgentDelegateObservation` with the delegate's outputs (minus `metrics`) and the `tool_call_metadata` of the most recent `AgentDelegateAction` in history.
- `StateTracker._init_history` later hides the events between a delegate action and its observation from the parent's history (see [4.1](4.1-State-Management-and-Stuck-Detection.md)).

## Error handling

`_step_with_exception_handling` wraps `_step`. Known LLM exceptions are passed through as-is: `Timeout`, `APIError`, `BadRequestError`, `NotFoundError`, `InternalServerError`, `AuthenticationError`, `RateLimitError`, `ContentPolicyViolationError` and `LLMContextWindowExceedError`. Anything else becomes a generic `RuntimeError`. `_react_to_exception(e)` then sets `state.last_error` and, if there is a `status_callback`, maps the exception to a `RuntimeStatus`:

| Exception | `RuntimeStatus` / state |
|---|---|
| `AuthenticationError` | `ERROR_LLM_AUTHENTICATION` |
| `ServiceUnavailableError`, `APIConnectionError`, `APIError` | `ERROR_LLM_SERVICE_UNAVAILABLE` |
| `InternalServerError` | `ERROR_LLM_INTERNAL_SERVER_ERROR` |
| `BadRequestError` containing `ExceededBudget` | `ERROR_LLM_OUT_OF_CREDITS` |
| `ContentPolicyViolationError` | `ERROR_LLM_CONTENT_POLICY_VIOLATION` |
| `RateLimitError` with retries left | State `RATE_LIMITED` (no error callback) |
| `RateLimitError` with `retry_attempt >= max_retries` | `last_error = AGENT_RATE_LIMITED_STOPPED_MESSAGE`, state `ERROR` |
| Anything else | `RuntimeStatus.ERROR` |

In all non-rate-limit cases the state ends in `AgentState.ERROR`.

## Trajectory replay

`ReplayManager` (`openhands/controller/replay.py`) replays a recorded trajectory in place of the LLM:

- `get_replay_events(trajectory)` deserializes dicts with `event_from_dict`, drops `ENVIRONMENT` events and clears `_id`.
- The constructor also drops `NullObservation`s and sets `wait_for_response=False` on every `MessageAction` except the last.
- `should_replay()` skips non-`Action` events and returns `True` while actions remain. `step()` returns the next action. After replay ends, the agent continues normally.
- `openhands/core/main.py` loads it from `replay_trajectory_path` and rejects a user-specified task in replay mode.

## Run loop helpers

`openhands/core/loop.py:run_agent_until_done(controller, runtime, memory, end_states)` installs a shared `status_callback` on the controller, runtime and memory. Error messages set `controller.state.last_error` and schedule `set_agent_state_to(ERROR)`. The function then polls `controller.state.agent_state` once per second until it reaches one of `end_states`. In `openhands/core/main.py` those are `FINISHED`, `REJECTED`, `ERROR`, `PAUSED` and `STOPPED`. Afterwards, `controller.close()` must run before `get_trajectory()` (which asserts `_closed`).

## Critics

`openhands/critic` holds a small scoring API that evaluation uses after a run:

```mermaid
classDiagram
    class CriticResult {
        +float score
        +str message
        +success() bool
    }
    class BaseCritic {
        <<abstract>>
        +evaluate(events, git_patch) CriticResult
    }
    class AgentFinishedCritic {
        +evaluate(events, git_patch) CriticResult
    }
    BaseCritic <|-- AgentFinishedCritic
    BaseCritic ..> CriticResult
```

- `CriticResult.success` is `score >= 0.5`.
- `AgentFinishedCritic` returns `0` when `git_patch` is given but empty ("Git patch is empty."). It returns `1` when the last `Action` is an `AgentFinishAction`, and `0` otherwise.
- `evaluation/benchmarks/swe_bench/run_infer.py` uses `AgentFinishedCritic` in its iterative evaluation mode to re-run failed instances (see [Evaluation Framework](18-Evaluation-Framework.md)).

## Extension points

| Extension | How |
|---|---|
| New agent | Subclass `Agent`, implement `step(state)`, call `Agent.register('Name', cls)` (see [Extension Points](20-Extension-Points.md)) |
| Custom agent config | Override `Agent.config_model` with an `AgentConfig` subclass |
| Text-based action parsing | Implement `ResponseParser` / `ActionParser` |
| Delegation targets | Any registered agent name in `AgentDelegateAction.agent`, with per-agent config through `agent_configs` |
| Risk assessment | Pass a `SecurityAnalyzer` (selected by `security.security_analyzer`) |
| Status reporting | `status_callback` |
| Post-run scoring | Subclass `BaseCritic` |

## Key source files

| File | Key contents |
|---|---|
| `openhands/controller/agent_controller.py` | `AgentController`, `ERROR_ACTION_NOT_EXECUTED_*` constants |
| `openhands/controller/agent.py` | `Agent` ABC and registry |
| `openhands/controller/action_parser.py` | `ResponseParser`, `ActionParser`, `ActionParseError` |
| `openhands/controller/replay.py` | `ReplayManager` |
| `openhands/controller/state/` | `State`, `StateTracker`, control flags ([4.1](4.1-State-Management-and-Stuck-Detection.md)) |
| `openhands/controller/stuck.py` | `StuckDetector` ([4.1](4.1-State-Management-and-Stuck-Detection.md)) |
| `openhands/critic/base.py`, `openhands/critic/finish_critic.py` | `BaseCritic`, `CriticResult`, `AgentFinishedCritic` |
| `openhands/core/setup.py` | `create_agent`, `create_controller` |
| `openhands/core/loop.py` | `run_agent_until_done` |
| `openhands/server/session/agent_session.py` | `AgentSession._create_controller`, `_maybe_restore_state` |
| `openhands/core/schema/agent.py` | `AgentState` enum |
| `tests/unit/controller/` | `test_agent_controller.py`, `test_agent_delegation.py`, `test_is_stuck.py`, `state/` |
