12-Security
# Security

OpenHands executes LLM-generated commands, so its security model combines **sandboxing**, **risk assessment with user confirmation**, **secret handling** and **API authentication**.

# Layers

```mermaid
flowchart TB
    LLM[LLM tool call<br/>with security_risk argument] --> AC[AgentController._step]
    AC --> SA{confirmation_mode?}
    SA -- no --> PUB[publish action]
    SA -- yes --> AN[_handle_security_analyzer]
    AN --> RISK{HIGH risk, or UNKNOWN<br/>without analyzer?}
    RISK -- yes --> WAIT[confirmation_state = AWAITING_CONFIRMATION<br/>AgentState.AWAITING_USER_CONFIRMATION]
    RISK -- no --> PUB
    WAIT -->|user confirms / rejects| PUB2[CONFIRMED → run / REJECTED → UserRejectObservation]
    PUB --> RT[Runtime in sandbox]
    PUB2 --> RT
    RT --> MASK[EventStream masks secrets before persisting]
```

# Risk levels and confirmation

- `ActionSecurityRisk`: `UNKNOWN (-1)`, `LOW (0)`, `MEDIUM (1)`, `HIGH (2)` (`openhands/events/action/action.py`).
- CodeAct tools (`execute_bash`, `execute_ipython_cell`, `str_replace_editor`, `browser`, ...) require a `security_risk` argument whose instructions come from `security_risk_assessment.j2`; `response_to_actions` copies it onto the action.
- In `AgentController._step`, when `state.confirmation_mode` is on and the action is a `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction` or `FileReadAction`:
  1. `_handle_security_analyzer(action)` lets the configured analyzer override `action.security_risk` (errors set it to `UNKNOWN`);
  2. the action awaits confirmation if the risk is `HIGH`, or if the risk is `UNKNOWN` and no analyzer is configured (fail-safe);
  3. in CLI mode (`agent.config.cli_mode`) every such action is marked `AWAITING_CONFIRMATION` and the CLI asks the user itself (`cli/tui.py`), offering yes / no / always and, for non-HIGH risk, an option to auto-confirm LOW/MEDIUM risk actions.
- Setting the agent state to `USER_CONFIRMED` / `USER_REJECTED` (via `ChangeAgentStateAction` from the UI or CLI) sets the pending action's `confirmation_state` to `CONFIRMED` / `REJECTED` and republishes it. The runtime skips actions awaiting confirmation and returns `UserRejectObservation` for rejected ones.

Configuration: `[security] confirmation_mode = true`, `security_analyzer = "llm" | "invariant"` (`SecurityConfig`), or the `confirmation_mode` / `security_analyzer` user settings.

# Security analyzers

`openhands/security/analyzer.py` defines the `SecurityAnalyzer` base class: `async security_risk(action) -> ActionSecurityRisk`, `async handle_api_request(request)` (exposed at `/api/conversations/{id}/security/{path}`) and `async close()`. Registered in `security/options.py`:

| Name | Class | Behaviour |
|---|---|---|
| `llm` | `LLMRiskAnalyzer` (`security/llm/analyzer.py`) | Trusts the `security_risk` value chosen by the agent's LLM; unknown values → `UNKNOWN` |
| `invariant` | `InvariantAnalyzer` (`security/invariant/`) | Starts the `ghcr.io/invariantlabs-ai/server:openhands` container (`openhands-invariant-server`), converts the event trace into Invariant nodes (`parser.py`, `nodes.py`) and evaluates the default or a custom policy (`policies.py`); violations map to risk levels via `get_risk` |

`AgentSession._create_security_analyzer` instantiates the analyzer named in config/settings; custom analyzers can be added by extending `SecurityAnalyzer` and registering them in `SecurityAnalyzers`.

# Sandboxing

- Commands run inside a container or pod (Docker, Remote, Kubernetes runtimes) as a non-root user, with only the workspace and configured volumes mounted (see 8.2).
- `LocalRuntime` and `CLIRuntime` provide **no isolation**; they are intended for trusted or nested environments.
- The action execution server requires `X-Session-API-Key` for all requests except `/alive`.

# Secret handling

- Provider tokens and custom secrets are `SecretStr` (`ProviderToken`, `CustomSecret`, `UserSecrets`) and are masked in API responses.
- `ProviderHandler.set_event_stream_secrets` and `AgentSession` register token values with `EventStream.set_secrets`; `EventStream` replaces any occurrence with `<secret_hidden>` before events are persisted or sent to clients.
- Provider tokens are exported to the sandbox as environment variables named by `ProviderHandler.get_provider_env_key` (`github_token`, `gitlab_token`, `bitbucket_token`) only when needed: `Runtime` refreshes them before actions that reference them (`check_cmd_action_for_provider_token_ref`).
- The agent receives only the **names and descriptions** of custom secrets in its workspace context (`custom_secrets_descriptions`), never the values.

# API protection

- `SESSION_API_KEY` protects `/api` routes (`server/dependencies.py`) and Socket.IO connections (`session_api_key` query parameter).
- `LocalhostCORSMiddleware` allows localhost origins plus `PERMITTED_CORS_ORIGINS`; `RateLimitMiddleware` limits request rates.
- Multi-user deployments replace `DefaultUserAuth` with a real `UserAuth` implementation (the enterprise server uses Keycloak-based auth) and use `ConversationValidator` to check ownership.
