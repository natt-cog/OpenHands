13-Security
# Security

Package: `openhands/security/`. Related: `controller/agent_controller.py`, `agenthub/codeact_agent/prompts/security_risk_assessment.j2`, `core/config/security_config.py`.

OpenHands protects users in several layers: sandbox isolation, **confirmation mode** with **security risk analysis**, secret masking, and API authentication.

## Confirmation mode and risk analysis

```mermaid
flowchart TD
    A["Agent produces runnable action"] --> CM{"confirmation_mode?"}
    CM -- no --> EX["publish -> runtime executes"]
    CM -- yes --> T{"type in CmdRun, IPython, BrowseInteractive, FileEdit, FileRead?"}
    T -- no --> EX
    T -- yes --> SA{"security_analyzer configured?"}
    SA -- yes --> R["action.security_risk = await analyzer.security_risk(action)"]
    SA -- no --> U["risk stays as set by LLM (or UNKNOWN)"]
    R --> CLI{"agent cli_mode?"}
    U --> CLI
    CLI -- yes --> AW["AWAITING_CONFIRMATION (CLI decides)"]
    CLI -- no --> H{"risk HIGH, or UNKNOWN with no analyzer?"}
    H -- yes --> AW
    H -- no --> EX
    AW --> S["agent state AWAITING_USER_CONFIRMATION"]
    S --> Y["USER_CONFIRMED: action re-published as confirmed -> executes"]
    S --> N["USER_REJECTED: UserRejectObservation -> AWAITING_USER_INPUT"]
```

- `SecurityConfig`: `confirmation_mode: bool`, `security_analyzer: str | None`. Both can be overridden per user in `Settings`.
- The LLM is asked (through `security_risk_assessment.j2` and the tools' `security_risk` parameter) to label each action `LOW`, `MEDIUM`, or `HIGH`.
- When the action is confirmed, the controller clears its `thought`, sets `confirmation_state`, resets its ID, and re-publishes it. The runtime ignores actions that are still `AWAITING_CONFIRMATION` and returns a `UserRejectObservation` for rejected ones.

## SecurityAnalyzer interface

```python
class SecurityAnalyzer:
    async def handle_api_request(self, request: Request) -> Any: ...
    async def security_risk(self, action: Action) -> ActionSecurityRisk: ...
    async def close(self) -> None: ...
```

Registered analyzers (`security/options.py:SecurityAnalyzers`):

| Name | Class | Behavior |
|------|-------|----------|
| `llm` | `LLMRiskAnalyzer` | Trusts the risk level the LLM put on the action. Default in the CLI |
| `invariant` | `InvariantAnalyzer` | Runs the Invariant Labs analyzer in a Docker container (`invariant/client.py`). Converts the trace into Invariant's format (`parser.py`, `nodes.py`) and checks it against a policy. The default policy (`policies.py`) flags secrets in bash commands and Semgrep findings in Python or bash code as medium risk |

The runtime instantiates the analyzer (`Runtime.__init__`) and passes it to the controller. The server exposes `/api/conversations/{id}/security/{path}` so analyzers can provide their own UI endpoints. The frontend has an Invariant panel (`src/api/invariant-service.ts`).

## Secret handling

- **Masking**: `EventStream.set_secrets` / `update_secrets` register provider tokens and custom secrets. `_replace_secrets` replaces them with `<secret_hidden>` in every event before it is persisted or dispatched.
- **Injection**: provider tokens and custom secrets become sandbox environment variables. Before running a command that references them, `Runtime._export_latest_git_provider_tokens` refreshes provider tokens.
- **Storage**: `SecretStr` fields in config and settings. `FileSecretsStore` stores `UserSecrets` under the file store. Serialization only exposes secrets when `context={'expose_secrets': True}` is passed.

## API and sandbox authentication

- `SESSION_API_KEY` protects the web server's REST and Socket.IO interfaces (`server/dependencies.py`, `listen_socket._invalid_session_api_key`).
- Each sandbox's action execution server requires `X-Session-API-Key` for all endpoints except `/alive` and `/server_info`.
- `LocalhostCORSMiddleware` allows localhost origins. `RateLimitMiddleware` limits each client to 10 requests per second.

## Sandbox isolation

- Actions run inside a per-conversation container (Docker or Kubernetes) or a remote runtime, as user `openhands` (UID 1000 by default, `run_as_openhands`) unless configured otherwise.
- Workspace mounts are explicit (`sandbox.volumes`). `trusted_dirs` and the CLI folder agreement guard local execution with `CLIRuntime`.
- The stuck detector and the iteration and budget limits bound runaway behavior (see [3-Agent Controller](3-Agent%20Controller.md)).

## Adding an analyzer

1. Subclass `SecurityAnalyzer` in `openhands/security/<name>/`.
2. Add it to `SecurityAnalyzers` in `security/options.py`. `/api/options/security-analyzers` lists it in the UI.
3. Optionally implement `handle_api_request` and a frontend modal.
