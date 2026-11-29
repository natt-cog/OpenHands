12-Security
# Security

Security features in the code fall into four groups: sandbox isolation, action confirmation, secret masking and API authentication.

# Sandbox isolation

Agent actions run inside the runtime sandbox (see 7). The backend only reaches it over HTTP with a session API key. `LocalRuntime` and `CLIRuntime` have no isolation. The CLI asks the user to trust a folder before starting (`check_folder_security_agreement`, `sandbox.trusted_dirs`).

# Confirmation mode and security analyzers

```mermaid
flowchart TD
    A[Agent action: run / run_ipython / browse_interactive / edit / read] --> CM{confirmation_mode?}
    CM -- no --> EXEC[execute]
    CM -- yes --> SA{security analyzer set?}
    SA -- yes --> RISK[analyzer.security_risk action]
    SA -- no --> UNK[risk = UNKNOWN]
    RISK --> HIGH{HIGH?}
    UNK --> ASK[ask user]
    HIGH -- yes --> ASK
    HIGH -- no --> EXEC
    ASK --> UC{user decision}
    UC -- confirm --> EXEC
    UC -- reject --> REJ[UserRejectObservation]
```

`SecurityAnalyzer` (`openhands/security/analyzer.py`) has `security_risk(action) -> ActionSecurityRisk`, `handle_api_request(request)` (behind the `/api/conversations/{id}/security/...` route) and `close()`. Registered implementations (`security/options.py`, `SecurityAnalyzers`):

| Key | Class | How it rates risk |
|---|---|---|
| `invariant` | `InvariantAnalyzer` (`security/invariant/`) | Starts an Invariant Labs policy server container, converts the trace to Invariant nodes (`parser.py`, `nodes.py`), and checks it against a policy (`policies.py`). Results map to LOW/MEDIUM/HIGH |
| `llm` | `LLMRiskAnalyzer` (`security/llm/`) | Uses the `security_risk` value the LLM put in the tool call (see 4.3 `security_risk_assessment.j2`) |

In CLI mode, every such action needs confirmation.

# Secret masking

- `EventStream` replaces secret values in stored and broadcast events with `<secret_hidden>` (see 2.2).
- Provider tokens and custom secrets are injected into the sandbox as environment variables, not into prompts. The agent only gets their names and descriptions in the workspace context.
- Logging (`core/logger.py`) masks known sensitive environment values.
- Settings API responses only report whether a key is set.

# API authentication

- `SESSION_API_KEY`: when set, REST routes (`get_dependencies`) and Socket.IO connections need the matching key. The action execution server uses `X-Session-API-Key` in the same way.
- `UserAuth` decides who the user is and where their settings and tokens come from (see 9).
- `RateLimitMiddleware` limits each client to 10 requests per second.
