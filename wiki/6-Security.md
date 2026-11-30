6-Security

# Security

OpenHands' safety model has three layers: **sandbox isolation** (all agent actions run inside a [Runtime](4-Runtime%20System.md), by default a Docker container), **risk assessment** of each proposed action (by the LLM itself and/or a pluggable `SecurityAnalyzer`), and **confirmation mode**, which pauses the agent until a human approves risky actions. The code lives in `openhands/security/`, `openhands/controller/agent_controller.py`, `openhands/agenthub/codeact_agent/tools/security_utils.py` and `openhands/core/config/security_config.py`.

## Components

| Component | File | Role |
|-----------|------|------|
| `SecurityConfig` | `openhands/core/config/security_config.py` | `confirmation_mode: bool = False`, `security_analyzer: str \| None = None` (`[security]` section) |
| `SecurityAnalyzer` | `openhands/security/analyzer.py` | Base class: `security_risk(action) -> ActionSecurityRisk`, `handle_api_request(request)`, `close()` |
| `SecurityAnalyzers` | `openhands/security/options.py` | Registry `{'invariant': InvariantAnalyzer, 'llm': LLMRiskAnalyzer}` |
| `LLMRiskAnalyzer` | `openhands/security/llm/analyzer.py` | Trusts the `security_risk` the LLM put in the tool call |
| `InvariantAnalyzer` | `openhands/security/invariant/` | Runs Invariant Labs' policy engine in a side container |
| `ActionSecurityRisk` | `openhands/events/action/action.py` | `UNKNOWN=-1`, `LOW=0`, `MEDIUM=1`, `HIGH=2` |
| `ActionConfirmationStatus` | `openhands/events/action/action.py` | `confirmed`, `rejected`, `awaiting_confirmation` |
| Security API | `openhands/server/routes/security.py`, `public.py` | `/api/conversations/{id}/security/{path}` proxy and `GET /api/security-analyzers` |

## Where the analyzer lives

The analyzer is created by the runtime, not by the controller: `Runtime.__init__` (`openhands/runtime/base.py`) does

```python
if self.config.security.security_analyzer:
    analyzer_cls = options.SecurityAnalyzers.get(
        self.config.security.security_analyzer, SecurityAnalyzer
    )
    self.security_analyzer = analyzer_cls()
```

`AgentSession` passes `security_analyzer=self.runtime.security_analyzer` into `AgentController`, and `ServerConversation.security_analyzer` exposes the same object to the security API route. An unknown name falls back to the base `SecurityAnalyzer` class.

## Configuration sources

- `[security]` in `config.toml` or `SECURITY_CONFIRMATION_MODE` / `SECURITY_SECURITY_ANALYZER` env vars.
- Web UI: `Settings.confirmation_mode` and `Settings.security_analyzer` (`openhands/storage/data_models/settings.py`), applied in `Session.initialize_agent` (`openhands/server/session/session.py`). The frontend gets the option list from `GET /api/security-analyzers`.
- Interactive CLI: `openhands/cli/main.py` copies `settings.confirmation_mode` and the `/confirm` command toggles `config.security.confirmation_mode`.

```mermaid
flowchart LR
    LLM -->|"tool call with security_risk"| FC[function_calling.set_security_risk]
    FC --> A[Action.security_risk]
    A --> C{AgentController._step: confirmation_mode?}
    C -->|no| RUN[EventStream -> Runtime executes]
    C -->|yes| SA[_handle_security_analyzer]
    SA --> R{risk HIGH, or UNKNOWN and no analyzer?}
    R -->|no| RUN
    R -->|yes| WAIT[confirmation_state=AWAITING_CONFIRMATION, AgentState.AWAITING_USER_CONFIRMATION]
    WAIT -->|USER_CONFIRMED| RUN
    WAIT -->|USER_REJECTED| REJ[UserRejectObservation]
```

See [6.1-Security Analyzers](6.1-Security%20Analyzers.md) and [6.2-Risk Levels and Confirmation Mode](6.2-Risk%20Levels%20and%20Confirmation%20Mode.md).
