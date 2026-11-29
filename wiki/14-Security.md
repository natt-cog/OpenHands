14-Security
# Security

OpenHands runs LLM-generated commands, so it combines sandboxing (see [Runtime](8-Runtime.md)) with **risk assessment** and **user confirmation** of actions.

Source: `openhands/security/`, `openhands/controller/agent_controller.py`, `openhands/core/config/security_config.py`.

## Risk levels

Actions that can change the environment (`CmdRunAction`, `IPythonRunCellAction`, `FileEditAction`, `FileWriteAction`, `BrowseInteractiveAction`, `MCPAction`, ...) carry:

- `security_risk: ActionSecurityRisk` with values `UNKNOWN (-1)`, `LOW (0)`, `MEDIUM (1)`, `HIGH (2)`;
- `confirmation_state: ActionConfirmationStatus` with values `confirmed`, `rejected`, `awaiting_confirmation`.

The LLM sets an initial risk: CodeAct tool schemas include a required `security_risk` parameter (`LOW`, `MEDIUM`, `HIGH`), parsed in `function_calling.py`.

## Security analyzers

```python
class SecurityAnalyzer:
    async def handle_api_request(self, request: Request) -> Any: ...
    async def security_risk(self, action: Action) -> ActionSecurityRisk: ...
    async def close(self) -> None: ...
```

`openhands/security/options.py`:

| Name | Class | Behavior |
|---|---|---|
| `llm` | `LLMRiskAnalyzer` | Trusts the risk provided by the LLM; unknown or missing values become `UNKNOWN` |
| `invariant` | `InvariantAnalyzer` | Starts an Invariant Labs analyzer server in a Docker container, sends the event trace and a policy (`invariant/policies.py`), and maps results with `risk=high/medium/low` to the highest `ActionSecurityRisk` (default `LOW`) |

The runtime instantiates the analyzer named in `config.security.security_analyzer` and the controller receives it. `/api/conversations/{id}/security/{path}` forwards UI requests to `handle_api_request` (the Invariant analyzer exposes its policy and settings there).

## Confirmation flow

```mermaid
flowchart TD
    A["Agent returns runnable Action"] --> B{"security_analyzer configured?"}
    B -- yes --> C["action.security_risk = analyzer.security_risk(action)<br/>(UNKNOWN on error)"]
    B -- no --> D["keep LLM-provided risk"]
    C --> E{"confirmation_mode?"}
    D --> E
    E -- no --> RUN["publish action, runtime executes"]
    E -- yes --> F{"HIGH risk, or UNKNOWN with no analyzer,<br/>or CLI mode asking for every action?"}
    F -- no --> RUN
    F -- yes --> G["confirmation_state = AWAITING_CONFIRMATION<br/>agent state AWAITING_USER_CONFIRMATION"]
    G --> H{"user"}
    H -- "USER_CONFIRMED" --> I["confirmation_state = CONFIRMED"] --> RUN
    H -- "USER_REJECTED" --> J["UserRejectObservation"]
```

While awaiting confirmation the runtime returns `NullObservation` for the action; once confirmed, the controller re-publishes it. The CLI offers `yes`, `no`, `always` (disable confirmation) and `auto_highrisk` (confirm only high-risk actions).

## Configuration

`SecurityConfig` (`[security]` in TOML):

| Option | Default | Meaning |
|---|---|---|
| `confirmation_mode` | `false` | Ask before executing risky actions |
| `security_analyzer` | `None` | `llm`, `invariant` or unset |

## Other protections

- **Secret masking.** Values registered with `EventStream.set_secrets` are replaced by `<secret_hidden>` before events are persisted.
- **Session API key.** `SESSION_API_KEY` protects the app server and the action execution server.
- **Sandbox user.** The action server runs as the unprivileged `openhands` user by default (`run_as_openhands`).
- **CLI folder trust.** The CLI asks the user to trust the working directory (`check_folder_security_agreement`, `sandbox.trusted_dirs`).
- **Rate limiting and CORS.** `RateLimitMiddleware` and `LocalhostCORSMiddleware` in `server/listen.py`.
