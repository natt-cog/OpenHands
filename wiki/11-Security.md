11-Security
# Security

OpenHands runs code that an LLM wrote. Security is handled at several layers:

```mermaid
flowchart TB
    L1[1. Sandbox isolation<br/>Docker / K8s / remote runtime, non-root user]
    L2[2. Confirmation mode<br/>user approves risky actions]
    L3[3. Security analyzers<br/>LLM self-assessment or Invariant policies]
    L4[4. Secret masking<br/>EventStream replaces secret values]
    L5[5. API auth<br/>session API keys, UserAuth, conversation validators]
    L1 --- L2 --- L3 --- L4 --- L5
```

## 1. Sandbox isolation

* Actions run in the runtime sandbox, never in the server process (see [Runtime](9-Runtime.md)).
* By default the sandbox user is `openhands` (UID 1000, `run_as_openhands = true`).
* Communication with the sandbox needs `X-Session-API-Key` when `SESSION_API_KEY` is set.
* `LocalRuntime` and `CLIRuntime` give **no** isolation. The CLI asks the user to confirm trust in a directory before using it (`check_folder_security_agreement`, `sandbox.trusted_dirs`).
* MCP stdio servers run inside the sandbox through the MCP proxy.

## 2. Confirmation mode

Enable it with `[security] confirmation_mode = true`, the GUI setting `confirmation_mode`, or CLI flags. The controller logic (`AgentController._step`):

| Situation | Needs confirmation? |
|-----------|---------------------|
| CLI mode (`agent.config.cli_mode`) | Always for `CmdRunAction`, `IPythonRunCellAction`, `BrowseInteractiveAction`, `FileEditAction`, `FileReadAction`. The CLI then auto-approves according to the user's chosen policy (always confirm, or only HIGH risk) |
| An analyzer is configured | Only if the analyzer says `HIGH` |
| No analyzer configured | Every confirmable action (risk is `UNKNOWN`) |

The approve / reject flow is described in [Key Data Flows](2.2-Key-Data-Flows.md).

## 3. Security analyzers (`openhands/security/`)

```mermaid
classDiagram
    class SecurityAnalyzer {
        handle_api_request(request)
        security_risk(action) ActionSecurityRisk
        close()
    }
    SecurityAnalyzer <|-- LLMRiskAnalyzer
    SecurityAnalyzer <|-- InvariantAnalyzer
```

`options.py` registers them by name: `{'llm': LLMRiskAnalyzer, 'invariant': InvariantAnalyzer}`. The runtime builds the configured analyzer (`security.security_analyzer`) and passes it to the controller. `GET /api/options/security-analyzers` lists the options.

### LLMRiskAnalyzer (`security/llm/analyzer.py`)

* Trusts the risk level the **LLM itself** gave. CodeAct tools have a `security_risk` parameter (`LOW` / `MEDIUM` / `HIGH`), explained to the model by `security_risk_assessment.j2`. `function_calling.set_security_risk` copies it onto the action.
* Returns that value, or `UNKNOWN`.

### InvariantAnalyzer (`security/invariant/`)

* Starts (or reuses) a Docker container `openhands-invariant-server` from `ghcr.io/invariantlabs-ai/server:openhands` and talks to it with `InvariantClient`.
* Turns each action into Invariant trace elements (`parser.py`, `nodes.py`) and checks them against a **policy** (default template from the server, or a custom one in `policies.py`).
* Maps policy results `risk=high|medium|low` to `ActionSecurityRisk` and takes the highest.
* `handle_api_request` exposes policy and settings endpoints through `/api/conversations/{id}/security/{path}` (`server/routes/security.py`) for the frontend's security modal.

### Writing an analyzer

1. Subclass `SecurityAnalyzer` and implement `async security_risk(action)`.
2. Optionally implement `handle_api_request` for custom UI endpoints.
3. Add it to `SecurityAnalyzers` in `options.py`. Optionally add a frontend modal under `frontend/src/components/...security`.

## 4. Secret handling

* **Git provider tokens** (`ProviderToken`) and **custom secrets** (`CustomSecret`) are kept in `UserSecrets` and stored by a `SecretsStore`, separately from settings.
* At session start they are exported as environment variables in the sandbox (`GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN`, custom names), and registered with `EventStream.set_secrets`. Every saved or broadcast event then has those values replaced with `<secret_hidden>`.
* Only secret **descriptions** reach the prompt (`custom_secrets_descriptions` in `RecallObservation`).
* Before running a command that refers to a provider token variable, the runtime fetches a fresh token (`_export_latest_git_provider_tokens`), which supports short-lived OAuth tokens in SaaS.
* `SecretStr` is used throughout config and settings. API responses serialize secrets as masked unless explicitly exposed.

## 5. API security

* `SESSION_API_KEY` → `check_session_api_key` dependency on every REST router, plus a check on Socket.IO connect.
* `UserAuth` (pluggable) identifies the user. `ConversationValidator` checks that a user may connect to a conversation. See [Authentication and User Data](12.3-Authentication-and-User-Data.md).
* `LocalhostCORSMiddleware` allows localhost origins (plus `PERMITTED_CORS_ORIGINS`). `RateLimitMiddleware` (10 requests per second per client, in memory) protects the API.
* File uploads can be limited by size and extension (`file_uploads_max_file_size_mb`, `file_uploads_restrict_file_types`, `file_uploads_allowed_extensions`).
