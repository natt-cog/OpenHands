20-Enterprise Server
# Enterprise Server

Directory: `enterprise/`. License: Polyform Free Trial (source-available, **not** open source).

The enterprise server powers OpenHands Cloud (app.all-hands.dev). It builds on the OSS server in two ways: it adds new routes and middleware, and it overrides OSS implementations through the [18-Extension Points](18-Extension%20Points.md). It is a useful reference for how far those extension points can be taken.

## How it extends OSS

```mermaid
flowchart TB
    subgraph OSS["openhands.server"]
        BA["app.py base_app"]
        SIO["listen_socket.sio"]
        SC["ServerConfig"]
        CM["StandaloneConversationManager"]
        ST["File*Store"]
        UA["DefaultUserAuth"]
    end
    subgraph ENT["enterprise"]
        SS["saas_server.py"]
        SSC["SaaSServerConfig (OPENHANDS_CONFIG_CLS)"]
        CCM["ClusteredConversationManager (Redis)"]
        SNCM["SaasNestedConversationManager"]
        SST["SaasSettingsStore / SaasSecretsStore / SaasConversationStore (SQLAlchemy)"]
        SUA["SaasUserAuth (Keycloak, cookies, API keys)"]
        RT["routes: auth/oauth, billing, api_keys, user, email, feedback, readiness, event_webhook, github_proxy, integrations (slack, jira, jira_dc, linear, gitlab)"]
        INT["integrations/*: GitHub/GitLab/Slack/Jira/Linear managers, Stripe, solvability"]
    end
    SS -- "imports and extends" --> BA
    SS --> SIO
    SSC -- overrides --> SC
    CCM -- extends --> CM
    SST -- replaces --> ST
    SUA -- replaces --> UA
    SS --> RT
    RT --> INT
```

`SaaSServerConfig` (`enterprise/server/config.py`) sets:
- `app_mode = AppMode.SAAS`;
- `settings_store_class = storage.saas_settings_store.SaasSettingsStore`;
- `secret_store_class = storage.saas_secrets_store.SaasSecretsStore`;
- `conversation_store_class = storage.saas_conversation_store.SaasConversationStore`;
- `conversation_manager_class = server.clustered_conversation_manager.ClusteredConversationManager` (overridable);
- `monitoring_listener_class = server.saas_monitoring_listener.SaaSMonitoringListener`;
- `user_auth_class = server.auth.saas_user_auth.SaasUserAuth`.

## Key subsystems

| Area | Location | Notes |
|------|----------|-------|
| Entry point | `saas_server.py` | Imports OSS `base_app` and `sio`. Mounts `/internal/metrics` and adds all SaaS routers and middleware (`SetAuthCookieMiddleware`, CORS, rate limit). Patches the MCP server (`routes/mcp_patch.py`) and serves the frontend |
| Auth | `server/auth/` | Keycloak (`keycloak_manager.py`), OAuth for GitHub/GitLab apps, token refresh (`token_manager.py`), signed cookies, API keys |
| Conversation managers | `server/clustered_conversation_manager.py`, `server/saas_nested_conversation_manager.py`, `legacy_conversation_manager.py` | Redis pub/sub coordination across server replicas, and nested agent loops running inside remote runtimes |
| Callbacks | `server/conversation_callback_processor/` | DB-backed callbacks that post results to GitHub, GitLab, Slack, Jira, Jira DC, or Linear when conversations change state |
| Integrations | `integrations/` | Webhook-driven managers that start conversations from GitHub/GitLab issues, Slack messages, and Jira/Linear tickets. `stripe_service.py` handles billing. `solvability/` scores how solvable an issue is |
| Storage | `storage/` | SQLAlchemy models and stores (users, API keys, billing sessions, Slack/Jira/Linear workspaces, conversation callbacks, experiments, proactive conversations, ...), Redis helpers |
| Migrations | `migrations/`, `alembic.ini` | Alembic database migrations |
| Batch jobs | `sync/`, `run_maintenance_tasks.py`, `server/maintenance_task_processor/` | Data sync and maintenance tasks |

## Behavioral differences from OSS

| Aspect | OSS | Enterprise |
|--------|-----|-----------|
| Identity | Single user (`user_id=None`) | Multi-tenant (`user_id` from Keycloak/cookie) |
| Git auth | Personal access tokens in Settings | OAuth apps with refresh tokens managed server-side |
| Storage | Files under `~/.openhands` | Postgres (SQLAlchemy) + object storage |
| Scaling | One process | Clustered managers, Redis, remote runtimes |
| Triggers | GUI, CLI, resolver | Plus Slack, Jira, Linear, GitHub/GitLab webhooks, API keys |

The `enterprise/README.md` notes that this coupling is brittle in places. For example, OSS code paths keyed on `request.state` tokens behave differently from the SaaS user-ID-centric flow.
