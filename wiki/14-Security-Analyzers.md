14-Security Analyzers

# Security Analyzers

Security analyzers give each agent action a risk level (`ActionSecurityRisk`). The [Agent Controller](4-Agent-Controller.md) combines that level with **confirmation mode** to decide whether to pause and ask the user before the action runs. The framework is in `openhands/security/`:

- an abstract base class, `SecurityAnalyzer`;
- a registry, `SecurityAnalyzers` in `options.py`;
- two implementations: `LLMRiskAnalyzer`, which trusts the risk the LLM declares, and `InvariantAnalyzer`, which checks policies with the Invariant Labs server in a Docker container.

Related pages: [Agent Controller](4-Agent-Controller.md), [Actions and Observations](5.1-Actions-and-Observations.md), [CodeAct Agent](6.1-CodeAct-Agent.md), [Runtime](9-Runtime.md), [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md), [CLI](15-CLI.md).

## Overview

```mermaid
flowchart LR
    CFG["SecurityConfig<br/>confirmation_mode / security_analyzer"] --> RT["Runtime.__init__<br/>SecurityAnalyzers.get(name)()"]
    RT --> SA["runtime.security_analyzer"]
    SA --> CTRL["AgentController(security_analyzer=...)"]
    LLM["LLM tool call<br/>security_risk: LOW / MEDIUM / HIGH"] --> FC["function_calling.set_security_risk()"]
    FC --> ACT["Action.security_risk"]
    ACT --> CTRL
    CTRL -->|"_handle_security_analyzer()"| SA
    SA -->|"security_risk(action)"| CTRL
    CTRL -->|"HIGH, or UNKNOWN with no analyzer"| AWAIT["AgentState.AWAITING_USER_CONFIRMATION"]
    CTRL -->|"otherwise"| RUN["execute in runtime"]
    API["/api/conversations/{id}/security/{path}"] -->|"handle_api_request()"| SA
```

## Risk levels

`ActionSecurityRisk` is an `int` enum in `openhands/events/action/action.py`, so its values can be ordered and compared with `max()`:

| Member | Value |
|---|---|
| `UNKNOWN` | -1 |
| `LOW` | 0 |
| `MEDIUM` | 1 |
| `HIGH` | 2 |

Actions that support confirmation have a `security_risk` field and a `confirmation_state` field. The `confirmation_state` values come from `ActionConfirmationStatus`: `CONFIRMED`, `REJECTED` and `AWAITING_CONFIRMATION`. `MCPAction` also has `security_risk`, which defaults to `UNKNOWN`.

### How the LLM declares risk

The CodeAct tools take a required `security_risk` parameter. These tools are `execute_bash` (`tools/bash.py`), `execute_ipython_cell` (`tools/ipython.py`), the browser tool (`tools/browser.py`), `str_replace_editor` (`tools/str_replace_editor.py`) and the LLM-based edit tool (`tools/llm_based_edit.py`). The allowed values are `RISK_LEVELS = ['LOW', 'MEDIUM', 'HIGH']`, and the parameter description is `SECURITY_RISK_DESC`; both are in `openhands/agenthub/codeact_agent/tools/security_utils.py`.

The system prompt includes `prompts/security_risk_assessment.j2`, which defines the levels. It has two variants:

| | `cli_mode` (host machine) | sandbox |
|---|---|---|
| LOW | Read-only actions: viewing files, simple calculations | Read-only actions inside the sandbox |
| MEDIUM | Edits and runs within the project, project-local installs | Edits and installs within the container, running user code |
| HIGH | System settings, global installs, `sudo`, deleting critical files, untrusted code, exfiltration | Data exfiltration, privileged container operations, host filesystem access, unverified binaries with network access |

Both variants share one global rule: escalate to **HIGH** if sensitive data leaves the environment. `function_calling.set_security_risk(action, arguments)` maps the string to `ActionSecurityRisk` and logs a warning for an invalid value.

## Configuration

`SecurityConfig` (`openhands/core/config/security_config.py`, TOML section `[security]`, `extra='forbid'`):

| Key | Type | Default | Meaning |
|---|---|---|---|
| `confirmation_mode` | `bool` | `False` | Enables pausing for user confirmation |
| `security_analyzer` | `str \| None` | `None` | A key in `SecurityAnalyzers` (`'llm'` or `'invariant'`) |

```toml
[security]
confirmation_mode = true
security_analyzer = "llm"
```

Other places these values are set:

- **Server.** `Session` (`openhands/server/session/session.py`) uses `settings.security_analyzer` when it is not `None`. `Settings` (`openhands/storage/data_models/settings.py`) persists `security_analyzer` and `confirmation_mode`. See [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md).
- **CLI.** Unless `--override-cli-mode` is given, `openhands/cli/main.py` forces `confirmation_mode = True` and `security_analyzer = 'llm'`, and sets `AgentConfig.cli_mode = True`.
- **Discovery.** `GET /api/options/security-analyzers` (`openhands/server/routes/public.py`) returns `sorted(SecurityAnalyzers.keys())`. The frontend fills its dropdown from this list.

## Base class and registry

`openhands/security/analyzer.py`:

```python
class SecurityAnalyzer:
    async def handle_api_request(self, request: Request) -> Any: ...   # NotImplementedError
    async def security_risk(self, action: Action) -> ActionSecurityRisk: ...  # NotImplementedError
    async def close(self) -> None: ...  # no-op
```

`openhands/security/options.py`:

```python
SecurityAnalyzers: dict[str, type[SecurityAnalyzer]] = {
    'invariant': InvariantAnalyzer,
    'llm': LLMRiskAnalyzer,
}
```

```mermaid
classDiagram
    class SecurityAnalyzer {
        +handle_api_request(request) Any
        +security_risk(action) ActionSecurityRisk
        +close() None
    }
    class LLMRiskAnalyzer {
        +handle_api_request(request) dict
        +security_risk(action) ActionSecurityRisk
    }
    class InvariantAnalyzer {
        +trace: list~TraceElement~
        +input: list~dict~
        +container_name = "openhands-invariant-server"
        +image_name = "ghcr.io/invariantlabs-ai/server:openhands"
        +api_host = "http://localhost"
        +timeout = 180
        +get_risk(results) ActionSecurityRisk
        +security_risk(action) ActionSecurityRisk
        +close() None
    }
    class InvariantClient {
        +server: str
        +session_id: str
        +Policy: _Policy
        +Monitor: _Monitor
        +close_session()
    }
    SecurityAnalyzer <|-- LLMRiskAnalyzer
    SecurityAnalyzer <|-- InvariantAnalyzer
    InvariantAnalyzer --> InvariantClient
```

### Instantiation

`Runtime.__init__` (`openhands/runtime/base.py`) creates the analyzer once per runtime:

```python
if self.config.security.security_analyzer:
    analyzer_cls = options.SecurityAnalyzers.get(self.config.security.security_analyzer, SecurityAnalyzer)
    self.security_analyzer = analyzer_cls()
```

An unknown name falls back to the base `SecurityAnalyzer`, whose `security_risk` raises `NotImplementedError`. The controller catches that exception and treats the risk as `UNKNOWN`. The analyzer is passed to the controller by `create_controller` in `openhands/core/setup.py` (headless and CLI) and by `AgentSession` (`security_analyzer=self.runtime.security_analyzer`). Delegate controllers inherit it too. `ServerConversation.security_analyzer` exposes it to the security API route.

## How the controller uses it

`AgentController._step()` in `openhands/controller/agent_controller.py` checks runnable actions when `state.confirmation_mode` is true and the action's exact type is `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction` or `FileReadAction`.

```mermaid
flowchart TD
    A["runnable action of a confirmable type<br/>and state.confirmation_mode"] --> B["_handle_security_analyzer(action)"]
    B --> C{"security_analyzer set?"}
    C -->|"yes"| D["action.security_risk = await analyzer.security_risk(action)<br/>(exception gives UNKNOWN)"]
    C -->|"no"| E["action.security_risk = UNKNOWN"]
    D --> F{"agent.config.cli_mode?"}
    E --> F
    F -->|"yes"| G["confirmation_state = AWAITING_CONFIRMATION<br/>(CLI applies its own policy)"]
    F -->|"no"| H{"risk == HIGH<br/>or (UNKNOWN and no analyzer)?"}
    H -->|"yes"| G
    H -->|"no"| I["run without asking"]
    G --> J["set_agent_state_to(AWAITING_USER_CONFIRMATION)"]
```

Key points:

- When an analyzer is configured, its result **overrides** the risk the LLM declared.
- With no analyzer, every confirmable action is `UNKNOWN`, so every one needs confirmation (`is_ask_for_every_action`). This fail-safe makes confirmation mode without an analyzer mean "ask for everything".
- With an analyzer, only `HIGH` actions pause outside CLI mode. `LOW`, `MEDIUM` and `UNKNOWN` actions run.
- The user replies with `ChangeAgentStateAction(USER_CONFIRMED)` or `ChangeAgentStateAction(USER_REJECTED)`. `set_agent_state_to` maps the reply to `ActionConfirmationStatus.CONFIRMED` or `REJECTED` on the pending action.
- In CLI mode every confirmable action waits, and the CLI decides by risk. It offers the always and auto-confirm-unless-HIGH options; see [CLI](15-CLI.md#event-handling-and-confirmation).

```mermaid
sequenceDiagram
    participant LLM
    participant AG as CodeActAgent
    participant C as AgentController
    participant SA as SecurityAnalyzer
    participant ES as EventStream
    participant U as User (UI / CLI)
    participant R as Runtime

    LLM-->>AG: execute_bash(command, security_risk="HIGH")
    AG->>C: CmdRunAction(security_risk=HIGH)
    C->>SA: security_risk(action)
    SA-->>C: HIGH
    C->>C: confirmation_state = AWAITING_CONFIRMATION
    C->>ES: AgentStateChanged(AWAITING_USER_CONFIRMATION) and action
    U->>ES: ChangeAgentStateAction(USER_CONFIRMED)
    ES->>C: state change gives confirmation_state=CONFIRMED
    C->>ES: re-emit confirmed action
    ES->>R: execute
```

## `LLMRiskAnalyzer` (`'llm'`)

`openhands/security/llm/analyzer.py` makes no external calls:

- `security_risk(action)` returns `action.security_risk` when it is `LOW`, `MEDIUM` or `HIGH`. It returns `UNKNOWN` when the attribute is missing, already `UNKNOWN`, or not recognized (the last case is logged as a warning).
- `handle_api_request` returns `{'status': 'ok'}`.

It is the default in the CLI and the analyzer the README recommends. Its main effect is to turn confirmation mode from "ask for everything" into "ask only for actions the LLM marked HIGH".

## `InvariantAnalyzer` (`'invariant'`)

`openhands/security/invariant/` checks the trace with the Invariant policy engine.

| File | Contents |
|---|---|
| `analyzer.py` | `InvariantAnalyzer`: container lifecycle, trace, risk mapping |
| `client.py` | `InvariantClient`: HTTP client (`httpx`) with nested `_Policy` and `_Monitor` |
| `parser.py` | Converts OpenHands events to Invariant trace elements (`parse_action`, `parse_observation`, `parse_element`, `parse_trace`, `InvariantState`) |
| `nodes.py` | Trace node models: `Message`, `ToolCall`, `Function`, `ToolOutput`, `Event`, `LLM` |
| `policies.py` | `DEFAULT_INVARIANT_POLICY` |

### Container lifecycle

`InvariantAnalyzer.__init__(policy=None, sid=None)` sets up the container and session:

1. Gets `docker.from_env()`. If that fails, it logs "Please check that Docker is running or disable the Security Analyzer" and re-raises.
2. Reuses a running container named `openhands-invariant-server`, or starts a stopped one. Otherwise it runs `ghcr.io/invariantlabs-ai/server:openhands` (`platform='linux/amd64'`), mapping port `8000/tcp` to a free host port from `find_available_tcp_port()`.
3. Polls until the container status is `running`, giving up after `timeout = 180` iterations. It then reads the host port from `NetworkSettings.Ports`.
4. Creates `InvariantClient(f'{api_host}:{api_port}', sid)`. `_create_session` retries on network errors for up to 120 s.
5. If no policy was given, fetches `Policy.get_template()` from the server, then creates the monitor with `Monitor.from_string(policy)`.

`close()` stops the container.

### Analysis

`security_risk(action)` works as follows:

1. `parse_element(self.trace, action)` converts the action:
   - a `MessageAction` becomes `Message(role='user'|'assistant')`;
   - `NullAction` and `ChangeAgentStateAction` are skipped;
   - any other action becomes an optional assistant `Message` holding the `thought`, plus a `ToolCall(id, type='function', function=Function(name=action.action, arguments=args))`.
2. It calls `monitor.check(past_events=self.input, pending_events=new)`, which is `POST /monitor/{id}/check?session_id=...`, then appends the new elements to `trace` and `input`.
3. `get_risk(results)` searches each result string for `risk=(high|medium|low)` and returns the highest match. With no matches it returns `LOW`. If the check returned an error, the risk is `UNKNOWN`.

Observations become `ToolOutput(role='tool', tool_call_id=<last ToolCall id>)`. The parser supports them, but the controller only sends actions to `security_risk`.

### Default policy

`DEFAULT_INVARIANT_POLICY` in `policies.py` contains three rules, each tagged `[risk=medium]`:

| Rule | Condition |
|---|---|
| Disallow secrets in bash commands | `call is tool:cmd_run` and `any(secrets(call.function.arguments.command))` |
| Vulnerability in python code | `call is tool:ipython_run_cell` and `semgrep(code, lang="python")` finds issues |
| Vulnerability in bash command | `call is tool:cmd_run` and `semgrep(command, lang="bash")` finds issues |

Caveat: `parse_action` uses `action.action` as the tool-call function name (for example `run` for `CmdRunAction`, `run_ipython` for `IPythonRunCellAction`). The policy rules, however, match `tool:cmd_run` and `tool:ipython_run_cell`. The constant is also not used by default: `InvariantAnalyzer()` is created without arguments and loads the server's policy template (`Policy.get_template()`) instead.

### Invariant server HTTP API (client side)

| Client method | HTTP |
|---|---|
| `_create_session` | `GET /session/new[?session_id=...]` |
| `close_session` | `DELETE /session/?session_id=...` |
| `_Policy.get_template` | `GET /policy/template` |
| `_Policy.from_string` | `POST /policy/new?session_id=...` `{rule}` |
| `_Policy.analyze` | `POST /policy/{policy_id}/analyze?session_id=...` `{trace}` |
| `_Monitor.from_string` | `POST /monitor/new?session_id=...` `{rule}` |
| `_Monitor.check` | `POST /monitor/{monitor_id}/check?session_id=...` `{past_events, pending_events}` |

## Analyzer-specific API

`openhands/server/routes/security.py` registers a catch-all route, `/api/conversations/{conversation_id}/security/{path:path}`, for GET, POST, PUT and DELETE. It forwards the request to `conversation.security_analyzer.handle_api_request(request)` and returns 404 when no analyzer is set. An analyzer can use this route to expose its own settings endpoints. The README warns that such endpoints must not grant more capabilities than the core logic does. `InvariantAnalyzer` inherits the base `handle_api_request`, so in this version it raises `NotImplementedError`.

## Implementing a custom analyzer

1. Create a submodule under `openhands/security/` with a subclass of `SecurityAnalyzer`.
2. Implement `async security_risk(action) -> ActionSecurityRisk`. Optionally implement `handle_api_request` and `close`.
3. Register the class in `SecurityAnalyzers` in `openhands/security/options.py`. It then appears in `GET /api/options/security-analyzers`, and `security.security_analyzer` can select it.
4. The constructor is called without arguments (`analyzer_cls()`), so read any settings from the environment or a config file.
5. The README also suggests an optional frontend modal under `frontend/src/components/modals/security/`.

The README (`openhands/security/README.md`) also describes `on_event`, `log_event`, `act`, `check_browsing_alignment` and `guardrail_llm`. The current classes do not define these; the README predates the move to the controller-driven `security_risk()` API.

## Key source files

| Path | Role |
|---|---|
| `openhands/security/analyzer.py` | `SecurityAnalyzer` base class |
| `openhands/security/options.py` | `SecurityAnalyzers` registry |
| `openhands/security/llm/analyzer.py` | `LLMRiskAnalyzer` |
| `openhands/security/invariant/analyzer.py` | `InvariantAnalyzer` (Docker container, risk mapping) |
| `openhands/security/invariant/client.py` | `InvariantClient` HTTP client |
| `openhands/security/invariant/parser.py` | Event-to-trace conversion |
| `openhands/security/invariant/nodes.py` | Trace node models |
| `openhands/security/invariant/policies.py` | `DEFAULT_INVARIANT_POLICY` |
| `openhands/core/config/security_config.py` | `SecurityConfig` |
| `openhands/controller/agent_controller.py` | `_handle_security_analyzer`, confirmation logic |
| `openhands/events/action/action.py` | `ActionSecurityRisk`, `ActionConfirmationStatus` |
| `openhands/agenthub/codeact_agent/tools/security_utils.py` | `RISK_LEVELS`, `SECURITY_RISK_DESC` |
| `openhands/agenthub/codeact_agent/prompts/security_risk_assessment.j2` | Risk policy prompt |
| `openhands/runtime/base.py` | Analyzer instantiation |
| `openhands/server/routes/security.py` | Analyzer API passthrough |
| `openhands/server/routes/public.py` | `GET /api/options/security-analyzers` |
