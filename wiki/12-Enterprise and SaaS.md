12-Enterprise and SaaS

# Enterprise and SaaS

Directory: `enterprise/` (separate `pyproject.toml`, `LICENSE`, `Dockerfile`, Alembic `migrations/`). It is the code of the hosted OpenHands Cloud and extends the open-source server through its extension points instead of forking it.

## How it plugs in

`enterprise/saas_server.py` imports the OSS `base_app` (`openhands/server/app.py`) and adds routers, middleware and the SPA mount. `SaaSServerConfig(ServerConfig)` in `enterprise/server/config.py` is selected with `OPENHANDS_CONFIG_CLS` and replaces the pluggable classes:

| OSS extension point | SaaS implementation |
|---------------------|---------------------|
| `user_auth_class` | `SaasUserAuth` (`server/auth/saas_user_auth.py`) |
| `settings_store_class` | `SaasSettingsStore` (`storage/saas_settings_store.py`) |
| `secret_store_class` | `SaasSecretsStore` (`storage/saas_secrets_store.py`) |
| `conversation_store_class` | `SaasConversationStore` (`storage/saas_conversation_store.py`) |
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `SaasConversationValidator` |
| `conversation_manager_class` | `SaasNestedConversationManager`, `ClusteredConversationManager`, `LegacyConversationManager` (`server/`) |
| `monitoring_listener_class` | `SaasMonitoringListener` |
| `OPENHANDS_GITHUB_SERVICE_CLS` etc. | `enterprise/integrations/{github,gitlab,bitbucket}/*_service.py` |
| MCP | `server/mcp/mcp_config.py`, `server/routes/mcp_patch.py` |

`SaaSServerConfig` reads `POSTHOG_CLIENT_KEY` (required), `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS`, `AUTH_URL`, and feature flags `ENABLE_JIRA`, `ENABLE_JIRA_DC`, `ENABLE_LINEAR` that decide which integration routers `saas_server.py` registers.

```mermaid
flowchart TB
    subgraph SaaS server
      SS[saas_server.py] --> BA[OSS base_app]
      SS --> R1[auth / oauth / user / api_keys / email / billing / feedback routes]
      SS --> R2[integration routes: github, gitlab, slack, jira, jira-dc, linear]
      SS --> R3[event-webhook, readiness, /internal/metrics]
    end
    R1 --> KC[(Keycloak)]
    R1 --> ST[(Stripe)]
    R1 --> LL[(LiteLLM proxy)]
    R2 --> MGR[Managers: GithubManager, GitlabManager, SlackManager, JiraManager, JiraDcManager, LinearManager]
    MGR --> CS[create conversation -> SaasNestedConversationManager]
    CS --> RR[Remote runtimes]
    CS --> CB[ConversationCallbackProcessor -> reply on source]
    BA --> DB[(PostgreSQL via SQLAlchemy)]
```

## Routes added

| Router | Prefix | Endpoints |
|--------|--------|-----------|
| `server/routes/auth.py` | `/api`, `/oauth` | `GET /keycloak/callback`, `GET /keycloak/offline/callback`, `GET /github/callback`, `POST /authenticate`, `POST /accept_tos`, `POST /logout`, `GET /refresh-tokens` |
| `server/routes/user.py` | `/api/user` | SaaS versions of installations, repositories, info, search, suggested tasks, branches |
| `server/routes/api_keys.py` | `/api/keys` | Create/list/delete OpenHands API keys, `GET /llm/byor`, `POST /llm/byor/refresh` |
| `server/routes/email.py` | `/api/email` | Set and verify email |
| `server/routes/billing.py` | `/api/billing` | Credits, subscriptions, Stripe sessions and webhook |
| `server/routes/feedback.py` | `/feedback` | `POST /conversation`, `GET /conversation/{conversation_id}/batch` |
| `server/routes/event_webhook.py` | `/event-webhook` | `POST /batch`, `POST/DELETE /{path}` - receiver for `BatchedWebHookFileStore` updates from nested runtimes |
| `server/routes/integration/*.py` | `/integration`, `/slack`, `/integration/jira`, `/integration/jira-dc`, `/integration/linear` | Webhooks and OAuth for integrations |
| `server/routes/github_proxy.py` | `/github-proxy/...` | OAuth proxy for GitHub |
| `server/routes/readiness.py`, `debugging.py` | `/ready`, `/debugging` | Health and diagnostics |

Subpages: [12.1-Authentication and User Management](12.1-Authentication%20and%20User%20Management.md), [12.2-Git Provider Webhooks](12.2-Git%20Provider%20Webhooks.md), [12.3-Slack Jira and Linear](12.3-Slack%20Jira%20and%20Linear.md), [12.4-Billing and Storage](12.4-Billing%20and%20Storage.md).
