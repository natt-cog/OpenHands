10-Security Analyzers and Confirmation Mode

# Security Analyzers and Confirmation Mode

OpenHands can stop risky agent actions before they run. This works through two cooperating mechanisms:

- **Risk assessment.** Each runnable action carries a `security_risk: ActionSecurityRisk`. The LLM fills it in through a required `security_risk` tool argument. A pluggable **SecurityAnalyzer** can then override it.
- **Confirmation mode.** When `confirmation_mode` is on, the `AgentController` marks qualifying actions as `AWAITING_CONFIRMATION` and moves the agent to `AgentState.AWAITING_USER_CONFIRMATION`. The runtime does not execute the action until the user confirms or rejects it.

## Key files

| File | Main symbols | Role |
|---|---|---|
| `openhands/events/action/action.py` | `ActionSecurityRisk`, `ActionConfirmationStatus` | Risk and confirmation enums |
| `openhands/security/analyzer.py` | `SecurityAnalyzer` | Base class: `security_risk(action)`, `handle_api_request(request)`, `close()` |
| `openhands/security/llm/analyzer.py` | `LLMRiskAnalyzer` | Uses the risk the LLM provided |
| `openhands/security/invariant/analyzer.py` | `InvariantAnalyzer` | Checks a trace against an Invariant policy in a Docker sidecar |
| `openhands/security/invariant/client.py` | `InvariantClient` (`_Policy`, `_Monitor`) | HTTP client for the Invariant server |
| `openhands/security/invariant/parser.py` | `parse_action`, `parse_observation`, `parse_element`, `parse_trace`, `TraceElement`, `InvariantState` | Converts OpenHands events to Invariant trace nodes |
| `openhands/security/invariant/nodes.py` | `Message`, `ToolCall`, `ToolOutput`, `Function`, `Event`, `LLM` | Invariant trace models |
| `openhands/security/invariant/policies.py` | `DEFAULT_INVARIANT_POLICY` | Example policy: secrets in bash, semgrep findings in python/bash, each `[risk=medium]` |
| `openhands/security/options.py` | `SecurityAnalyzers` | Registry `{'invariant': InvariantAnalyzer, 'llm': LLMRiskAnalyzer}` |
| `openhands/security/README.md` | n/a | User-facing docs (parts describe an older event-stream design) |
| `openhands/core/config/security_config.py` | `SecurityConfig` | `confirmation_mode`, `security_analyzer` |
| `openhands/server/routes/security.py` | `security_api` | Catch-all proxy to the analyzer's `handle_api_request` |
| `openhands/server/routes/public.py` | `get_security_analyzers` | `GET /api/options/security-analyzers` returns the sorted registry keys |
| `openhands/controller/agent_controller.py` | `_handle_security_analyzer`, `_step`, `set_agent_state_to`, `_handle_observation` | Where the confirmation flow is implemented |
| `openhands/runtime/base.py` | `Runtime.__init__`, `Runtime.run_action` | Creates the analyzer and gates execution |
| `openhands/agenthub/codeact_agent/tools/security_utils.py` | `SECURITY_RISK_DESC`, `RISK_LEVELS` | Shared tool-schema text and enum |
| `openhands/agenthub/codeact_agent/prompts/security_risk_assessment.j2` | n/a | System prompt section that defines LOW/MEDIUM/HIGH |
| `openhands/agenthub/codeact_agent/function_calling.py` | `set_security_risk` | Copies the LLM's argument onto the action |

## Risk and confirmation enums

```python
class ActionSecurityRisk(int, Enum):
    UNKNOWN = -1
    LOW = 0
    MEDIUM = 1
    HIGH = 2

class ActionConfirmationStatus(str, Enum):
    CONFIRMED = 'confirmed'
    REJECTED = 'rejected'
    AWAITING_CONFIRMATION = 'awaiting_confirmation'
```

`ActionSecurityRisk` is an `int` enum, so risks are ordered. `InvariantAnalyzer.get_risk` uses `max(risks)`. These actions have a `security_risk` field that defaults to `UNKNOWN`: `CmdRunAction`, `IPythonRunCellAction` (`openhands/events/action/commands.py`), `BrowseURLAction`, `BrowseInteractiveAction` (`browse.py`), `FileReadAction`, `FileWriteAction`, `FileEditAction` (`files.py`), `MCPAction` (`mcp.py`), and `MessageAction` (`message.py`). Runnable actions also have a `confirmation_state`.

## How the LLM provides a risk

1. **Tool schemas.** The CodeAct tools `execute_bash` (`tools/bash.py`), `execute_ipython_cell` (`tools/ipython.py`), `str_replace_editor` (`tools/str_replace_editor.py`), the LLM editor (`tools/llm_based_edit.py`), and `browser` (`tools/browser.py`) each declare a `security_risk` property with `description=SECURITY_RISK_DESC` and `enum=RISK_LEVELS` (`['LOW', 'MEDIUM', 'HIGH']`). Each of these tools lists it in `required`.
2. **System prompt.** `system_prompt.j2` includes `security_risk_assessment.j2` inside `<SECURITY_RISK_ASSESSMENT>`. That template defines the levels differently for `cli_mode` (the host machine: e.g. HIGH means system-level changes, `sudo`, data exfiltration) and for the sandbox (e.g. HIGH means data exfiltration, host filesystem access, privileged container operations). It ends with the rule "Always escalate to **HIGH** if sensitive data leaves the environment."
3. **Parsing.** `set_security_risk(action, arguments)` in `function_calling.py` sets `action.security_risk = ActionSecurityRisk[arguments['security_risk']]` when the value is in `RISK_LEVELS`. Otherwise it logs a warning. The editor branch removes `security_risk` from the editor kwargs. See [CodeAct Agent](5.1-CodeAct-Agent.md).

## Security analyzers

```mermaid
classDiagram
    class SecurityAnalyzer {
        +handle_api_request(request) Any
        +security_risk(action) ActionSecurityRisk
        +close()
    }
    class LLMRiskAnalyzer {
        +handle_api_request(request)
        +security_risk(action)
    }
    class InvariantAnalyzer {
        +trace: list
        +input: list
        +container_name
        +image_name
        +monitor
        +get_risk(results) ActionSecurityRisk
        +security_risk(action)
        +close()
    }
    class InvariantClient {
        +Policy
        +Monitor
        +close_session()
    }
    SecurityAnalyzer <|-- LLMRiskAnalyzer
    SecurityAnalyzer <|-- InvariantAnalyzer
    InvariantAnalyzer --> InvariantClient
```

### Creation and ownership

`Runtime.__init__` (`openhands/runtime/base.py`) creates the analyzer:

```python
self.security_analyzer = None
if self.config.security.security_analyzer:
    analyzer_cls = options.SecurityAnalyzers.get(
        self.config.security.security_analyzer, SecurityAnalyzer
    )
    self.security_analyzer = analyzer_cls()
```

An unknown name falls back to the base `SecurityAnalyzer`. Its `security_risk` raises `NotImplementedError`, which the controller catches, so the risk becomes `UNKNOWN`. The runtime's analyzer is passed to `AgentController(security_analyzer=...)` by `AgentSession._create_controller` (`openhands/server/session/agent_session.py`) and by `create_controller` (`openhands/core/setup.py`). `ServerConversation.security_analyzer` (`openhands/server/session/conversation.py`) exposes it to the REST route.

### `LLMRiskAnalyzer` (`llm`)

This analyzer is stateless and trusts the LLM. `security_risk(action)` returns `action.security_risk` when it is LOW, MEDIUM, or HIGH. Otherwise it returns `UNKNOWN`, and logs a warning for unrecognized values. `handle_api_request` returns `{'status': 'ok'}`. The CLI uses this analyzer by default.

### `InvariantAnalyzer` (`invariant`)

This analyzer uses [Invariant](https://github.com/invariantlabs-ai/invariant) policies:

- **Sidecar.** It uses the Docker SDK to reuse or start the container `openhands-invariant-server` from the image `ghcr.io/invariantlabs-ai/server:openhands`, exposing port 8000 on a free host port (`find_available_tcp_port`). It waits up to `timeout=180` iterations for the container to be `running`, then reads the mapped host port.
- **Session and policy.** `InvariantClient(api_server, sid)` opens a session (`GET /session/new`, retried on network errors). If no `policy` was given, it fetches `GET /policy/template` and then creates a monitor with `Monitor.from_string(policy)` (`POST /monitor/new`).
- **Per action.** `security_risk(action)` converts the action into trace elements with `parse_element(self.trace, action)`:
  - `MessageAction` becomes `Message(role=user|assistant)`.
  - Other actions become an optional thought `Message` plus `ToolCall(function=Function(name=action.action, arguments=event_to_dict(action)['args']))`.
  - Observations become `ToolOutput`.

  It then calls `monitor.check(past_events=self.input, pending_events=new)` (`POST /monitor/{id}/check`), adds the new elements to the history, and passes the results to `get_risk`. `get_risk` extracts `risk=<level>` from each error string and returns the maximum, or `LOW` if there are none. If the check itself fails, the risk is `UNKNOWN`.
- `close()` stops the container.

`DEFAULT_INVARIANT_POLICY` in `policies.py` shows the policy language (`raise "..." [risk=medium] if: (call: ToolCall) call is tool:cmd_run ...`). It is not referenced elsewhere in the code. The analyzer uses the server's template.

## Confirmation mode in the controller

`SecurityConfig.confirmation_mode` reaches the controller as `AgentController(confirmation_mode=...)`, and through `StateTracker` also as `State.confirmation_mode`. The gate is in `AgentController._step`, after the agent returns an action:

```mermaid
flowchart TD
    A["action from agent.step()"] --> R{"action.runnable?"}
    R -- no --> ADD
    R -- yes --> T{"state.confirmation_mode and type in CmdRun, IPythonRunCell, BrowseInteractive, FileEdit, FileRead?"}
    T -- no --> P["_pending_action = action"]
    T -- yes --> SA["_handle_security_analyzer(action)"]
    SA --> CLI{"agent.config.cli_mode?"}
    CLI -- yes --> AW["confirmation_state = AWAITING_CONFIRMATION"]
    CLI -- no --> H{"(risk HIGH) or (risk UNKNOWN and no analyzer), and self.confirmation_mode?"}
    H -- yes --> AW
    H -- no --> P
    AW --> P
    P --> ADD{"confirmation_state AWAITING?"}
    ADD -- yes --> ST["set_agent_state_to(AWAITING_USER_CONFIRMATION)"]
    ST --> EV["event_stream.add_event(action)"]
    ADD -- no --> EV
```

`_handle_security_analyzer(action)`:

- With an analyzer: `action.security_risk = await self.security_analyzer.security_risk(action)`, which overrides the LLM's value. On any exception it sets `UNKNOWN`.
- Without an analyzer: sets `action.security_risk = UNKNOWN`. The method docstring says HIGH, but the code sets UNKNOWN. Combined with `is_ask_for_every_action` this has the same effect: every gated action needs confirmation.

The resulting policy in non-CLI mode:

| Analyzer configured? | Risk after analysis | Needs confirmation? |
|---|---|---|
| No | UNKNOWN (forced) | Yes, for every gated action |
| Yes | HIGH | Yes |
| Yes | MEDIUM / LOW / UNKNOWN | No, runs right away |

In **CLI mode** (`AgentConfig.cli_mode`), every gated action is marked `AWAITING_CONFIRMATION`. The CLI loop then decides based on risk and user preferences (see below).

Only the five action types listed are gated. `MCPAction`, `BrowseURLAction`, and `FileWriteAction` run without confirmation even though they have a `security_risk` field.

## Confirm and reject lifecycle

```mermaid
sequenceDiagram
    participant AG as Agent
    participant C as AgentController
    participant ES as EventStream
    participant R as Runtime
    participant U as User / UI

    AG-->>C: CmdRunAction(security_risk=HIGH)
    C->>C: confirmation_state = AWAITING_CONFIRMATION
    C->>C: set state AWAITING_USER_CONFIRMATION
    C->>ES: add action
    ES->>R: on_event
    R->>R: run_action returns NullObservation (not stored)
    U->>ES: ChangeAgentStateAction(USER_CONFIRMED or USER_REJECTED)
    ES->>C: set_agent_state_to(new_state)
    C->>C: pending.confirmation_state = CONFIRMED or REJECTED, thought cleared, _id = None
    C->>ES: re-add pending action (new id)
    ES->>R: on_event
    alt CONFIRMED
        R->>ES: real observation (cause = action id)
        ES->>C: _handle_observation, state USER_CONFIRMED to RUNNING
    else REJECTED
        R->>ES: UserRejectObservation
        ES->>C: _handle_observation, state USER_REJECTED to AWAITING_USER_INPUT
    end
```

Details:

- `Runtime.run_action` returns `NullObservation('')` for actions in `AWAITING_CONFIRMATION`. `_handle_action` never adds `NullObservation`s to the stream, so the controller keeps waiting. If an observation for the pending action arrives while the state is still `AWAITING_USER_CONFIRMATION`, `_handle_observation` ignores it.
- For `REJECTED`, `run_action` returns `UserRejectObservation('Action has been rejected by the user! Waiting for further user input.')`. `ConversationMemory` renders it with the suffix `[Last action has been rejected by the user]` (see [Conversation Memory](7.1-Conversation-Memory.md)).
- `set_agent_state_to` clears `thought` before re-emitting, so the UI does not show the thought twice. It resets `_id` so the event stream gives the action a new id.

### CLI behavior

`openhands/cli/main.py` enables `confirmation_mode=True` and `security_analyzer='llm'` by default unless the CLI defaults are overridden. When the agent enters `AWAITING_USER_CONFIRMATION`:

- If "always" mode was chosen earlier, the CLI sends `USER_CONFIRMED` right away.
- If "auto_highrisk" mode is on and the pending action's risk is not HIGH, it auto-confirms.
- Otherwise `read_confirmation_input(config, security_risk)` (`openhands/cli/tui.py`) shows a prompt. For HIGH risk: "HIGH RISK command detected" with Yes / No / Always. For other risks: Yes / No / Auto-confirm LOW/MEDIUM / Always.

See [CLI](15-CLI.md).

## Configuration

`SecurityConfig` (`openhands/core/config/security_config.py`, `extra='forbid'`):

| Key | Default | Meaning |
|---|---|---|
| `confirmation_mode` | `False` | Enables the confirmation gate |
| `security_analyzer` | `None` | Registry key: `'llm'` or `'invariant'` |

```toml
[security]
confirmation_mode = true
security_analyzer = "llm"
```

In the web app, `Session.initialize_agent` (`openhands/server/session/session.py`) replaces both values with the user's `Settings.confirmation_mode` and `Settings.security_analyzer` when those are not `None`. The frontend gets the list of options from `GET /api/options/security-analyzers`.

`config.template.toml` also shows a commented `enable_security_analyzer` key, but `SecurityConfig` does not define it and forbids extra keys.

## REST route

`openhands/server/routes/security.py` registers `/api/conversations/{conversation_id}/security/{path:path}` for GET, POST, PUT, and DELETE. It returns 404 if the conversation has no analyzer. Otherwise it forwards the raw `Request` to `security_analyzer.handle_api_request(request)`. Analyzers can use this to expose their own settings endpoints to the frontend. See [Application and REST Routes](11.1-Application-and-REST-Routes.md).

## Writing a new analyzer

1. Create `openhands/security/<name>/` with a class that inherits from `SecurityAnalyzer`.
2. Implement `async security_risk(action) -> ActionSecurityRisk`. Optionally implement `handle_api_request(request)` for UI endpoints and `close()` for cleanup.
3. The constructor is called with **no arguments** (`analyzer_cls()` in `Runtime.__init__`), so read any settings from the environment or from defaults.
4. Register it in `SecurityAnalyzers` in `openhands/security/options.py`. It then shows up in `GET /api/options/security-analyzers`.
5. Remember the controller rule: in non-CLI mode only `HIGH` triggers confirmation when an analyzer is configured. To be conservative, return `HIGH`.

Related: [Agent Controller](4-Agent-Controller.md), [State and State Tracking](4.1-State-and-State-Tracking.md), [Actions](3.1-Actions.md), [Runtime Base and Lifecycle](8.1-Runtime-Base-and-Lifecycle.md), [Configuration Reference](17.1-Configuration-Reference.md).
