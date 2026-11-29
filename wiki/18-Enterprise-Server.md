18-Enterprise Server
# Enterprise Server

`enterprise/` holds the server used by **OpenHands Cloud** (app.all-hands.dev). It is **source-available under the Polyform Free Trial license**, not MIT. Use beyond 30 days per year requires a commercial license. It builds on the OSS package and changes behavior only through the extension points described in [Extension Points](20-Extension-Points.md).

## How it extends OSS

Two mechanisms:
1. **Stacking**: `enterprise/saas_server.py` imports the OSS FastAPI `app` (`openhands.server.app`) and the Socket.IO server, then adds more routers and middleware on top.
2. **Overriding**: it sets `OPENHANDS_CONFIG_CLS` to `SaaSServerConfig` (`enterprise/server/config.py`), which swaps in enterprise implementations of the pluggable classes:

| `ServerConfig` attribute | OSS default | Enterprise |
|--------------------------|-------------|------------|
| `app_mode` | `OSS` | `SAAS` |
| `settings_store_class` | `FileSettingsStore` | `storage.saas_settings_store.SaasSettingsStore` (PostgreSQL) |
| `secret_store_class` | `FileSecretsStore` | `storage.saas_secrets_store.SaasSecretsStore` |
| `conversation_store_class` | `FileConversationStore` | `storage.saas_conversation_store.SaasConversationStore` |
| `conversation_manager_class` | `StandaloneConversationManager` | `server.clustered_conversation_manager.ClusteredConversationManager` (or `SaasNestedConversationManager` through `CONVERSATION_MANAGER_CLASS`) |
| `monitoring_listener_class` | `MonitoringListener` | `server.saas_monitoring_listener.SaaSMonitoringListener` (Prometheus metrics) |
| `user_auth_class` | `DefaultUserAuth` | `server.auth.saas_user_auth.SaasUserAuth` |

Other overrides use environment-variable class paths: GitHub, GitLab and Bitbucket services with token refresh, the conversation validator, the MCP config, and the experiment manager.

## Architecture

```mermaid
flowchart TB
    subgraph SaaS["saas_server.py (FastAPI + Socket.IO)"]
        OSS[OSS routes<br/>openhands.server.app]
        AUTH[auth / oauth routes<br/>Keycloak]
        BILL[billing routes<br/>Stripe]
        INT[integration webhooks:<br/>GitHub, GitLab, Slack, Jira, Jira DC, Linear]
        KEYS[API keys, user, email,<br/>feedback, readiness, metrics]
        MW[SetAuthCookieMiddleware, CORS, rate limiting]
    end
    SaaS --> PG[(PostgreSQL<br/>SQLAlchemy + Alembic)]
    SaaS --> RD[(Redis<br/>clustered conversations, Socket.IO)]
    SaaS --> KC[Keycloak]
    SaaS --> RTAPI[Remote Runtime API]
    INT --> MGR[Integration managers<br/>integrations/*/..._manager.py]
    MGR --> CONV[start conversations<br/>ConversationTrigger.*]
    CONV --> CB[Conversation callback processors<br/>post results back to PR / Slack / Jira]
```

## Main areas

| Directory | Contents |
|-----------|----------|
| `server/auth/` | `SaasUserAuth` (Keycloak-signed `keycloak_auth` cookie or bearer API key), `token_manager.py` (stores and refreshes provider OAuth tokens and offline tokens), `keycloak_manager.py`, GitHub and GitLab helpers, `gitlab_sync.py` |
| `server/routes/` | `auth.py` (login, OAuth callbacks, `/api/refresh-tokens`), `billing.py` (Stripe checkout and balances), `api_keys.py`, `user.py`, `email.py`, `feedback.py`, `readiness.py`, `github_proxy.py`, `event_webhook.py`, `debugging.py`, `mcp_patch.py`, `integration/{github,gitlab,slack,jira,jira_dc,linear}.py` |
| `server/clustered_conversation_manager.py` | Extends `StandaloneConversationManager` with Redis keys `ohcnv:{user}:{conversation}` (active) and `ohcnct:{user}:{conversation}:{connection}` (connections), cross-node pub/sub messaging, and cluster-wide limits and cleanup |
| `server/saas_nested_conversation_manager.py` | Agent loops run inside remote runtime containers. Events are retrieved by polling or webhook (`EventRetrieval`) |
| `server/conversation_callback_processor/` | `ConversationCallbackProcessor` subclasses (GitHub, GitLab, Jira, Jira DC, Linear, Slack) that run when a conversation reaches a state, for example to post a summary comment on the PR. Stored as `ConversationCallback` rows |
| `server/maintenance_task_processor/` | Background maintenance tasks, such as upgrading user settings to new versions |
| `integrations/` | Per-platform `Manager` classes (`receive_message`, `is_job_requested`, `start_job`, `send_message`), views and types. `solvability/` holds an ML classifier that estimates how likely an issue is to be solved. `stripe_service.py` |
| `storage/` | SQLAlchemy models and stores: users, settings, secrets, conversations, API keys, auth and offline tokens, billing sessions, Stripe customers, subscriptions, GitHub app installations, GitLab webhooks, Slack, Jira and Linear workspaces and users, OpenHands PRs, proactive conversations, experiment assignments, feedback |
| `migrations/` | Alembic migrations (`alembic.ini`) |
| `experiments/` | `ExperimentManager` implementation and versioned experiments (default LiteLLM model, system prompt, Claude 4 vs GPT-5, condenser max step) |
| `sync/` | Batch jobs: Common Room sync, user interaction enrichment, GitLab webhook installation, Keycloak resend, proactive conversation cleanup |
| `run_maintenance_tasks.py` | Entry point for maintenance jobs |

## Identity model difference

* OSS: the app revolves around the token the user sets (a PAT in Settings). `user_id` is `None`.
* Enterprise: the app revolves around the **Keycloak user ID** from the signed cookie. Provider tokens are looked up and refreshed server-side through the token manager, and all storage is scoped by `user_id` (`users/{user_id}/conversations/...` in the file store, plus DB rows).

## Integration flow example (GitHub)

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant WH as /integration/github webhook
    participant GM as GithubManager
    participant CS as conversation_service
    participant CB as GithubCallbackProcessor
    GH->>WH: issue_comment "@openhands fix this"
    WH->>GM: receive_message
    GM->>GM: is_job_requested? user has write access?
    GM->>GH: add 👀 reaction
    GM->>CS: create conversation (trigger=RESOLVER, Jinja instructions)
    CS-->>GM: conversation_id
    GM->>GH: comment with conversation link
    Note over CB: when agent finishes
    CB->>GH: post summary / PR link
```
