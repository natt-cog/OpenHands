8-Security
# Security Analysis and Confirmation Mode

OpenHands combines several layers of protection: sandboxed runtimes (see [6-Runtime](6-Runtime.md)), secret masking in the event stream, risk analysis of actions, and user confirmation.

# Components

| Component | Location | Role |
|---|---|---|
| `SecurityConfig` | `openhands/core/config/security_config.py` | `confirmation_mode: bool`, `security_analyzer: str` |
| `SecurityAnalyzer` | `openhands/security/analyzer.py` | Abstract base: `security_risk(action) -> ActionSecurityRisk`, `handle_api_request(request)`, `close()` |
| `SecurityAnalyzers` | `openhands/security/options.py` | Registry: `invariant` → `InvariantAnalyzer`, `llm` → `LLMRiskAnalyzer` |
| `InvariantAnalyzer` | `openhands/security/invariant/` | Runs the Invariant policy engine in a Docker container and checks the trace against policies (`policies.py`) |
| `LLMRiskAnalyzer` | `openhands/security/llm/analyzer.py` | Trusts the `security_risk` value the LLM provides as a tool argument |
| Security route | `openhands/server/routes/security.py` | Proxies `/api/conversations/{id}/security/*` to the analyzer's `handle_api_request` (used by the Invariant UI panel) |
| `ActionSecurityRisk` | `openhands/events/action/action.py` | `UNKNOWN (-1)`, `LOW`, `MEDIUM`, `HIGH` |

The available analyzers are listed by `GET /api/options/security-analyzers`.

# Risk self-assessment by the LLM

`CodeActAgent` tools that can change the system (bash, IPython, editor, browser) include a `security_risk` parameter (`tools/security_utils.py`), and the system prompt includes `security_risk_assessment.j2`. `function_calling.py` copies the value into `action.security_risk`.

# Confirmation flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as AgentController
    participant SA as SecurityAnalyzer
    participant ES as EventStream
    participant U as User
    participant R as Runtime

    A-->>C: CmdRunAction(security_risk=?)
    C->>SA: security_risk(action) (if configured)
    SA-->>C: risk override
    alt HIGH, or UNKNOWN with no analyzer
        C->>C: confirmation_state = AWAITING_CONFIRMATION
        C->>ES: add action
        C->>ES: AgentStateChanged(AWAITING_USER_CONFIRMATION)
        ES->>R: action (not executed) -> NullObservation
        U->>ES: ChangeAgentStateAction(USER_CONFIRMED or USER_REJECTED)
        alt confirmed
            C->>ES: re-emit action as CONFIRMED
            ES->>R: execute -> Observation
        else rejected
            R-->>ES: UserRejectObservation
            C->>C: AWAITING_USER_INPUT
        end
    else LOW / MEDIUM
        C->>ES: add action -> executed immediately
    end
```

Only `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction` and `FileReadAction` are subject to confirmation. In CLI mode, every such action is marked as awaiting confirmation and the CLI applies its own confirmation policy in the TUI.

# Secrets handling

- Provider tokens and custom secrets are stored in the `SecretsStore` (`UserSecrets`), never in settings returned to the UI.
- `ProviderHandler.set_event_stream_secrets()` registers token values with the `EventStream`, which replaces them with `<secret_hidden>` when persisting events.
- Tokens are exported to the sandbox as environment variables (e.g. `GITHUB_TOKEN`) only when needed (`check_cmd_action_for_provider_token_ref`) and refreshed when expiring.
- Custom secrets are injected as environment variables; only their names and descriptions are given to the agent (`custom_secrets_descriptions` in `RecallObservation`).
- The action execution server is protected with a per-session API key (`X-Session-API-Key`).
- The CLI asks the user to trust a folder before working in it (`check_folder_security_agreement`, `sandbox.trusted_dirs`).
