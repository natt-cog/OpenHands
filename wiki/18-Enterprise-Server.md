18-Enterprise Server

# Enterprise Server

`enterprise/` holds the server behind OpenHands Cloud (SaaS). It does not fork the open-source server. It imports the OSS FastAPI app and Socket.IO server, adds its own routes and middleware, and replaces OSS components through the dynamic-import extension points described in [Extension Points](20-Extension-Points.md). The result is a multi-tenant, clustered deployment with Keycloak authentication, PostgreSQL storage, Redis coordination, remote runtimes with nested agent servers, billing, and integrations with GitHub, GitLab, Bitbucket, Jira, Jira DC, Linear and Slack.

> **License:** `enterprise/LICENSE` is the **PolyForm Free Trial License 1.0.0**, not MIT. `enterprise/README.md` says use is limited to 30 days per calendar year without a commercial license. The rest of the repository is MIT.

Related pages: [Server](11-Server.md), [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md), [Authentication and User Context](11.3-Authentication-and-User-Context.md), [Storage](12-Storage.md), [Git Provider Integrations](13-Git-Provider-Integrations.md).

## Layout

| Path | Contents |
|------|----------|
| `enterprise/saas_server.py` | ASGI entry point (`app`): extends `openhands.server.app.app` |
| `enterprise/server/config.py` | `SaaSServerConfig(ServerConfig)`, webhook signature helpers |
| `enterprise/server/clustered_conversation_manager.py` | `ClusteredConversationManager`: in-process agent loops coordinated through Redis |
| `enterprise/server/saas_nested_conversation_manager.py` | `SaasNestedConversationManager`: agent loops run inside remote runtime containers |
| `enterprise/server/legacy_conversation_manager.py` | `LegacyConversationManager`: sends each conversation to the nested or the clustered manager during migration |
| `enterprise/server/auth/` | `SaasUserAuth`, `TokenManager` (Keycloak and IdP tokens), `keycloak_manager.py`, `constants.py`, `gitlab_sync.py`, `auth_error.py` |
| `enterprise/server/middleware.py` | `SetAuthCookieMiddleware` (cookie refresh, TOS check) |
| `enterprise/server/rate_limit.py` | Redis fixed-window `RateLimiter`, `create_redis_rate_limiter`, `setup_rate_limit_handler` |
| `enterprise/server/routes/` | SaaS routers: auth, user, billing, api_keys, email, feedback, event_webhook, github_proxy, debugging, readiness, mcp_patch, `integration/*` |
| `enterprise/server/conversation_callback_processor/` | Callback processors that post results back to GitHub, GitLab, Jira, Jira DC, Linear and Slack |
| `enterprise/server/maintenance_task_processor/` | `user_version_upgrade_processor.py` |
| `enterprise/server/saas_monitoring_listener.py` | `SaaSMonitoringListener` (Prometheus metrics) |
| `enterprise/server/mcp/mcp_config.py` | `SaaSOpenHandsMCPConfig` |
| `enterprise/storage/` | SQLAlchemy models and stores (`database.py`, `base.py`, `saas_*_store.py`, ...) |
| `enterprise/migrations/` | Alembic environment and 74 numbered versions (`001_create_feedback_table.py` ... `074_create_subscription_access_table.py`) |
| `enterprise/integrations/` | Per-platform managers, views and services, Stripe, solvability classifier |
| `enterprise/experiments/` | `SaaSExperimentManager` plus experiment versions, driven by PostHog flags |
| `enterprise/sync/` | Batch and cron scripts |
| `enterprise/run_maintenance_tasks.py` | Maintenance task runner |
| `enterprise/Dockerfile`, `Makefile`, `pyproject.toml`, `alembic.ini` | Build and run configuration |
| `enterprise/tests/unit/` | Unit tests for the enterprise code |

## How it extends the OSS server

```mermaid
flowchart TD
    subgraph OSS["openhands/server"]
        APP["app.py FastAPI app"]
        SIO["listen_socket.sio"]
        SC["ServerConfig"]
        CM["ConversationManager"]
        UA["UserAuth"]
        ST["SettingsStore / SecretsStore / ConversationStore"]
        ML["MonitoringListener"]
        EM["ExperimentManager"]
        CV["ConversationValidator"]
        GS["GitHubService / GitLabService / BitBucketService"]
    end
    subgraph ENT["enterprise"]
        SAAS["saas_server.py"]
        SSC["SaaSServerConfig"]
        CCM["ClusteredConversationManager"]
        NCM["SaasNestedConversationManager"]
        SUA["SaasUserAuth"]
        SST["SaasSettingsStore / SaasSecretsStore / SaasConversationStore"]
        SML["SaaSMonitoringListener"]
        SEM["SaaSExperimentManager"]
        SCV["SaasConversationValidator"]
        SGS["SaaSGitHubService / SaaSGitLabService / SaaSBitBucketService"]
    end
    SAAS -->|"include_router, middleware"| APP
    SAAS -->|"wraps"| SIO
    SC -.->|"OPENHANDS_CONFIG_CLS"| SSC
    CM -.->|"conversation_manager_class"| CCM
    CM -.-> NCM
    UA -.->|"user_auth_class"| SUA
    ST -.->|"*_store_class"| SST
    ML -.->|"monitoring_listener_class"| SML
    EM -.->|"OPENHANDS_EXPERIMENT_MANAGER_CLS"| SEM
    CV -.->|"OPENHANDS_CONVERSATION_VALIDATOR_CLS"| SCV
    GS -.->|"OPENHANDS_*_SERVICE_CLS"| SGS
```

There are two mechanisms, as `enterprise/README.md` explains:

1. **Stacking.** `saas_server.py` imports `openhands.server.app.app` as `base_app` and `openhands.server.listen_socket.sio`. It adds routers and middleware to `base_app`, so both OSS and enterprise middleware run.
2. **Overriding.** OSS loads implementations by class path with `openhands.utils.import_utils.get_impl`. The server reads `OPENHANDS_CONFIG_CLS` (see `openhands/server/config/server_config.py`, `load_server_config`) and gets `SaaSServerConfig`, which then names the other implementations:

| `SaaSServerConfig` field | Value |
|--------------------------|-------|
| `app_mode` | `AppMode.SAAS` |
| `settings_store_class` | `storage.saas_settings_store.SaasSettingsStore` |
| `secret_store_class` | `storage.saas_secrets_store.SaasSecretsStore` |
| `conversation_store_class` | `storage.saas_conversation_store.SaasConversationStore` |
| `conversation_manager_class` | env `CONVERSATION_MANAGER_CLASS`, default `server.clustered_conversation_manager.ClusteredConversationManager` |
| `monitoring_listener_class` | `server.saas_monitoring_listener.SaaSMonitoringListener` |
| `user_auth_class` | `server.auth.saas_user_auth.SaasUserAuth` |
| `posthog_client_key`, `github_client_id`, `enable_billing`, `hide_llm_settings`, `auth_url`, `maintenance_start_time`, `enable_jira`, `enable_jira_dc`, `enable_linear` | From environment variables |

Other overrides use their own environment variables: `OPENHANDS_EXPERIMENT_MANAGER_CLS` (`experiments.experiment_manager.SaaSExperimentManager`), `OPENHANDS_CONVERSATION_VALIDATOR_CLS` (`storage.saas_conversation_validator.SaasConversationValidator`), and `OPENHANDS_GITHUB_SERVICE_CLS` / `OPENHANDS_GITLAB_SERVICE_CLS` / `OPENHANDS_BITBUCKET_SERVICE_CLS` (`integrations.github.github_service.SaaSGitHubService`, `integrations.gitlab.gitlab_service.SaaSGitLabService`, `integrations.bitbucket.bitbucket_service.SaaSBitBucketService`). These variables are set by the deployment and are not defined inside this repository. The SaaS services get tokens from `TokenManager` and refresh them, instead of reading a personal access token from settings.

`SaaSServerConfig.__init__` fetches the GitHub App slug (`_get_app_slug`, with an RS256 app JWT against `https://api.github.com/app`). `verify_config()` requires `config_cls` and the PostHog key. `get_config()` adds `APP_SLUG`, `GITHUB_CLIENT_ID`, `FEATURE_FLAGS` (`ENABLE_BILLING`, `HIDE_LLM_SETTINGS`, `ENABLE_JIRA`, `ENABLE_JIRA_DC`, `ENABLE_LINEAR`), `PROVIDERS_CONFIGURED`, `MAINTENANCE` and `AUTH_URL` to the payload of `/api/options/config` that the [Frontend](16-Frontend.md) reads.

## `saas_server.py`

1. Runs `load_dotenv()`, then `patch_mcp_server()` (`server/routes/mcp_patch.py` mounts a Tavily search proxy into the OSS `mcp_server` with `fastmcp`).
2. Adds `GET /saas` (returns `{'saas': True}`) and mounts the Prometheus app `metrics_app()` at `/internal/metrics`.
3. Includes routers: `readiness_router`, `api_router` and `oauth_router` (auth), `saas_user_router` (`/api/user`), `billing_router` (`/api/billing`), the GitHub integration (`/integration/github/events`, only if `GITHUB_APP_CLIENT_ID` is set), the GitLab integration (if `GITLAB_APP_CLIENT_ID` is set), `api_keys_router` (`/api/keys`), GitHub proxy routes, debugging routes, `slack_router` (`/slack`), Jira, Jira DC and Linear (`/integration/...`, controlled by `ENABLE_JIRA`, `ENABLE_JIRA_DC`, `ENABLE_LINEAR`), `email_router` (`/api/email`), `feedback_router` (`/feedback`) and `event_webhook_router` (`/event-webhook`).
4. Adds `CORSMiddleware` (`PERMITTED_CORS_ORIGINS`), `CacheControlMiddleware` and `SetAuthCookieMiddleware`. It then mounts `SPAStaticFiles` from `FRONTEND_DIRECTORY` (default `./frontend/build`) and calls `setup_rate_limit_handler`.
5. Maps `NoCredentialsError` and `ExpiredError` to 401 responses.
6. Exports `app = socketio.ASGIApp(sio, other_asgi_app=base_app)`. The `Dockerfile` runs `uvicorn saas_server:app --port 3000` on top of the `ghcr.io/all-hands-ai/openhands` image.

## Authentication

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as saas_server
    participant KC as Keycloak
    participant IdP as GitHub/GitLab/Bitbucket
    B->>KC: login (AUTH_URL)
    KC->>IdP: OAuth
    KC-->>S: /oauth/keycloak/callback?code
    S->>KC: TokenManager.get_keycloak_tokens
    S->>S: store IdP tokens and offline token
    S-->>B: set keycloak_auth cookie (JWT signed with jwt_secret)
    B->>S: API request with cookie
    S->>S: SaasUserAuth.get_instance (bearer key, else cookie)
    S->>S: rate_limiter.hit('auth_uid', user_id)
    S-->>B: response (SetAuthCookieMiddleware refreshes cookie if needed)
```

- `SaasUserAuth` (`server/auth/saas_user_auth.py`) implements the OSS `UserAuth` interface (see [Authentication and User Context](11.3-Authentication-and-User-Context.md)). It holds `user_id` (the Keycloak `sub`), `email`, `email_verified`, `access_token`, `refresh_token`, `provider_tokens`, `accepted_tos` and `auth_type`.
- `get_instance(request)` first tries `saas_user_auth_from_bearer`: it reads an API key from `Authorization: Bearer` or `X-Session-API-Key`, validates it with `ApiKeyStore`, and loads the user's offline token. If that fails it tries `saas_user_auth_from_cookie`: it decodes the `keycloak_auth` cookie with `jwt_secret`, and reads `sub` and `email` from the Keycloak access token without verifying it again. If neither works it raises `NoCredentialsError`. Each user is rate limited once per request with `create_redis_rate_limiter('10/second; 100/minute')`.
- `get_provider_tokens()` gets IdP tokens (GitHub, GitLab, Bitbucket) through `TokenManager`, which also refreshes expired tokens (`_refresh_github_token`, `_refresh_gitlab_token`, `_refresh_bitbucket_token`), stores GitHub App installation tokens (`store_org_token`/`load_org_token`), and handles offline tokens (`store_offline_token`, `load_offline_token`). Tokens are encrypted with `encrypt_payload`/`decrypt_payload`.
- `SetAuthCookieMiddleware` rewrites the cookie when `SaasUserAuth` refreshed tokens during the request, deletes invalid cookies, and enforces terms-of-service acceptance (`_check_tos`, the `/api/accept_tos` route).
- Auth routes in `server/routes/auth.py`: `/oauth/keycloak/callback`, `/oauth/keycloak/offline/callback`, `/oauth/github/callback`, `/api/authenticate`, `/api/accept_tos`, `/api/logout`, `/api/refresh-tokens`.

## Conversation managers

All three implement the OSS `ConversationManager` interface (`openhands/server/conversation_manager/conversation_manager.py`, see [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md)). The choice is made with `CONVERSATION_MANAGER_CLASS`.

### `ClusteredConversationManager`

This class extends `StandaloneConversationManager`, so agent loops still run inside the API server process. It adds coordination across server replicas:

- Redis keys `ohcnv:{user_id}:{conversation_id}` (conversation is active) and `ohcnct:{user_id}:{conversation_id}:{connection_id}` (socket connection). The Redis client comes from the Socket.IO manager (`sio.manager.redis`).
- A pub/sub channel `session_msg` with `message_type` values `event`, `close_session`, `session_closing`, `llm_completion` and `llm_completion_response`. This lets a server forward socket events, close requests and LLM completion requests to the server that owns the session.
- Background tasks: `_update_state_in_redis_task` (refresh keys), `_disconnect_from_stopped`, `_close_disconnected`, `_cleanup_stale`.
- `max_concurrent_conversations` is increased by 1, because a conversation is marked as started before the limit check (this avoids races).
- `_start_agent_loop` subscribes a `conversation_callbacks` listener (`EventStreamSubscriber.SERVER`). It calls `invoke_conversation_callbacks` on each `AgentStateChangedObservation`, which is how integration results are posted back.

### `SaasNestedConversationManager`

Here each conversation runs a complete OpenHands server inside its own remote runtime container. The SaaS app manages and proxies these nested servers.

```mermaid
sequenceDiagram
    participant API as SaaS server
    participant R as Redis
    participant RR as Remote runtime API
    participant N as Nested OpenHands server (in sandbox)
    API->>R: set ohcnv:user:sid (starting)
    API->>RR: RemoteRuntime.connect (env vars: StandaloneConversationManager, RUNTIME=local, ...)
    API->>N: POST /api/conversations/{sid}/exp-config
    API->>N: POST /api/settings
    API->>N: POST /api/add-git-providers
    API->>N: POST /api/secrets (custom secrets)
    API->>N: POST /api/conversations (init)
    API->>N: GET /api/conversations/{sid}/events (wait until ready)
    N-->>API: file store writes via /event-webhook (WEBHOOK_PUSH)
    API->>API: process_event -> callbacks
```

- `maybe_start_agent_loop` returns an `AgentLoopInfo` with `url = RUNTIME_URL_PATTERN + /api/conversations/{id}` and the runtime's `session_api_key`. The frontend talks to the nested server directly with that URL and key (see [Frontend](16-Frontend.md)).
- `_create_runtime` copies `OpenHandsConfig` and sets `sandbox.runtime_startup_env_vars` so the nested server runs `StandaloneConversationManager` with `RUNTIME=local`, `SERVE_FRONTEND=0`, `ALLOW_SET_CONVERSATION_ID=1`, `FILE_STORE_PATH=/workspace/.openhands/file_store`, `WORKSPACE_BASE=/workspace/project`, ports 60000 and 60001, and `FILE_STORE_WEB_HOOK_URL` (with batching) pointing back to the SaaS app. It then creates a `RemoteRuntime` (see [Runtime Implementations](8.3-Runtime-Implementations.md)).
- Events come back through `EventRetrieval`. `WEBHOOK_PUSH` is the default: the nested server's webhook file store calls `/event-webhook/batch` or `/event-webhook/{path}`, which writes to the shared file store and runs `process_event`. `POLLING` is used when `WEB_HOST` contains `localhost` (`_poll_events` every 10 s).
- `ensure_num_conversations_below_limit` enforces per-user concurrency. `_setup_experiment_config` applies `SaaSExperimentManager` variants.

### `LegacyConversationManager`

This is a migration shim. It holds a `SaasNestedConversationManager` and a `ClusteredConversationManager`. `should_start_in_legacy_mode` checks whether the existing runtime's command contains `openhands.server` (`is_legacy_runtime`), caches the answer, and sends each call to the matching manager.

## Storage

`storage/database.py` creates a SQLAlchemy engine for PostgreSQL with `pg8000`. It uses the Google Cloud SQL `Connector` when `GCP_DB_INSTANCE` is set, and `DB_HOST`/`DB_PORT`/`DB_USER`/`DB_PASS`/`DB_NAME` otherwise. Pool size comes from `DB_POOL_SIZE` and `DB_MAX_OVERFLOW`. It provides `session_maker` and an async engine (`asyncpg`). All models share `storage/base.py` `Base`. `storage/redis.py` reads `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` and `REDIS_DB`.

| Table | Model file |
|-------|-----------|
| `user_settings`, `settings` | `user_settings.py`, `stored_settings.py` |
| `user_secrets` | `stored_user_secrets.py` |
| `conversation_metadata` | `stored_conversation_metadata.py` |
| `conversation_callbacks` | `conversation_callback.py` |
| `conversation_work` | `conversation_work.py` |
| `api_keys` | `api_key.py` |
| `auth_tokens`, `offline_tokens` | `auth_tokens.py`, `stored_offline_token.py` |
| `billing_sessions`, `stripe_customers`, `subscription_access` | billing |
| `feedback`, `conversation_feedback` | `feedback.py` |
| `github_app_installations`, `gitlab_webhook` | provider installations |
| `repos`, `user-repos` | `stored_repository.py`, `user_repo_map.py` |
| `openhands_prs` | `openhands_pr.py` (PR tracking and enrichment) |
| `jira_*`, `jira_dc_*`, `linear_*`, `slack_*` | integration users, workspaces/teams, conversations |
| `experiment_assignments` | `experiment_assignment.py` |
| `maintenance_tasks` | `maintenance_task.py` |
| `proactive_conversation_table` | `proactive_convos.py` |

Store classes that implement OSS interfaces (see [Storage](12-Storage.md)):

| Store | OSS base | Notes |
|-------|----------|-------|
| `SaasSettingsStore` | `SettingsStore` | Fernet-encrypts sensitive fields. Migrates legacy DB and file-store settings. Creates default settings and a LiteLLM user/key (`_create_user_in_lite_llm`, `update_settings_with_litellm_default`) |
| `SaasSecretsStore` | `SecretsStore` | Encrypted custom secrets in `user_secrets` |
| `SaasConversationStore` | `ConversationStore` | `conversation_metadata` rows, filtered by user |
| `SaasConversationValidator` | `ConversationValidator` | Validates API keys and conversation ownership for socket connections |
| `ApiKeyStore`, `OfflineTokenStore`, `AuthTokenStore`, `GitlabWebhookStore`, `JiraIntegrationStore`, `SlackTeamStore`, `ProactiveConversationStore`, ... | none | Enterprise-only stores |

Migrations: `alembic.ini` (`script_location = migrations`). `migrations/env.py` uses `target_metadata = Base.metadata` and the same Cloud SQL or host connection logic. Versions are numbered sequentially (`001` to `074`).

## Integrations

Every chat or issue-tracker integration follows the same pattern:

```mermaid
flowchart LR
    W["Webhook route /integration/... or /slack"] --> M["XManager.receive_message(Message)"]
    M --> J{"is_job_requested?"}
    J -->|yes| V["XView (job context)"]
    V --> S["start_job: create conversation"]
    S --> CB["ConversationCallback row (processor_json)"]
    CB --> P["XCallbackProcessor on AgentStateChanged"]
    P --> R["reply on platform"]
```

- `integrations/manager.py` defines `Manager` (abstract): `receive_message`, `send_message`, `is_job_requested`, `start_job`, `create_outgoing_message`. `integrations/models.py` defines `SourceType`, `Message`, `JobContext` and `GithubResolverJob`.
- **GitHub** (`integrations/github/`): `GithubManager` receives App webhooks (HMAC-checked by `verify_github_signature` with `GITHUB_APP_WEBHOOK_SECRET`). It checks write access, adds a reaction, and builds a view with `GithubFactory` (`GithubIssue` for labeled issues, `GithubIssueComment`, `GithubPRComment`, `GithubInlinePRComment`, plus `GithubFailingAction` for CI failure suggestions). `start_job` gets the user's IdP token, initializes the conversation, optionally runs `summarize_issue_solvability` (`github_solvability.py`), creates the conversation, and registers a `GithubCallbackProcessor`. `GitHubDataCollector` (`data_collector.py`) records interactions and PRs. This is the hosted counterpart of the CLI [Issue Resolver](14-Issue-Resolver.md).
- **GitLab** (`integrations/gitlab/`): `GitlabManager`, `gitlab_view.py`, `SaaSGitLabService`. Webhooks are installed by `sync/install_gitlab_webhooks.py`.
- **Bitbucket**: `SaaSBitBucketService`.
- **Jira / Jira DC / Linear** (`integrations/jira`, `jira_dc`, `linear`): `JiraManager`, `JiraDcManager` and `LinearManager` with `validate_request`, `parse_webhook` (returns `JobContext`), repository selection comments and workspace/user linking (routes under `/integration/jira`, `/integration/jira-dc`, `/integration/linear`).
- **Slack** (`integrations/slack/`): `SlackManager` infers the repository from the message or shows a repository selection form, then starts a job. Routes are under `/slack`.
- **Solvability** (`integrations/solvability/`): an ML classifier (`SolvabilityClassifier`, `featurizer.py`, `importance_strategy.py`, `report.py`, `summary.py`) that estimates whether an issue can be solved.
- **Stripe** (`integrations/stripe_service.py`: `find_or_create_customer`, `has_payment_method`) and `server/routes/billing.py`: credits read from LiteLLM user info (`calculate_credits`), checkout and subscription sessions, `success_callback`/`cancel_callback`, and `stripe_webhook`. Credits are added by upserting the LiteLLM user budget.

### Conversation callbacks

`storage/conversation_callback.py` defines the `ConversationCallback` table (`conversation_id`, `status` from `CallbackStatus` ACTIVE/COMPLETED/ERROR, `processor_type`, `processor_json`) and the abstract `ConversationCallbackProcessor` (a Pydantic model with `async __call__(callback, observation)`). `get_processor()` rebuilds the processor class with `get_impl`. `server/utils/conversation_callback_utils.py`:

- `process_event(user_id, conversation_id, subpath, content)` writes the event to the file store. For `AgentStateChangedObservation` it calls `invoke_conversation_callbacks` and, when the agent is not running, updates active working seconds.
- `invoke_conversation_callbacks` loads ACTIVE callbacks and runs each processor (for example `GithubCallbackProcessor` asks for a summary and posts it as a comment).

## Experiments

`experiments/experiment_manager.py` `SaaSExperimentManager` extends the OSS `ExperimentManager` (`openhands/experiments/experiment_manager.py`). `run_conversation_variant_test` applies `handle_claude4_vs_gpt5_experiment` and `handle_condenser_max_step_experiment`. `run_config_variant_test` applies config-level variants such as the system prompt experiment. Variants are chosen with PostHog feature flags (`experiments/constants.py`, `POSTHOG_CLIENT_KEY`) and stored in `experiment_assignments`. Everything is turned on by `ENABLE_EXPERIMENT_MANAGER=true`. Versions: `_001_litellm_default_model_experiment`, `_002_system_prompt_experiment`, `_003_llm_claude4_vs_gpt5_experiment`, `_004_condenser_max_step_experiment`.

## Maintenance tasks and sync jobs

- `run_maintenance_tasks.py`: marks WORKING tasks older than 1 hour as ERROR, then repeatedly takes the next PENDING `MaintenanceTask`, runs `task.get_processor()` (a `MaintenanceTaskProcessor`, e.g. `UserVersionUpgradeProcessor`), stores `info`, sets COMPLETED or ERROR, and honors `task.delay`.
- `sync/` scripts, intended for cron:
  - `common_room_sync.py`: per-user conversation counts sent to Common Room
  - `enrich_user_interaction_data.py`: processes unprocessed `openhands_prs` with `GitHubDataCollector.save_full_pr`
  - `install_gitlab_webhooks.py`: installs and validates GitLab webhooks
  - `resend_keycloak.py`: adds Keycloak users to a Resend audience
  - `clean_proactive_convo_table.py`: removes proactive conversation rows older than 30 minutes

## Other components

- `SaaSMonitoringListener` implements the OSS `MonitoringListener` hooks (`on_session_event`, `on_agent_session_start`, ...) with Prometheus metrics from `server/metrics.py`.
- `SaaSOpenHandsMCPConfig` overrides `create_default_mcp_server_config` for SaaS MCP servers (see [MCP Integration](9-MCP-Integration.md)).
- `server/routes/github_proxy.py` is an OAuth proxy that sits between Keycloak and GitHub. It is only for feature-branch environments and is enabled by `GITHUB_PROXY_ENDPOINTS`. It encodes the real redirect subdomain in the OAuth `state` parameter. `debugging.py` adds chaos and diagnostic routes (disabled in production). `readiness.py` adds health checks.

## Running

The `Makefile` has `build` (`poetry install` plus the OSS `make build`), `run` / `start-backend` (`uvicorn saas_server:app` with `FRONTEND_DIRECTORY` pointing to the OSS frontend build) and `lint` (pre-commit with `dev_config/python/.pre-commit-config.yaml`, `mypy.ini`, `ruff.toml`). Required services are PostgreSQL, Redis, Keycloak and a remote runtime API. Important environment variables: `OPENHANDS_CONFIG_CLS=server.config.SaaSServerConfig`, `CONVERSATION_MANAGER_CLASS`, `GITHUB_APP_CLIENT_ID`/`GITHUB_APP_PRIVATE_KEY`/`GITHUB_APP_WEBHOOK_SECRET`, `GITLAB_APP_CLIENT_ID`, `BITBUCKET_APP_CLIENT_ID`, `ENABLE_JIRA`/`ENABLE_JIRA_DC`/`ENABLE_LINEAR`, `ENABLE_BILLING`, `POSTHOG_CLIENT_KEY`, `RUNTIME_URL_PATTERN`, `WEB_HOST`, `DB_*`, `REDIS_*`.

Tests are in `enterprise/tests/unit/` (conversation managers, `SaasUserAuth`, stores, token manager, billing and Stripe, callback processors, integrations, solvability, maintenance tasks). See [Evaluation and Testing](19-Evaluation-and-Testing.md).
