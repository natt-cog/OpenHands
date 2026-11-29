4-Agent Controller

# Agent Controller

The **agent controller** drives an agent through a conversation. It subscribes to the [event stream](3.3-Event-Stream-and-Storage.md), keeps the agent's [state](4.1-State-and-State-Tracking.md) up to date, decides when the agent should take a step, calls `Agent.step(state)`, publishes the returned action, enforces iteration and budget limits, detects loops, handles confirmation mode and errors, and manages [delegation](4.3-Agent-Delegation.md) to sub-agents.

The controller does **not** execute actions; the [runtime](8-Runtime.md) does that by subscribing to the same stream. The controller does not build prompts either; agents do that from `State` (see [Agents](5-Agents.md) and [Memory and Context Management](7-Memory-and-Context-Management.md)).

## Key files and classes

| File | Classes / functions | Role |
|------|---------------------|------|
| `openhands/controller/agent_controller.py` | `AgentController` | The control loop |
| `openhands/controller/agent.py` | `Agent` | Abstract agent base class and agent registry |
| `openhands/controller/action_parser.py` | `ResponseParser`, `ActionParser`, `ActionParseError` | Abstract parsers for agents that turn raw LLM text into actions |
| `openhands/controller/state/state.py` | `State`, `TrafficControlState`, `RESUMABLE_STATES` | Running state; see [State and State Tracking](4.1-State-and-State-Tracking.md) |
| `openhands/controller/state/state_tracker.py` | `StateTracker` | History, persistence and control-flag management |
| `openhands/controller/state/control_flags.py` | `ControlFlag`, `IterationControlFlag`, `BudgetControlFlag` | Limits; see [Control Flags, Stuck Detection and Replay](4.2-Control-Flags,-Stuck-Detection-and-Replay.md) |
| `openhands/controller/stuck.py` | `StuckDetector` | Loop detection |
| `openhands/controller/replay.py` | `ReplayManager` | Trajectory replay |
| `openhands/controller/__init__.py` | Exports `AgentController` | |

```mermaid
classDiagram
    class AgentController {
        +id: str
        +agent: Agent
        +event_stream: EventStream
        +state: State
        +state_tracker: StateTracker
        +delegate: AgentController
        +parent: AgentController
        +confirmation_mode: bool
        +security_analyzer: SecurityAnalyzer
        +headless_mode: bool
        +is_delegate: bool
        +on_event(event)
        +step()
        +set_agent_state_to(state)
        +start_delegate(action)
        +end_delegate()
        +close(set_stop_state)
        +get_trajectory()
        +save_state()
    }
    class Agent {
        <<abstract>>
        +llm: LLM
        +llm_registry: LLMRegistry
        +config: AgentConfig
        +tools: list
        +mcp_tools: dict
        +sandbox_plugins: list
        +step(state) Action
        +reset()
        +get_system_message()
        +set_mcp_tools(tools)
        +register(name, cls)$
        +get_cls(name)$
        +list_agents()$
    }
    AgentController --> Agent
    AgentController --> StateTracker
    AgentController --> StuckDetector
    AgentController --> ReplayManager
    AgentController --> EventStream
    AgentController --> "0..1" AgentController : delegate
    StateTracker --> State
    StuckDetector --> State
```

## The `Agent` base class and registry

`Agent` (`openhands/controller/agent.py`) is an `ABC` that all agents in `openhands/agenthub/` extend.

| Member | Description |
|--------|-------------|
| `__init__(config: AgentConfig, llm_registry: LLMRegistry)` | Obtains its LLM with `llm_registry.get_llm_from_agent_config('agent', config)`; initializes `tools`, `mcp_tools`, `_complete`, `_prompt_manager` |
| `step(state) -> Action` (abstract) | Produce the next action from the current `State` |
| `reset()` | Resets `_complete` (not LLM metrics); called by the controller on `STOPPED`/`ERROR` |
| `get_system_message()` | Builds a `SystemMessageAction` from `prompt_manager.get_system_message(cli_mode=...)` plus `self.tools` and `agent_class=self.name`; returns `None` on error |
| `prompt_manager` | Property; raises `ValueError` if the subclass did not set `_prompt_manager` |
| `set_mcp_tools(mcp_tools)` | Adds MCP tool definitions (`ChatCompletionToolParam`) to `mcp_tools` and `tools`, skipping duplicates (see [MCP Integration](9-MCP-Integration.md)) |
| `sandbox_plugins` (class var) | `PluginRequirement`s the runtime must install (see [Runtime Plugins](8.5-Runtime-Plugins.md)) |
| `config_model` (class var) | Config model class, default `AgentConfig` |
| `DEPRECATED` (class var) | Marks deprecated agents |
| `name` | Class name |
| `complete` | Whether the current instruction is complete |

### Registry

`Agent._registry` maps names to classes:

| Method | Behavior |
|--------|----------|
| `Agent.register(name, cls)` | Raises `AgentAlreadyRegisteredError` on duplicates |
| `Agent.get_cls(name)` | Raises `AgentNotRegisteredError` if missing |
| `Agent.list_agents()` | Raises `AgentNotRegisteredError` if the registry is empty |

Built-in agents register themselves in their package `__init__.py`: `CodeActAgent`, `BrowsingAgent`, `VisualBrowsingAgent`, `LocAgent`, `DummyAgent`, `ReadOnlyAgent`. Custom agents are registered by `register_custom_agents()` in `openhands/core/config/utils.py` for every `[agent.<name>]` config section that has a `classpath`. `create_agent()` in `openhands/core/setup.py` resolves `config.default_agent` through `Agent.get_cls()`.

## Action parsers

`openhands/controller/action_parser.py` defines abstractions for agents that do not use native function calling and instead parse LLM text:

| Class | Abstract methods | Purpose |
|-------|------------------|---------|
| `ResponseParser` | `parse(response) -> Action`, `parse_response(response) -> str`, `parse_action(action_str) -> Action` | Top-level parser; holds an ordered `action_parsers: list[ActionParser]` |
| `ActionParser` | `check_condition(action_str) -> bool`, `parse(action_str) -> Action` | One strategy; the first parser whose condition matches wins |
| `ActionParseError` | | Exception with an `error` string |

`BrowsingResponseParser` in `openhands/agenthub/browsing_agent/response_parser.py` (also used by `VisualBrowsingAgent`) is the main implementation, with `BrowsingActionParserMessage` and `BrowsingActionParserBrowseInteractive`. Function-calling agents such as CodeAct use `response_to_actions()` in their `function_calling.py` instead (see [Function Calling and Message Formatting](6.2-Function-Calling-and-Message-Formatting.md)).

## Construction

`AgentController.__init__` arguments:

| Argument | Meaning |
|----------|---------|
| `agent` | The `Agent` instance |
| `event_stream` | Shared `EventStream` |
| `conversation_stats` | `ConversationStats` (combined LLM metrics across services) |
| `iteration_delta` | Iteration limit, and the amount it grows by on extension |
| `budget_per_task_delta` | Budget limit in USD (or `None`), and the amount it grows by |
| `agent_to_llm_config`, `agent_configs` | Per-agent LLM and agent configs, used for delegates |
| `sid`, `file_store`, `user_id` | For persisting `State` |
| `confirmation_mode` | Enable confirmation mode |
| `initial_state` | Restored `State` or a delegate's prepared state |
| `is_delegate` | Delegates do not subscribe to the stream |
| `headless_mode` | `True` for CLI/evaluation runs, `False` for the web server; affects stuck detection and limit extension |
| `status_callback` | Called with `('error', RuntimeStatus, message)` on LLM errors |
| `replay_events` | Events to replay instead of calling the agent |
| `security_analyzer` | Optional `SecurityAnalyzer` (see [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md)) |

The constructor:

1. Subscribes `on_event` as `EventStreamSubscriber.AGENT_CONTROLLER` with callback id `self.id` (root controllers only).
2. Creates a `StateTracker`, calls `set_initial_state()` (new, restored or delegate state) and then `_init_history()` to load history from the stream.
3. Creates `StuckDetector(self.state)` and `ReplayManager(replay_events)`.
4. Calls `_add_system_message()`: scans the stream from `state.start_id`, and if it finds neither a `SystemMessageAction` nor a user `MessageAction` first, publishes `agent.get_system_message()` with source `AGENT`.

Controllers are created by `create_controller()` in `openhands/core/setup.py` (CLI/headless, `headless_mode=True` by default, state restored with `State.restore_from_session`) and by `AgentSession._create_controller()` in `openhands/server/session/agent_session.py` (web, `headless_mode=False`, with `status_callback`). Both pass `max_iterations`, `max_budget_per_task`, `security.confirmation_mode` and `runtime.security_analyzer`.

## Event handling

```mermaid
flowchart TD
    E["EventStream delivers event"] --> OE["on_event(event)"]
    OE --> D{"delegate active?"}
    D -- "yes, still running" --> FWD["delegate._on_event(event)"]
    D -- "yes, finished/errored" --> END["end_delegate()"]
    D -- no --> OEI["_on_event(event)"]
    OEI --> H{"hidden?"}
    H -- yes --> X[ignore]
    H -- no --> AH["state_tracker.add_history(event)"]
    AH --> T{"Action or Observation"}
    T -- Action --> HA["_handle_action()"]
    T -- Observation --> HO["_handle_observation()"]
    HA --> SS{"should_step(event)?"}
    HO --> SS
    SS -- yes --> STEP["_step_with_exception_handling()"]
    SS -- no --> W[wait]
```

### `_handle_action(action)`

| Action | Handling |
|--------|----------|
| `ChangeAgentStateAction` | `set_agent_state_to(action.agent_state)` |
| `MessageAction` from `USER` | Emits `RecallAction(query=content, recall_type=WORKSPACE_CONTEXT for the first user message, else KNOWLEDGE)` with source `USER`, makes it the pending action, and sets `RUNNING` if not already |
| `MessageAction` from `AGENT` with `wait_for_response` | Sets `AWAITING_USER_INPUT` |
| `AgentDelegateAction` | `start_delegate()`, then posts `MessageAction('TASK: ' + inputs['task'])` as `USER` and sets the delegate to `RUNNING` |
| `AgentFinishAction` | `state.outputs = action.outputs`, set `FINISHED` |
| `AgentRejectAction` | `state.outputs = action.outputs`, set `REJECTED` |

### `_handle_observation(observation)`

Logs the observation (truncated to `llm.config.max_message_chars`; at info level when `LOG_ALL_EVENTS` is set). If `observation.cause` equals the pending action's id, and the agent is not `AWAITING_USER_CONFIRMATION`, it clears the pending action and transitions `USER_CONFIRMED` to `RUNNING` or `USER_REJECTED` to `AWAITING_USER_INPUT`.

### `should_step(event)`

Returns `False` whenever a delegate is active. Otherwise:

| Event | Step? |
|-------|-------|
| User `MessageAction` | Yes |
| Any `MessageAction` while not `AWAITING_USER_INPUT` | Yes |
| `AgentDelegateAction`, `CondensationAction`, `CondensationRequestAction` | Yes |
| Other actions | No |
| `NullObservation` with `cause > 0` | Yes |
| Other `NullObservation`, `AgentStateChangedObservation` | No |
| Any other observation | Yes |

Even when `should_step` is true, `_step()` only proceeds if the state is `RUNNING` and there is no pending action. A user message therefore leads to a step only after its `RecallAction` has been answered by `Memory`.

## The step: `_step()`

```mermaid
flowchart TD
    S0["_step()"] --> S1{"state == RUNNING?"}
    S1 -- no --> R0[return]
    S1 -- yes --> S2{"pending action?"}
    S2 -- yes --> R0
    S2 -- no --> S3["sync_budget_flag_with_metrics()"]
    S3 --> S4{"_is_stuck()?"}
    S4 -- yes --> ERR1["_react_to_exception(AgentStuckInLoopError)"]
    S4 -- no --> S5["run_control_flags()"]
    S5 -- "limit hit" --> ERR2["_react_to_exception(RuntimeError)"]
    S5 -- ok --> S6{"replay?"}
    S6 -- yes --> S7["action = replay_manager.step()"]
    S6 -- no --> S8["action = agent.step(state)"]
    S8 -- "malformed / no action / validation" --> EO["add ErrorObservation, return"]
    S8 -- "context window exceeded" --> CW{"enable_history_truncation?"}
    CW -- yes --> CR["add CondensationRequestAction, return"]
    CW -- no --> RAISE[LLMContextWindowExceedError]
    S7 --> S9{"action.runnable?"}
    S8 --> S9
    S9 -- yes --> S10["confirmation / security check, set pending"]
    S9 -- no --> S11
    S10 --> S11{"NullAction?"}
    S11 -- no --> S12["maybe AWAITING_USER_CONFIRMATION; attach llm_metrics; add_event(action)"]
    S11 -- yes --> R0
```

Highlights:

- **Budget sync**: `StateTracker.sync_budget_flag_with_metrics()` sets `budget_flag.current_value` to `conversation_stats.get_combined_metrics().accumulated_cost`, so spend across all LLMs (agent, condenser, delegates) counts.
- **Stuck detection** checks the delegate first, then `StuckDetector.is_stuck(headless_mode)`.
- **Control flags**: `run_control_flags()` increments the iteration counter and raises `RuntimeError` when a limit is reached.
- **Recoverable LLM errors** (`LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `FunctionCallValidationError`, `FunctionCallNotExistsError`) become an `ErrorObservation` with source `AGENT`; the agent sees the error on its next step.
- **Context window errors** are detected by type (`ContextWindowExceededError`) or by matching provider error strings (for example `'prompt is too long'`, `'context length exceeded'`). With `agent.config.enable_history_truncation` (default `True`) a `CondensationRequestAction` is emitted so the condenser shrinks the history; otherwise `LLMContextWindowExceedError` is raised.
- **Confirmation mode**: see [Actions](3.1-Actions.md#confirmation-and-security-risk-fields) and [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md).
- **Metrics**: `_prepare_metrics_for_frontend()` attaches a trimmed `Metrics` (accumulated cost, accumulated token usage, `max_budget_per_task`) to every published action as `llm_metrics`.

`step()` schedules `_step_with_exception_handling()` with `asyncio.create_task`. `_step_with_exception_handling()` catches every exception; known litellm/LLM errors are passed through, others are wrapped in a generic `RuntimeError`, and `_react_to_exception()` is called.

### The pending action

`_pending_action` is a property backed by `_pending_action_info = (action, timestamp)`. It is set for every runnable action and for the controller's own `RecallAction`, and blocks further steps until the matching observation arrives. Accessing it after 60 seconds logs a `PENDING_ACTION_TIMEOUT` message (it is not cleared automatically).

## Agent state machine

`set_agent_state_to(new_state)` is the single place where `State.agent_state` changes:

1. No-op if the state is unchanged.
2. Sets `state.agent_state` (before `_reset()` so it sees the new state).
3. On `STOPPED` or `ERROR`, calls `_reset()`: if the pending action has tool call metadata and no observation answered it, emits an `ErrorObservation` (`ERROR_ACTION_NOT_EXECUTED_STOPPED` or `ERROR_ACTION_NOT_EXECUTED_ERROR`) so the LLM conversation stays well-formed; then clears the pending action and calls `agent.reset()`.
4. On `ERROR` → `RUNNING`, calls `state_tracker.maybe_increase_control_flags_limits(headless_mode)` so the user can continue past a limit.
5. On `USER_CONFIRMED` / `USER_REJECTED` with a pending action, re-publishes it with the new `confirmation_state`.
6. Publishes `AgentStateChangedObservation('', state, reason)` with source `ENVIRONMENT`, where `reason = state.last_error` for `ERROR`.
7. Calls `save_state()` (persists `State` and conversation stats).

```mermaid
stateDiagram-v2
    [*] --> LOADING
    LOADING --> RUNNING: user message
    RUNNING --> AWAITING_USER_INPUT: agent message wait_for_response
    AWAITING_USER_INPUT --> RUNNING: user message
    RUNNING --> AWAITING_USER_CONFIRMATION: risky action
    AWAITING_USER_CONFIRMATION --> USER_CONFIRMED
    AWAITING_USER_CONFIRMATION --> USER_REJECTED
    USER_CONFIRMED --> RUNNING: observation arrives
    USER_REJECTED --> AWAITING_USER_INPUT: observation arrives
    RUNNING --> FINISHED: AgentFinishAction
    RUNNING --> REJECTED: AgentRejectAction
    RUNNING --> ERROR: exception, stuck, limit
    RUNNING --> RATE_LIMITED: rate limit, retrying
    RATE_LIMITED --> RUNNING
    ERROR --> RUNNING: user resumes, limits extended
    RUNNING --> PAUSED: ChangeAgentStateAction
    PAUSED --> RUNNING
    RUNNING --> STOPPED: stop or close()
    FINISHED --> RUNNING: new user message
```

(PAUSED/STOPPED/RESUME transitions are driven by `ChangeAgentStateAction`s from the frontend or CLI; the controller applies whatever state they carry.)

### Error reporting: `_react_to_exception(e)`

Sets `state.last_error = f'{type(e).__name__}: {e}'`. When a `status_callback` exists, maps litellm exceptions to a `RuntimeStatus` (`openhands/runtime/runtime_status.py`) and overwrites `last_error` with the status value:

| Exception | `RuntimeStatus` |
|-----------|-----------------|
| `AuthenticationError` | `ERROR_LLM_AUTHENTICATION` |
| `ServiceUnavailableError`, `APIConnectionError`, `APIError` | `ERROR_LLM_SERVICE_UNAVAILABLE` |
| `InternalServerError` | `ERROR_LLM_INTERNAL_SERVER_ERROR` |
| `BadRequestError` containing `ExceededBudget` | `ERROR_LLM_OUT_OF_CREDITS` |
| `ContentPolicyViolationError` | `ERROR_LLM_CONTENT_POLICY_VIOLATION` |
| `RateLimitError` | `RATE_LIMITED` state while retries remain; `ERROR` with `AGENT_RATE_LIMITED_STOPPED_MESSAGE` once `retry_attempt >= max_retries` (no callback call) |
| other | `ERROR` |

It then calls `status_callback('error', runtime_status, last_error)` and sets `AgentState.ERROR`.

## Shutdown and trajectories

- `close(set_stop_state=True)`: sets `STOPPED`, calls `state_tracker.close(event_stream)` (rebuilds the full history including delegate events for external consumers), unsubscribes (root only), and marks `_closed`.
- `get_trajectory(include_screenshots=False)`: asserts the controller is closed and returns `event_to_trajectory()` dicts for `state.history` (see [Event Serialization](3.4-Event-Serialization.md)).
- `save_state()`: delegates to `StateTracker.save_state()`.

## Configuration knobs

| Key | Source | Effect on the controller |
|-----|--------|--------------------------|
| `max_iterations` | `OpenHandsConfig` (default `OH_MAX_ITERATIONS = 500`) | Iteration flag limit and extension amount |
| `max_budget_per_task` | `OpenHandsConfig` (default `None`) | Budget flag limit and extension amount |
| `security.confirmation_mode` | `SecurityConfig` | Enables confirmation mode |
| `security.security_analyzer` | `SecurityConfig` | Selects the runtime's `SecurityAnalyzer`, passed to the controller |
| `default_agent` | `OpenHandsConfig` | Agent class from the registry |
| `agent.enable_history_truncation` | `AgentConfig` (default `True`) | Emit `CondensationRequestAction` on context window errors |
| `agent.cli_mode` | `AgentConfig` | Always ask for confirmation in confirmation mode; CLI system prompt |
| `agent.<name>.classpath` | `AgentConfig` | Register a custom agent class |
| `llm.max_message_chars` | `LLMConfig` | Truncation limit for logged observations |
| `replay_trajectory_path` | `OpenHandsConfig` | Replay a saved trajectory (see [Control Flags, Stuck Detection and Replay](4.2-Control-Flags,-Stuck-Detection-and-Replay.md)) |
| `LOG_ALL_EVENTS` | Environment variable | Log all events at info level |

See [Configuration Reference](17.1-Configuration-Reference.md).

## Interactions

- [Event Stream](3.3-Event-Stream-and-Storage.md): subscription and publication.
- [Runtime](8.1-Runtime-Base-and-Lifecycle.md): executes the controller's runnable actions and answers with observations.
- [Memory / Microagents](7.3-Microagents.md): answers the controller's `RecallAction`s.
- [Condensers](7.2-Condensers.md): agents call the condenser inside `step()`; the controller emits `CondensationRequestAction` on context overflow.
- [Server sessions](11.2-Sessions-and-Conversation-Management.md): `AgentSession` creates the controller and restores state; the frontend sends `ChangeAgentStateAction`s.
- [Core Agent Loop](2.1-Core-Agent-Loop.md): end-to-end walkthrough.

## Extension points

- **New agent**: subclass `Agent`, implement `step()`, set `sandbox_plugins` and a `PromptManager`, and call `Agent.register()` (or configure `classpath`). See [Agents](5-Agents.md) and [Extension Points](20-Extension-Points.md).
- **Text-based parsing**: implement `ResponseParser` with a list of `ActionParser`s.
- **Status reporting**: pass a `status_callback` to receive LLM error statuses.
