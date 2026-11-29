17-Enterprise Edition
# Enterprise Edition

`enterprise/` is the hosted (SaaS) version. It has its own `pyproject.toml` and license, and is built on the OSS server. It does not fork the code. It replaces the pluggable classes and adds routes.

# How it extends the OSS server

```mermaid
flowchart TB
    OSS[openhands.server.app base_app] --> SAAS[enterprise/saas_server.py]
    SAAS --> R1[auth / OAuth / Keycloak routes]
    SAAS --> R2[api_keys, user, email, billing, feedback]
    SAAS --> R3[GitHub / GitLab webhooks and proxies]
    SAAS --> R4[Slack, Jira, Jira DC, Linear integrations]
    SAAS --> R5[/internal/metrics Prometheus/]
    CFG[SaaSServerConfig enterprise/server/config.py] --> IMPL[get_impl replacements]
    IMPL --> CM[SaasNestedConversationManager / ClusteredConversationManager]
    IMPL --> ST[database stores: settings, secrets, conversations]
    IMPL --> UA[SaasUserAuth]
    IMPL --> ML[SaaSMonitoringListener]
```

- `saas_server.py` imports the OSS `base_app` and adds routers, middleware and the static frontend mount.
- `enterprise/server/` contains `auth/`, `routes/` (`api_keys`, `auth`, `billing`, `email`, `event_webhook`, `feedback`, `github_proxy`, `integration`, `mcp_patch`, `readiness`, `user`), conversation managers, rate limiting, metrics and maintenance tasks.
- `enterprise/storage/` holds SQLAlchemy models and stores (API keys, auth tokens, billing sessions, conversation callbacks, experiment assignments, GitHub App installations, GitLab webhooks, Jira/Linear/Slack workspaces and users). Migrations are in `enterprise/migrations/` (Alembic).
- `enterprise/integrations/` turns events from GitHub, GitLab, Bitbucket, Jira, Jira DC, Linear and Slack into conversations (for example when a user mentions `@openhands` in an issue). It uses the templates in `openhands/integrations/templates/resolver/` and posts results back. `solvability/` estimates whether an issue is solvable, and `stripe_service.py` handles billing.
- `enterprise/experiments/` assigns users to experiment variants through `ExperimentManager` (see 18).
