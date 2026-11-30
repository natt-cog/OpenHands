12-Security Analysis

# Security Analysis

OpenHands can ask the user to confirm risky actions before they run. Two pieces work together: **confirmation mode** in the controller and an optional **security analyzer** that rates each action.

## Configuration

`[security]` (`SecurityConfig`, `openhands/core/config/security_config.py`):

| Field | Default | Meaning |
|---|---|---|
| `confirmation_mode` | `false` | Require confirmation for risky actions |
| `security_analyzer` | `None` | Name of the analyzer: `llm` or `invariant` |

In the web UI both values are part of the user `Settings`.

## Analyzers

`SecurityAnalyzer` (`openhands/security/analyzer.py`) is the base class:

```python
class SecurityAnalyzer:
    async def handle_api_request(self, request: Request) -> Any: ...
    async def security_risk(self, action: Action) -> ActionSecurityRisk: ...
    async def close(self) -> None: ...
```

`SecurityAnalyzers` in `openhands/security/options.py` registers the implementations:

| Name | Class | How risk is computed |
|---|---|---|
| `llm` | `LLMRiskAnalyzer` (`security/llm/analyzer.py`) | Uses the `security_risk` value (`LOW`, `MEDIUM`, `HIGH`) that the agent's LLM put in the tool call. CodeActAgent's tools include this argument, and `security_risk_assessment.j2` explains the levels in the system prompt |
| `invariant` | `InvariantAnalyzer` (`security/invariant/`) | Starts the `ghcr.io/invariantlabs-ai/server:openhands` container, converts the event trace into Invariant nodes (`nodes.py`, `parser.py`), and checks it against a policy (`policies.py`, or the server's default template). Policy violations map to risk levels |

## Flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as AgentController
    participant SA as SecurityAnalyzer
    participant UI as User
    participant R as Runtime
    A->>C: runnable action (security_risk from tool call)
    C->>SA: security_risk(action)
    SA-->>C: LOW / MEDIUM / HIGH / UNKNOWN
    alt confirmation_mode and risk is HIGH (or UNKNOWN without analyzer)
        C->>C: confirmation_state = AWAITING_CONFIRMATION
        C->>UI: AgentStateChangedObservation(awaiting_user_confirmation)
        R-->>C: ignores the action (NullObservation)
        UI->>C: ChangeAgentStateAction(user_confirmed or user_rejected)
        C->>R: re-publish action with CONFIRMED or REJECTED
        R-->>C: Observation or UserRejectObservation
    else
        C->>R: action runs immediately
    end
```

Details are in `AgentController._handle_security_analyzer` and `_step` (see [5-Agent Controller](5-Agent_Controller.md)). In the CLI, every runnable action waits for confirmation when confirmation mode is on, and the CLI prompt offers yes, no and "Always proceed" choices (`read_confirmation_input` in `openhands/cli/tui.py`).

## API

`openhands/server/routes/security.py` forwards `/api/conversations/{id}/security/{path}` (all methods) to the analyzer's `handle_api_request`, which lets an analyzer expose its own UI endpoints (for example policy editing for Invariant).

## Other safety mechanisms

- Secrets registered on the event stream are replaced with `<secret_hidden>` before events are stored or sent ([4-Event System](4-Event_System.md)).
- The action execution server can require `X-Session-API-Key` ([10.1-Action Execution Server](10.1-Action_Execution_Server.md)).
- `ReadOnlyAgent` has no tools that modify files.
- Iteration and budget limits stop runaway agents ([5.1-State, Control Flags and Stuck Detection](5.1-State_Control_Flags_and_Stuck_Detection.md)).
