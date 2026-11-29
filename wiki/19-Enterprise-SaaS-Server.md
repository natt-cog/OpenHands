19-Enterprise SaaS Server

# Enterprise SaaS Server

The `enterprise/` directory holds the multi-tenant server behind OpenHands Cloud. It does not fork the open-source server. It **reuses the OSS FastAPI app** (`openhands.server.app.app`) and the Socket.IO server (`openhands.server.listen_socket.sio`), then:

- **adds** routers, middleware, Prometheus metrics, webhooks, billing and integrations on top of the OSS app, and
- **replaces** OSS components through the dynamic-import extension points (`get_impl(...)`): server config, conversation manager, settings/secrets/conversation stores, user auth, monitoring listener, MCP config, experiment manager, conversation validator and git provider services.

`enterprise/README.md` describes the same split ("Enterprise stacks on top of OSS" and "Enterprise overrides the implementation in OSS"). The code is under the Polyform Free Trial license (`enterprise/LICENSE`), not MIT.

For the OSS server that this page builds on, see [Server](10-Server.md), [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md), [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md) and [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md). The general override mechanism is covered in [Extension Points](20-Extension-Points.md).

## Architecture overview

```mermaid
flowchart TB
    subgraph Clients
        FE["Browser SPA (frontend/build)"]
        WH["Webhooks: GitHub / GitLab / Slack / Jira / Jira DC / Linear / Stripe"]
        NR["Nested runtimes (FILE_STORE_WEB_HOOK_URL)"]
    end

    subgraph SaaS["saas_server.py  (uvicorn saas_server:app)"]
        ASGI["socketio.ASGIApp(sio, other_asgi_app=base_app)"]
        MW["SetAuthCookieMiddleware + CORSMiddleware + CacheControlMiddleware"]
        OSS["OSS routes (openhands.server.app)"]
        ENT["Enterprise routers: auth, user, billing, api_keys, email, feedback, integrations, event_webhook, readiness"]
        MCP["/mcp (OSS mcp_server + optional Tavily proxy)"]
        MET["/internal/metrics (Prometheus)"]
    end

    subgraph Impl["Overrides selected by SaaSServerConfig"]
        CM["ClusteredConversationManager / SaasNestedConversationManager / LegacyConversationManager"]
        UA["SaasUserAuth"]
        ST["SaasSettingsStore / SaasSecretsStore / SaasConversationStore"]
    end

    subgraph Infra
        PG[("PostgreSQL (SQLAlchemy + Alembic)")]
        RD[("Redis")]
        KC["Keycloak"]
        RAPI["Remote runtime API"]
        LL["LiteLLM proxy"]
        STR["Stripe"]
        PH["PostHog"]
    end

    FE --> ASGI
    WH --> ASGI
    NR --> ASGI
    ASGI --> MW --> OSS
    MW --> ENT
    MW --> MCP
    ASGI --> MET
    OSS --> CM
    OSS --> UA
    OSS --> ST
    ENT --> UA
    CM --> RD
    CM --> RAPI
    UA --> KC
    ST --> PG
    ENT --> PG
    ENT --> LL
    ENT --> STR
    ENT --> PH
```

## Entry point: `enterprise/saas_server.py`

`saas_server.py` calls `load_dotenv()` before any other import, so module-level constants (most enterprise configuration is read from the environment at import time) see `.env` values. It then:

1. Calls `patch_mcp_server()` (from `server/routes/mcp_patch.py`) to optionally mount a Tavily search proxy on the OSS MCP server.
2. Adds `GET /saas`, which returns `{'saas': True}`.
3. Mounts `metrics_app()` at `/internal/metrics` (a trailing slash is required).
4. Includes the enterprise routers. Some are conditional:
   - The GitHub integration router only if `GITHUB_APP_CLIENT_ID` is set.
   - The GitLab integration router only if `GITLAB_APP_CLIENT_ID` is set.
   - Jira, Jira DC and Linear routers only if `ENABLE_JIRA`, `ENABLE_JIRA_DC` and `ENABLE_LINEAR` are `true`.
   - `add_github_proxy_routes` and `add_debugging_routes` register routes only when their own env flags are set (see the routes table below).
5. Adds `CORSMiddleware` (origins from `PERMITTED_CORS_ORIGINS`), the OSS `CacheControlMiddleware`, and `SetAuthCookieMiddleware`.
6. Mounts `SPAStaticFiles` at `/` from `FRONTEND_DIRECTORY` (default `./frontend/build`).
7. Registers exception handlers: `RateLimitException` returns 429 (via `setup_rate_limit_handler`); `NoCredentialsError` and `ExpiredError` return 401.
8. Exposes `app = socketio.ASGIApp(sio, other_asgi_app=base_app)`.

`enterprise/Dockerfile` builds on `ghcr.io/all-hands-ai/openhands:${OPENHANDS_VERSION}`, installs Node.js 20 (needed for `npx`-based MCP proxies) and the enterprise Python dependencies, copies `enterprise/` to `/app`, and runs `uvicorn saas_server:app --host 0.0.0.0 --port 3000`. The `Makefile` targets `build`, `run`, `start-backend` and `lint` wrap the same `uvicorn saas_server:app` command for local development.

## How enterprise classes replace OSS classes

The OSS server reads class paths from env vars and `ServerConfig` fields, and loads them with `openhands.utils.import_utils.get_impl`. `load_server_config()` (`openhands/server/config/server_config.py`) instantiates the class named by `OPENHANDS_CONFIG_CLS`. `openhands/server/shared.py` then reads the class fields of that config.

| OSS extension point | Selected by | Enterprise implementation |
|---|---|---|
| `ServerConfig` | env `OPENHANDS_CONFIG_CLS` | `server.config.SaaSServerConfig` |
| `ConversationManager` | `SaaSServerConfig.conversation_manager_class` (env `CONVERSATION_MANAGER_CLASS`) | default `server.clustered_conversation_manager.ClusteredConversationManager`; alternatives `server.saas_nested_conversation_manager.SaasNestedConversationManager` and `server.legacy_conversation_manager.LegacyConversationManager` |
| `SettingsStore` | `settings_store_class` | `storage.saas_settings_store.SaasSettingsStore` |
| `SecretsStore` | `secret_store_class` | `storage.saas_secrets_store.SaasSecretsStore` |
| `ConversationStore` | `conversation_store_class` | `storage.saas_conversation_store.SaasConversationStore` |
| `MonitoringListener` | `monitoring_listener_class` | `server.saas_monitoring_listener.SaaSMonitoringListener` |
| `UserAuth` | `user_auth_class` | `server.auth.saas_user_auth.SaasUserAuth` |
| `OpenHandsMCPConfig` | env `OPENHANDS_MCP_CONFIG_CLS` | `server.mcp.mcp_config.SaaSOpenHandsMCPConfig` |
| `ExperimentManager` | env `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `experiments.experiment_manager.SaaSExperimentManager` |
| `ConversationValidator` | env `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `storage.saas_conversation_validator.SaasConversationValidator` |
| `GitHubService` / `GitLabService` / `BitBucketService` | env `OPENHANDS_GITHUB_SERVICE_CLS` / `OPENHANDS_GITLAB_SERVICE_CLS` / `OPENHANDS_BITBUCKET_SERVICE_CLS` | `integrations.github.github_service.SaaSGitHubService`, `integrations.gitlab.gitlab_service.SaaSGitLabService`, `integrations.bitbucket.bitbucket_service.SaaSBitBucketService` |

The repository contains the env var names (in the OSS loaders) and the enterprise classes. The values used in production are set by the deployment, which is not in this repository.

### `SaaSServerConfig` (`enterprise/server/config.py`)

`SaaSServerConfig` sets `app_mode = AppMode.SAAS`. Its constructor calls `_get_app_slug()`, which signs an RS256 JWT with `GITHUB_APP_PRIVATE_KEY` and calls `https://api.github.com/app` to get the GitHub App slug. `verify_config()` requires `OPENHANDS_CONFIG_CLS` and `POSTHOG_CLIENT_KEY`. It also requires `github_client_id` when `GITHUB_APP_CLIENT_ID` is set. `get_config()` returns the payload that the frontend reads from `/api/options/config`:

| Key | Source |
|---|---|
| `APP_MODE`, `APP_SLUG`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY` | config fields |
| `FEATURE_FLAGS.ENABLE_BILLING` / `HIDE_LLM_SETTINGS` | env `ENABLE_BILLING` / `HIDE_LLM_SETTINGS` (`'true'`) |
| `FEATURE_FLAGS.ENABLE_JIRA` / `ENABLE_JIRA_DC` / `ENABLE_LINEAR` | `server/auth/constants.py` |
| `PROVIDERS_CONFIGURED` | GitHub, GitLab or Bitbucket when `*_APP_CLIENT_ID` is set; `ENTERPRISE_SSO` when `ENABLE_ENTERPRISE_SSO` is set |
| `MAINTENANCE.startTime` | env `MAINTENANCE_START_TIME` (optional) |
| `AUTH_URL` | env `AUTH_URL` (optional) |

## Conversation managers

All three managers implement the OSS `ConversationManager` interface (see [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md)). They use the Redis client of the Socket.IO manager (`sio.manager.redis`). That client exists only when `REDIS_HOST` is set, because `openhands/server/shared.py` then creates `socketio.AsyncRedisManager`.

```mermaid
classDiagram
    class ConversationManager {
        <<abstract>>
        +maybe_start_agent_loop()
        +send_event_to_conversation()
        +close_session()
        +get_agent_loop_info()
    }
    class StandaloneConversationManager
    class ClusteredConversationManager {
        -_redis_listen_task
        -_redis_update_task
        +request_llm_completion()
        -_process_message()
        -_update_state_in_redis()
        -_disconnect_from_stopped()
    }
    class SaasNestedConversationManager {
        +event_retrieval: EventRetrieval
        -_create_runtime()
        -_start_conversation()
        -_poll_events()
        +ensure_num_conversations_below_limit()
    }
    class LegacyConversationManager {
        +conversation_manager: SaasNestedConversationManager
        +legacy_conversation_manager: ClusteredConversationManager
        +should_start_in_legacy_mode()
    }
    ConversationManager <|-- StandaloneConversationManager
    StandaloneConversationManager <|-- ClusteredConversationManager
    ConversationManager <|-- SaasNestedConversationManager
    ConversationManager <|-- LegacyConversationManager
    LegacyConversationManager o-- SaasNestedConversationManager
    LegacyConversationManager o-- ClusteredConversationManager
```

### `ClusteredConversationManager`

This manager extends `StandaloneConversationManager`, so agent loops run inside the server pods. Redis coordinates the replicas:

| Mechanism | Detail |
|---|---|
| Ownership key | `ohcnv:{user_id}:{conversation_id}`. `maybe_start_agent_loop` runs `SET NX EX 15` (`_REDIS_ENTRY_TIMEOUT_SECONDS`). Only the replica that creates the key starts the loop. |
| Connection key | `ohcnct:{user_id}:{conversation_id}:{connection_id}` |
| Heartbeat | `_update_state_in_redis_task` refreshes the keys of local loops and connections every 5 s (`_REDIS_UPDATE_INTERVAL_SECONDS`) |
| Pub/sub channel | `session_msg`, with message types `event`, `close_session`, `session_closing`, `llm_completion`, `llm_completion_response` |
| Remote LLM calls | `request_llm_completion` publishes `llm_completion`. The owning replica calls `llm_registry.request_extraneous_completion` and publishes the response. The caller polls with `_REDIS_POLL_TIMEOUT = 0.15`. |
| Cleanup | `_cleanup_stale` runs every 15 s (`_CLEANUP_INTERVAL_SECONDS`), including `_disconnect_from_stopped` and `_close_disconnected` |
| Failover | `_handle_remote_conversation_stopped` loads the user's settings via `SaasSettingsStore` and restarts the loop locally if the user is under `max_concurrent_conversations`; otherwise it disconnects the socket |

`__post_init__` adds 1 to `config.max_concurrent_conversations`, because the Redis key is set before the running-conversation count is checked. `_start_agent_loop` subscribes a `conversation_callbacks` handler (`EventStreamSubscriber.SERVER`) to the event stream. It forwards each `AgentStateChangedObservation` to `invoke_conversation_callbacks` on the main event loop.

### `SaasNestedConversationManager`

Here the agent loop runs inside a remote runtime container that runs its own OpenHands server (`main_module='openhands.server'`). The SaaS server only provisions and proxies. `attach_to_conversation`, `join_conversation`, `send_to_event_stream` and `request_llm_completion` raise `ValueError('unsupported_operation')`, because clients connect directly to the nested server URL in `AgentLoopInfo.url`.

```mermaid
sequenceDiagram
    participant API as "OSS route (create/start)"
    participant NM as SaasNestedConversationManager
    participant R as Redis
    participant RAPI as "Remote runtime API"
    participant NS as "Nested OpenHands server"
    API->>NM: maybe_start_agent_loop(sid, settings, user_id)
    NM->>R: GET ohcnv:{user}:{sid}
    NM->>RAPI: GET /sessions/{sid}
    alt status STOPPED and not starting
        NM->>R: SET ohcnv key EX 300
        NM-->>API: AgentLoopInfo(status=STOPPED)
        NM->>NM: create_task(_start_agent_loop)
        NM->>NM: ensure_num_conversations_below_limit()
        NM->>RAPI: RemoteRuntime.connect()
        NM->>NS: POST /api/settings
        NM->>NS: POST /api/add-git-providers
        NM->>NS: POST /api/secrets (per custom secret)
        NM->>NS: POST /api/conversations/{sid}/exp-config
        NM->>NS: POST /api/conversations (with SaaS MCP config)
        NM->>NS: GET /api/conversations/{sid}/events (up to 5 tries, 5 s apart)
        NM->>R: DEL ohcnv key
    else running or starting
        NM-->>API: AgentLoopInfo(url, session_api_key, status)
    end
```

Key details:

- **Runtime env.** `_create_runtime` builds a `RemoteRuntime` and sets these `runtime_startup_env_vars` for the nested server: `CONVERSATION_MANAGER_CLASS=...StandaloneConversationManager`, `RUNTIME=local`, `SERVE_FRONTEND=0`, `port=60000`, `VSCODE_PORT=60001`, `WORK_PORT_1/2=12000/12001`, `ALLOW_SET_CONVERSATION_ID=1`, `FILE_STORE_PATH=/workspace/.openhands/file_store`, `WORKSPACE_BASE=/workspace/project`, `SANDBOX_CLOSE_DELAY=0`, `INIT_GIT_IN_EMPTY_WORKSPACE=1`, plus `WEB_HOST` and `PERMITTED_CORS_ORIGINS`. It also replaces `runtime.setup_initial_env` with a no-op.
- **Event retrieval.** `get_instance` selects `EventRetrieval.POLLING` when `WEB_HOST` contains `localhost`, and `WEBHOOK_PUSH` otherwise. In push mode the runtime gets `FILE_STORE_WEB_HOOK_URL={PERMITTED_CORS_ORIGINS[0]}/event-webhook/batch` and `FILE_STORE_WEB_HOOK_BATCH=1`. In polling mode `_poll_events` copies new event files from each running nested conversation every 10 s (`_POLLING_INTERVAL`).
- **Runtime API.** Calls go to `config.sandbox.remote_runtime_api_url` (`/list`, `/sessions/{sid}`) with header `X-API-Key: config.sandbox.api_key`. Nested URLs follow `RUNTIME_URL_PATTERN` (default `https://{runtime_id}.prod-runtime.all-hands.dev`) + `/api/conversations/{conversation_id}`.
- **Status mapping.** `_parse_status` maps runtime `PAUSED` to `ConversationStatus.STOPPED` and runtime `STOPPED` to `ARCHIVED`.
- **Concurrency limit.** `ensure_num_conversations_below_limit` closes the oldest conversations. Before closing one, it emits an `oh_event` with id `AGENT_ERROR$TOO_MANY_CONVERSATIONS` to that conversation's room.
- **MCP.** `_get_mcp_config` gets or creates the user's `MCP_API_KEY` in `ApiKeyStore` and points the nested agent at `https://{WEB_HOST}/mcp/mcp` (streamable HTTP). This config is merged with `settings.mcp_config`.

### `LegacyConversationManager`

This is a migration shim (its docstring dates it to 2025-07-23). It wraps one nested manager and one clustered manager. `should_start_in_legacy_mode` queries `/sessions/{id}` and treats a runtime as legacy when `'openhands.server' not in runtime['command']`. Results are cached for `_LEGACY_ENTRY_TIMEOUT_SECONDS = 3600`.

### Event webhook (`server/routes/event_webhook.py`)

Nested runtimes push file-store writes to `/event-webhook`:

- `POST /event-webhook/batch` accepts a list of `BatchOperation` (`method`, `path`, `content`, `encoding`) and processes it in a background task.
- `POST` and `DELETE /event-webhook/{path:path}` handle single writes.

For every new conversation in a batch, the `X-Session-API-Key` header is compared with the runtime's session key; operations that fail the check are skipped. Writes are dispatched by sub-path:

| Sub-path | Handler (`server/utils/conversation_callback_utils.py`) |
|---|---|
| `events/*.json` | `process_event`: writes to the shared file store; on `AgentStateChangedObservation` it calls `invoke_conversation_callbacks` and, when the state is not `RUNNING`, `update_active_working_seconds` |
| `metadata.json` | `update_conversation_metadata` (title, cost, token counts in `conversation_metadata`) |
| `agent_state.pkl` | `update_agent_state` |
| `conversation_stats.pkl` | `update_conversation_stats` |
| `settings.json`, `secrets.json`, `event_cache*`, `exp_config.json` | ignored |

## Authentication

The SaaS server uses **Keycloak** as its identity broker. Git providers (GitHub, GitLab, Bitbucket) and enterprise SSO are Keycloak identity providers. OSS auth is described in [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md).

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as "SaaS server (/oauth)"
    participant K as Keycloak
    participant DB as PostgreSQL
    B->>K: login (kc_idp_hint = github / gitlab / ...)
    K->>S: GET /oauth/keycloak/callback?code&state
    S->>K: TokenManager.get_keycloak_tokens(code)
    S->>K: get_user_info(access_token)
    S->>K: GET /realms/{realm}/broker/{idp}/token
    S->>DB: store encrypted IdP tokens (auth_tokens)
    S->>S: UserVerifier waitlist check
    S->>K: validate_offline_token(user_id)
    alt no valid offline token (and idp_type != saml)
        S-->>B: redirect to Keycloak with scope offline_access
        B->>S: GET /oauth/keycloak/offline/callback
    end
    S->>DB: has user_settings.accepted_tos?
    S-->>B: 302 (to /accept-tos if needed) + Set-Cookie keycloak_auth (HS256 JWT)
    S->>S: schedule_gitlab_repo_sync(user_id)
```

### Components

| Component | File | Role |
|---|---|---|
| `SaasUserAuth` | `server/auth/saas_user_auth.py` | `UserAuth` implementation. `get_instance` tries a bearer API key first (`Authorization: Bearer ...`, or `X-Session-API-Key` as a fallback for MCP clients), then the `keycloak_auth` cookie. It applies a per-user Redis rate limit `10/second; 100/minute`. `get_provider_tokens` loads IdP tokens from `auth_tokens` through `TokenManager.get_idp_token`. |
| `TokenManager` | `server/auth/token_manager.py` | Keycloak code exchange, refresh, logout, offline tokens (`offline_tokens` table), IdP token storage and refresh (`_refresh_github_token`, `_refresh_gitlab_token`, `_refresh_bitbucket_token`), GitHub App installation tokens (`store_org_token`/`load_org_token`). Tokens are encrypted with Fernet using a key derived from SHA-256 of `config.jwt_secret` (`create_encryption_utility`). |
| `keycloak_manager` | `server/auth/keycloak_manager.py` | `get_keycloak_openid()` / `get_keycloak_admin()` clients (internal `KEYCLOAK_SERVER_URL` or external `KEYCLOAK_SERVER_URL_EXT`) |
| `SetAuthCookieMiddleware` | `server/middleware.py` | For `/api*` (except public endpoints such as `/api/options/config`, `/api/keycloak/callback`, Stripe callbacks) and `/mcp*`: requires credentials, decodes the cookie to enforce TOS acceptance (`TosNotAcceptedError`), re-sets the cookie when `SaasUserAuth.refreshed`, enforces `email_verified` (403), and on `AuthError` logs out of Keycloak and deletes the cookie |
| `UserVerifier` | `server/auth/auth_utils.py`, `github_utils.py` | Optional waitlist from `GITHUB_USER_LIST_FILE` or a Google Sheet `GITHUB_USERS_SHEET_ID` (`sheets_client.py`); disabled by `DISABLE_WAITLIST=true` |
| Auth errors | `server/auth/auth_error.py` | `AuthError`, `NoCredentialsError`, `EmailNotVerifiedError`, `BearerTokenError`, `CookieError`, `TosNotAcceptedError`, `ExpiredError` |
| `SaasConversationValidator` | `storage/saas_conversation_validator.py` | Socket.IO connect validation: API key → user id (requires an offline token), then `ConversationStore.validate_metadata` |

Background integrations (GitHub, Slack, Jira, ...) act for a user without a browser session. They use `get_user_auth_from_keycloak_id`, which builds a `SaasUserAuth` from the stored offline token.

## Rate limiting (`server/rate_limit.py`)

`create_redis_rate_limiter(windows)` builds a `RateLimiter` from `limits.aio.strategies.FixedWindowRateLimiter` over `RedisStorage` (`storage.redis.get_redis_authed_url()`). `RateLimiter.hit(namespace, key)` raises `RateLimitException` (HTTP 429). If Redis fails, the error is logged and the request is allowed. `_rate_limit_exceeded_handler` adds `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` and `Retry-After` headers.

## MCP

- `SaaSOpenHandsMCPConfig.create_default_mcp_server_config` returns an `MCPSHTTPServerConfig(url=f'https://{host}/mcp/mcp', api_key=...)` with a per-user `MCP_API_KEY`. The code comments explain why it uses streamable HTTP rather than SSE: stateless connections work across replicas and survive pod restarts.
- `patch_mcp_server()` mounts `tavily-mcp@0.2.1` (via `NpxStdioTransport`) on the OSS `mcp_server` under prefix `tavily` when `ENABLE_MCP_SEARCH_ENGINE=true` and `TAVILY_API_KEY` is set.

See [MCP Integration](13-MCP-Integration.md) for the OSS MCP server and client.

## Enterprise routes

| Router (file) | Prefix | Main endpoints |
|---|---|---|
| `readiness.py` | — | `GET /ready` |
| `auth.py` (`oauth_router`, `api_router`) | `/oauth`, `/api` | `/oauth/keycloak/callback`, `/oauth/keycloak/offline/callback`, `/oauth/github/callback`, `POST /api/authenticate`, `POST /api/accept_tos`, `POST /api/logout`, `GET /api/refresh-tokens` |
| `user.py` | `/api/user` | `installations`, `repositories`, `info`, `search/repositories`, `suggested-tasks`, `repository/branches`, `search/branches`, ... |
| `billing.py` | `/api/billing` | `credits`, `subscription-access`, `has-payment-method`, `create-customer-setup-session`, `create-checkout-session`, `subscription-checkout-session`, `success`, `cancel`, `stripe-webhook` |
| `api_keys.py` | `/api/keys` | create/list/delete API keys; `GET /llm/byor`, `POST /llm/byor/refresh` (LiteLLM keys for the user's own runtime) |
| `email.py` | `/api/email` | `POST ''`, `PUT /verify`, `GET /verified` |
| `feedback.py` | `/feedback` | `POST /conversation`, `GET /conversation/{id}/batch` |
| `event_webhook.py` | `/event-webhook` | `POST /batch`, `POST`/`DELETE /{path}` |
| `integration/github.py` | `/integration` | `POST /github/events` (HMAC `x-hub-signature-256` with `GITHUB_APP_WEBHOOK_SECRET`; `GITHUB_WEBHOOKS_ENABLED`) |
| `integration/gitlab.py` | `/integration` | `POST /gitlab/events` |
| `integration/slack.py` | `/slack` | `install`, `install-callback`, `keycloak-callback`, `POST /on-event`, `POST /on-form-interaction` |
| `integration/jira.py`, `jira_dc.py`, `linear.py` | `/integration/jira`, `/integration/jira-dc`, `/integration/linear` | `POST /events`, `workspaces`, `workspaces/link`, `workspaces/unlink`, `callback`, ... |
| `github_proxy.py` | `/github-proxy` | OAuth proxy for feature-branch environments; only when `GITHUB_PROXY_ENDPOINTS` is set |
| `debugging.py` | `/debugging` | `pool-stats`, `test-db`, `a-test-db`, `lock-main-runloop`; only when `ADD_DEBUGGING_ROUTES` is enabled |

### Billing and LLM budget

Credits are not stored locally. `calculate_credits` computes `max(max_budget - spend, 0)` from the LiteLLM `/user/info` response (`LITE_LLM_API_URL`, `LITE_LLM_API_KEY`). Stripe (`STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET`, `integrations/stripe_service.py`) handles top-ups and the subscription defined in `SUBSCRIPTION_PRICE_DATA`. Results are recorded in `billing_sessions`, `stripe_customers` and `subscription_access`. On first load, `SaasSettingsStore.update_settings_with_litellm_default` creates the LiteLLM user (`/user/new`) with `DEFAULT_INITIAL_BUDGET` and the default model from `get_default_litellm_model()`.

## Integrations (`enterprise/integrations/`)

Every integration follows the `Manager` ABC in `integrations/manager.py` (`receive_message`, `send_message`, `is_job_requested`, `start_job`), exchanging `integrations.models.Message` objects tagged with a `SourceType` (`github`, `gitlab`, `openhands`, `slack`, `jira`, `jira_dc`, `linear`).

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant R as "POST /integration/github/events"
    participant M as GithubManager
    participant V as "GithubFactory / GithubIssue view"
    participant CS as "Conversation (OSS services)"
    participant CB as GithubCallbackProcessor
    GH->>R: webhook (signed)
    R->>M: receive_message(Message(source=GITHUB))
    M->>M: data_collector.process_payload()
    M->>M: is_job_requested() (label / @mention / write access)
    M->>V: create_github_view_from_payload()
    M->>GH: add "eyes" reaction (installation token)
    M->>CS: start_job() → create_new_conversation()
    M->>CB: register_callback_processor(conversation_id, ...)
    Note over CS,CB: Later, on AgentStateChangedObservation
    CS->>CB: invoke_conversation_callbacks()
    CB->>GH: send summary comment (send_message)
```

| Package | Key classes |
|---|---|
| `integrations/github` | `GithubManager`, `GithubFactory`, views `GithubIssue`, `GithubIssueComment`, `GithubPRComment`, `GithubInlinePRComment`, `GithubFailingAction`, `GitHubDataCollector`, `SaaSGitHubService` |
| `integrations/gitlab` | `GitlabManager`, `SaaSGitLabService` (also used by `schedule_gitlab_repo_sync` and `sync/install_gitlab_webhooks.py`) |
| `integrations/bitbucket` | `SaaSBitBucketService` |
| `integrations/slack` | `SlackManager` (repository inference and selection form, `SlackViewInterface`) |
| `integrations/jira`, `jira_dc`, `linear` | `JiraManager`, `JiraDcManager`, `LinearManager` (webhook validation, `JobContext` parsing, workspace linking) |
| `integrations/solvability` | Issue solvability classifier (`models/classifier.py`, `featurizer.py`, `data/default-classifier.json`) used by `github/github_solvability.py` |

Webhook routes deduplicate deliveries in Redis. Slack uses `SET slack_msg:{client_msg_id} NX EX 60`, GitLab also uses a 60 s `SET NX` key, and Jira uses `jira:{signature}` with a 300 s TTL. The actual work runs in FastAPI `BackgroundTasks`.

### Conversation callbacks

`storage/conversation_callback.py` defines the `ConversationCallbackProcessor` ABC (a Pydantic model with `async __call__(callback, observation)`) and the `conversation_callbacks` table. The table stores `processor_type` (fully-qualified class name) and `processor_json`; `get_processor()` rebuilds the processor with `get_impl`. `register_callback_processor()` adds a row. `invoke_conversation_callbacks()` runs every `ACTIVE` callback and marks a failing one `ERROR`. Implementations live in `server/conversation_callback_processor/` (GitHub, GitLab, Jira, Jira DC, Linear, Slack). For example, `GithubCallbackProcessor` posts the agent summary when the state becomes `AWAITING_USER_INPUT` or a final state.

## Storage (`enterprise/storage/`)

`storage/database.py` creates a synchronous `engine`/`session_maker` (pg8000, pooled by `DB_POOL_SIZE`/`DB_MAX_OVERFLOW`) and an async `a_engine`/`a_session_maker` (asyncpg, `NullPool`). When `GCP_DB_INSTANCE` is set, both connect through the Cloud SQL `Connector`; otherwise they use `DB_HOST`/`DB_PORT`/`DB_USER`/`DB_PASS`/`DB_NAME`. All models extend `storage.base.Base`. `storage/redis.py` builds a Redis client from `REDIS_HOST`/`REDIS_PORT`/`REDIS_PASSWORD`/`REDIS_DB`.

| Store | Table(s) | Notes |
|---|---|---|
| `SaasSettingsStore` | `user_settings` | Keyed by `keycloak_user_id`. Encrypts `llm_api_key`, `llm_api_key_for_byor`, `search_api_key` with Fernet (key derived from `jwt_secret`). On load, a `user_version` different from `CURRENT_USER_SETTINGS_VERSION` triggers `create_default_settings` (migration plus LiteLLM provisioning). |
| `SaasSecretsStore` | `user_secrets` | Encrypted custom secrets |
| `SaasConversationStore` | `conversation_metadata` (`StoredConversationMetadata`) | Per-user conversation metadata, search, cost and token totals |
| `ApiKeyStore` | `api_keys` | API keys and the per-user `MCP_API_KEY` |
| `AuthTokenStore`, `OfflineTokenStore` | `auth_tokens`, `offline_tokens` | Encrypted IdP and Keycloak offline tokens |
| Integration stores | `slack_*`, `jira_*`, `jira_dc_*`, `linear_*`, `gitlab_webhook`, `github_app_installations`, `repos`, `user-repos` | Per-integration users, workspaces, conversations |
| Others | `feedback`, `conversation_feedback`, `billing_sessions`, `stripe_customers`, `subscription_access`, `experiment_assignments`, `openhands_prs`, `proactive_conversation_table`, `conversation_work`, `maintenance_tasks`, `conversation_callbacks`, `settings` (legacy) | |

OSS storage abstractions are described in [Storage](11-Storage.md).

### Migrations

Alembic is configured by `enterprise/alembic.ini` (`script_location = migrations`). `migrations/env.py` uses `storage.base.Base.metadata` and the same DB env vars, including the Cloud SQL path. `migrations/versions/` holds 74 numbered revisions, from `001_create_feedback_table.py` to `074_create_subscription_access_table.py`.

## Maintenance tasks, sync jobs and experiments

- **Maintenance tasks.** `run_maintenance_tasks.py` first marks `WORKING` tasks older than one hour as `ERROR`. It then processes `PENDING` rows of `maintenance_tasks` oldest-first. Each task's `MaintenanceTaskProcessor` (stored like callback processors) returns an `info` dict, and the task's `delay` is honored between tasks. `UserVersionUpgradeProcessor` upgrades at most 100 users per task to `CURRENT_USER_SETTINGS_VERSION`.
- **Sync jobs (`enterprise/sync/`).** Standalone scripts: `resend_keycloak.py` (Keycloak users → Resend audience; see `sync/README.md`), `common_room_sync.py`, `enrich_user_interaction_data.py`, `install_gitlab_webhooks.py`, `clean_proactive_convo_table.py`.
- **Experiments (`enterprise/experiments/`).** `SaaSExperimentManager` does nothing unless `ENABLE_EXPERIMENT_MANAGER=true`. When enabled:
  - `run_conversation_variant_test` applies `handle_claude4_vs_gpt5_experiment` and `handle_condenser_max_step_experiment`.
  - `run_config_variant_test` applies the system-prompt experiment.

  Variants come from PostHog (`POSTHOG_CLIENT_KEY`, `POSTHOG_HOST`) and are toggled by `EXPERIMENT_LITELLM_DEFAULT_MODEL_EXPERIMENT`, `EXPERIMENT_SYSTEM_PROMPT_EXPERIMENT`, `EXPERIMENT_CLAUDE4_VS_GPT5`, `EXPERIMENT_CONDENSER_MAX_STEP`. Implementations are in `experiments/experiment_versions/_00N_*.py`. The nested manager forwards the chosen `system_prompt_filename` to the nested server via `/exp-config`.

## Observability

- `SaaSMonitoringListener` implements the OSS `MonitoringListener`. It feeds the Prometheus counters `saas_agent_status_errors` and `saas_create_conversation` and the histogram `saas_agent_session_start{success}`.
- `server/metrics.py` sets the gauge `saas_running_agent_loops{session_id}` from `ClusteredConversationManager.get_running_agent_loops_locally()` on every scrape of `/internal/metrics/`.
- `server/logger.py` provides the enterprise logger.

## Configuration reference (selected)

| Env var | Read in | Effect |
|---|---|---|
| `OPENHANDS_CONFIG_CLS` | `server/config.py`, OSS loader | Must name the server config class (`verify_config` fails if empty) |
| `CONVERSATION_MANAGER_CLASS` | `server/config.py` | Conversation manager implementation |
| `WEB_HOST`, `PERMITTED_CORS_ORIGINS` | `server/constants.py` | Public host (default `app.all-hands.dev`); CORS origins (default `https://{WEB_HOST}`); staging/feature/local detection |
| `FRONTEND_DIRECTORY` | `saas_server.py` | SPA build directory |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_DB` | `openhands/server/shared.py`, `storage/redis.py` | Socket.IO Redis manager, rate limits, dedup |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_NAME`, `DB_POOL_SIZE`, `DB_MAX_OVERFLOW`, `GCP_DB_INSTANCE`, `GCP_PROJECT`, `GCP_REGION` | `storage/database.py`, `migrations/env.py` | PostgreSQL connection |
| `KEYCLOAK_SERVER_URL`, `KEYCLOAK_SERVER_URL_EXT`, `AUTH_WEB_HOST`, `KEYCLOAK_REALM_NAME`, `KEYCLOAK_PROVIDER_NAME`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET`, `KEYCLOAK_ADMIN_PASSWORD` | `server/auth/constants.py` | Keycloak |
| `GITHUB_APP_CLIENT_ID`, `GITHUB_APP_CLIENT_SECRET`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_APP_WEBHOOK_SECRET`, `GITHUB_WEBHOOKS_ENABLED` | auth constants, `integration/github.py` | GitHub App |
| `GITLAB_APP_CLIENT_ID/SECRET`, `BITBUCKET_APP_CLIENT_ID/SECRET`, `ENABLE_ENTERPRISE_SSO` | auth constants | Login providers |
| `ENABLE_JIRA`, `ENABLE_JIRA_DC`, `ENABLE_LINEAR`, `JIRA_*`, `JIRA_DC_*`, `LINEAR_*` | auth constants | Issue-tracker integrations |
| `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `SLACK_SIGNING_SECRET`, `SLACK_WEBHOOKS_ENABLED` | `server/constants.py` | Slack |
| `LITE_LLM_API_URL`, `LITE_LLM_API_KEY`, `LITE_LLM_TEAM_ID`, `LITELLM_DEFAULT_MODEL`, `DEFAULT_INITIAL_BUDGET`, `LOCAL_DEPLOYMENT` | `server/constants.py`, `saas_settings_store.py` | LLM proxy and budgets |
| `STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET`, `REQUIRE_PAYMENT`, `ENABLE_BILLING` | `server/constants.py`, `server/config.py` | Billing |
| `RUNTIME_URL_PATTERN` | `saas_nested_conversation_manager.py` | Nested runtime URL template |
| `ENABLE_MCP_SEARCH_ENGINE`, `TAVILY_API_KEY` | `routes/mcp_patch.py` | Tavily MCP proxy |
| `POSTHOG_CLIENT_KEY`, `POSTHOG_HOST`, `ENABLE_EXPERIMENT_MANAGER`, `EXPERIMENT_*` | `server/config.py`, `experiments/constants.py` | Analytics and experiments |
| `DISABLE_WAITLIST`, `GITHUB_USER_LIST_FILE`, `GITHUB_USERS_SHEET_ID` | `server/auth/github_utils.py` | Waitlist |
| `MAINTENANCE_START_TIME`, `HIDE_LLM_SETTINGS`, `AUTH_URL` | `server/config.py` | Frontend config flags |

## Extension points

- **Swap OSS implementations** through the class-path settings in the override table above.
- **New integration:** implement `integrations.manager.Manager`, add a router under `server/routes/integration/`, include it in `saas_server.py`, and persist users/workspaces with a new `storage/*` model plus an Alembic revision.
- **React to conversation state:** subclass `ConversationCallbackProcessor` and register it with `register_callback_processor(conversation_id, processor)`.
- **One-off batch jobs:** subclass `MaintenanceTaskProcessor` and insert a `maintenance_tasks` row; `run_maintenance_tasks.py` picks it up.
- **Rate limits:** `create_redis_rate_limiter("N/second; M/minute").hit(namespace, key)`.
- **Experiments:** add a handler in `experiments/experiment_versions/` and call it from `SaaSExperimentManager`.

## Key source files

| Path | Purpose |
|---|---|
| `enterprise/saas_server.py` | ASGI entry point; wires routers, middleware, metrics, SPA |
| `enterprise/server/config.py` | `SaaSServerConfig` (OSS overrides, frontend config) |
| `enterprise/server/constants.py` | Hosts, LiteLLM, Stripe, Slack constants; default model selection |
| `enterprise/server/clustered_conversation_manager.py` | Redis-coordinated in-process agent loops |
| `enterprise/server/saas_nested_conversation_manager.py` | Agent loops in remote nested runtimes |
| `enterprise/server/legacy_conversation_manager.py` | Migration router between the two managers |
| `enterprise/server/auth/saas_user_auth.py`, `token_manager.py` | Keycloak-based user auth and token storage |
| `enterprise/server/middleware.py` | `SetAuthCookieMiddleware` (cookie refresh, TOS, email verification) |
| `enterprise/server/rate_limit.py` | Redis fixed-window rate limiter |
| `enterprise/server/mcp/mcp_config.py`, `server/routes/mcp_patch.py` | SaaS MCP config; Tavily proxy |
| `enterprise/server/routes/event_webhook.py` | File-store webhook from nested runtimes |
| `enterprise/server/utils/conversation_callback_utils.py` | Event processing and callback invocation |
| `enterprise/integrations/` | GitHub, GitLab, Bitbucket, Slack, Jira, Jira DC, Linear managers; Stripe; solvability |
| `enterprise/storage/` | SQLAlchemy models and SaaS stores |
| `enterprise/migrations/`, `enterprise/alembic.ini` | Alembic schema migrations |
| `enterprise/run_maintenance_tasks.py` | Maintenance task runner |
| `enterprise/experiments/` | PostHog-driven experiments |
| `enterprise/sync/` | Periodic sync scripts |
| `enterprise/Dockerfile`, `enterprise/Makefile` | Image build and local run |
