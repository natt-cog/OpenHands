6-Security Analyzers and Confirmation Mode
# Security Analyzers and Confirmation Mode

Docs: `docs/usage/confirmation-mode.mdx` (Overview, Configuration, CLI, Security Analyzers, LLM Risk Analyzer, Invariant Analyzer, How It Works) and `docs/usage/faqs.mdx` ("It's doing stuff without asking, is that safe?").

OpenHands lets a user approve risky actions before they reach the sandbox. Three pieces cooperate: a **risk level** attached to every runnable action, an optional **security analyzer** that assigns that level, and **confirmation mode** in `AgentController` that pauses on risky actions.

## Configuration

| Where | Key | Values |
|---|---|---|
| `config.toml` `[security]` (`SecurityConfig`, `openhands/core/config/security_config.py`) | `confirmation_mode` | `false` (default) / `true` |
| | `security_analyzer` | unset, `llm`, `invariant` |
| Env | `SECURITY_CONFIRMATION_MODE`, `SECURITY_SECURITY_ANALYZER` | same |
| GUI / SaaS `Settings` | `confirmation_mode`, `security_analyzer` | overlay `SecurityConfig` in `Session.initialize_agent` |
| REST | `GET /api/options/security-analyzers` | lists keys of `SecurityAnalyzers` |
| CLI | `/confirm` command, confirmation prompt | toggles and answers confirmation |

## Risk levels

`ActionSecurityRisk` (`openhands/events/action/action.py`): `UNKNOWN = -1`, `LOW = 0`, `MEDIUM = 1`, `HIGH = 2`. Runnable actions (`CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction`, `FileReadAction`, `MCPAction`, ...) carry `security_risk` and `confirmation_state` (`ActionConfirmationStatus.CONFIRMED`, `REJECTED`, `AWAITING_CONFIRMATION`).

The LLM itself proposes a level: every CodeAct tool schema (`execute_bash`, `execute_ipython_cell`, `str_replace_editor`, `browser`, ...) has a required `security_risk` parameter (`SECURITY_RISK_DESC`, `RISK_LEVELS = ['LOW','MEDIUM','HIGH']` in `openhands/agenthub/codeact_agent/tools/security_utils.py`). The system prompt includes `prompts/security_risk_assessment.j2`, which defines LOW/MEDIUM/HIGH differently for sandboxed runs (HIGH = data exfiltration, host access, privileged container ops) and `cli_mode` runs on the host (HIGH = sudo, global installs, deleting critical files). `set_security_risk()` in `function_calling.py` copies the argument onto the action.

## Analyzers

```mermaid
classDiagram
    class SecurityAnalyzer {
      +handle_api_request(request)
      +security_risk(action) ActionSecurityRisk
      +close()
    }
    class LLMRiskAnalyzer
    class InvariantAnalyzer {
      image_name = ghcr.io/invariantlabs-ai/server:openhands
      trace
      monitor
      get_risk(results)
    }
    SecurityAnalyzer <|-- LLMRiskAnalyzer
    SecurityAnalyzer <|-- InvariantAnalyzer
```

`openhands/security/options.py` maps names to classes: `SecurityAnalyzers = {'invariant': InvariantAnalyzer, 'llm': LLMRiskAnalyzer}`. `Runtime.__init__` (`openhands/runtime/base.py`) instantiates the configured analyzer (`self.security_analyzer`), and `AgentSession` passes it into `AgentController`.

- **`LLMRiskAnalyzer`** (`openhands/security/llm/analyzer.py`): trusts the LLM-provided `security_risk`; returns it if it is LOW/MEDIUM/HIGH, else `UNKNOWN`.
- **`InvariantAnalyzer`** (`openhands/security/invariant/`): starts (or reuses) a Docker container `openhands-invariant-server` from `ghcr.io/invariantlabs-ai/server:openhands` on a free port, opens an `InvariantClient` (`client.py`) and a `Monitor` from a policy (default template from the server, or `DEFAULT_INVARIANT_POLICY` in `policies.py`, which flags secrets in output and Python/bash code found vulnerable by semgrep). Each action is converted into Invariant trace elements by `parse_element` (`parser.py`, using `nodes.py`), checked with `monitor.check`, and `get_risk` extracts `risk=low|medium|high` from policy hits and returns the maximum (LOW when no hits, UNKNOWN on error). Requires Docker on the host running OpenHands.
- **Custom analyzers**: subclass `SecurityAnalyzer` and add it to `SecurityAnalyzers`. `handle_api_request` receives requests to `/api/conversations/{id}/security/{path}` (`openhands/server/routes/security.py`), so an analyzer can expose its own UI/API (the Invariant analyzer's policy and settings endpoints).

## Confirmation flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as AgentController
    participant S as SecurityAnalyzer
    participant U as User (GUI/CLI)
    participant R as Runtime
    A->>C: runnable action (security_risk from LLM)
    alt state.confirmation_mode and action type is Cmd/IPython/BrowseInteractive/FileEdit/FileRead
        C->>S: _handle_security_analyzer(action)
        S-->>C: ActionSecurityRisk
        alt HIGH, or UNKNOWN with no analyzer, or cli_mode
            C->>C: confirmation_state = AWAITING_CONFIRMATION
            C->>U: AgentState.AWAITING_USER_CONFIRMATION
            U-->>C: USER_CONFIRMED / USER_REJECTED
            C->>C: confirmation_state = CONFIRMED / REJECTED
        end
    end
    C->>R: action event
    alt REJECTED
        R-->>C: UserRejectObservation
    else
        R-->>C: observation
    end
```

Rules implemented in `AgentController._step` and `_handle_security_analyzer`:

- Only the five action types above are gated.
- With no analyzer configured, the risk is forced to `UNKNOWN` and **every** gated action asks for confirmation (fail-safe). Analyzer exceptions also yield `UNKNOWN`.
- With an analyzer, only `HIGH` asks; `LOW`, `MEDIUM` and `UNKNOWN` run.
- In `cli_mode` the controller always marks gated actions `AWAITING_CONFIRMATION`; the CLI (`read_confirmation_input` in `openhands/cli/tui.py`) offers *yes*, *no*, *auto_highrisk* (switch to the LLM analyzer and only ask on HIGH) and *always* (turn confirmation off).
- `set_agent_state_to(USER_CONFIRMED|USER_REJECTED)` updates the pending action; `Runtime.on_event` skips actions still awaiting confirmation and returns `UserRejectObservation` for rejected ones. On rejection the agent state becomes `AWAITING_USER_INPUT` so the user can redirect.
- Delegate controllers inherit `confirmation_mode` and the analyzer.

## Other security-related mechanisms

- Sandbox isolation itself (see [5-Runtime Architecture]); `run_as_openhands` drops root inside the sandbox.
- Secrets masking: `EventStream` replaces registered secret values (`set_secrets`) with `<secret_hidden>` before persisting events.
- Session API keys: runtimes require `X-Session-API-Key` (`SESSION_API_KEY`) on the action-execution server.
- Enterprise adds per-user auth (Keycloak) and API keys; see [10-SaaS and Enterprise].
