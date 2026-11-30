10-SaaS and Enterprise
# SaaS and Enterprise (OpenHands Cloud)

`enterprise/` contains the server behind OpenHands Cloud (`app.all-hands.dev`), licensed under the Polyform Free Trial License (not MIT). It extends the open-source server in two ways (per `enterprise/README.md`): it **stacks** extra routers and middleware on top of `openhands.server.app`, and it **overrides** OSS extension points with SaaS implementations selected through `ServerConfig` (`app_mode = AppMode.SAAS`). Docs: `docs/usage/cloud/*.mdx`.

## Entry point and overrides

`enterprise/saas_server.py` builds `base_app` from the OSS app and adds: `/internal/metrics`, readiness, auth/OAuth (`server/routes/auth.py`), SaaS user routes (`user.py`), billing (`billing.py`, Stripe via `integrations/stripe_service.py`), API keys (`api_keys.py`), email (`email.py`), conversation feedback (`feedback.py`), GitHub proxy, event webhooks, the integration routers (GitHub, GitLab, Slack, Jira, Jira DC, Linear) and the SPA static files, plus `SetAuthCookieMiddleware`/`CacheControlMiddleware` and rate limiting (`server/rate_limit.py`).

| OSS extension point | SaaS implementation |
|---|---|
| `ServerConfig` | `SaaSServerConfig` (`enterprise/server/config.py`): GitHub App id, Keycloak, PostHog key, feature flags |
| `UserAuth` (`openhands/server/user_auth`) | `SaasUserAuth` (`server/auth/saas_user_auth.py`): Keycloak cookie or API key, token refresh via `TokenManager` |
| `SettingsStore` / `SecretsStore` | `SaasSettingsStore`, `SaasSecretsStore` (Postgres via SQLAlchemy, `storage/database.py`, Alembic `migrations/`) |
| `ConversationStore` | `SaasConversationStore`, validated by `SaasConversationValidator` |
| `ConversationManager` | `SaasNestedConversationManager` (runs each conversation as a nested OpenHands server inside a remote runtime), `ClusteredConversationManager` (Redis-coordinated), `LegacyConversationManager` |
| `GitHubService`, `GitLabService`, ... | `SaaSGitHubService` (`integrations/github/github_service.py`) etc., using tokens from `TokenManager`/Keycloak instead of a PAT |
| `OpenHandsMCPConfig` | SaaS MCP config (`enterprise/server/mcp`) via `OPENHANDS_MCP_CONFIG_CLS` |

Authentication differs from OSS: OSS users paste PATs into Settings; SaaS users sign in with GitHub/GitLab/Bitbucket OAuth through **Keycloak** (`server/auth/keycloak_manager.py`, `token_manager.py`, offline tokens in `storage/offline_token_store.py`), receive a signed cookie, and can create API keys (`storage/api_key_store.py`) for the Cloud API (`docs/usage/cloud/cloud-api.mdx`: `POST /api/conversations` with `Authorization: Bearer <key>`).

## Integration architecture

```mermaid
flowchart LR
    GH["GitHub App webhook"] --> R1["POST /integration/github/events"]
    GL["GitLab webhook"] --> R2["POST /integration/gitlab/events"]
    SL["Slack events / interactions"] --> R3["POST /slack/on-event, /slack/on-form-interaction"]
    JI["Jira / Jira DC / Linear webhooks"] --> R4["POST /integration/{jira,jira-dc,linear}/events"]
    R1 --> M["Manager.receive_message(Message)"]
    R2 --> M
    R3 --> M
    R4 --> M
    M --> V["Factory -> View (e.g. GithubIssue, SlackNewConversationView)"]
    V --> J["is_job_requested -> start_job: create conversation for the mapped Keycloak user"]
    J --> C["Nested conversation (agent + remote runtime)"]
    C --> CB["ConversationCallbackProcessor"]
    CB --> OUT["Comment / reply back on the source system"]
```

Every integration follows `Manager` (`enterprise/integrations/manager.py`: `receive_message`, `is_job_requested`, `send_message`, `start_job`), a *view* layer that parses the payload into a typed request, and a *callback processor* in `enterprise/server/conversation_callback_processor/` (`GithubCallbackProcessor`, `GitlabCallbackProcessor`, `SlackCallbackProcessor`, `JiraCallbackProcessor`, `JiraDcCallbackProcessor`, `LinearCallbackProcessor`) that posts the agent's summary when the conversation finishes.

### Git providers

| Provider | Doc | Trigger | Code |
|---|---|---|---|
| GitHub | `github-installation.mdx` | Label `openhands` on an issue (`openhands-exp` on staging; `get_oh_labels`), `@openhands` mention in issue/PR comments or inline review comments | `GithubManager`, `GithubFactory` → `GithubIssue`, `GithubIssueComment`, `GithubPRComment`, `GithubInlinePRComment`; installations stored in `github_app_installation.py`; `data_collector.py` stores PR/issue data for solvability. |
| GitLab | `gitlab-installation.mdx` | Label / `@openhands` mention via project or group webhooks | `enterprise/integrations/gitlab/`, webhook registration in `storage/gitlab_webhook_store.py`, `server/auth/gitlab_sync.py`. |
| Bitbucket | `bitbucket-installation.mdx` | Repository access via OAuth for conversations | `enterprise/integrations/bitbucket/`, OSS `BitBucketService`. |

OSS provides the provider abstraction used everywhere: `ProviderHandler`, `ProviderType` (`github`, `gitlab`, `bitbucket`, plus `enterprise_sso`) and `ProviderToken` in `openhands/integrations/provider.py`, with services under `openhands/integrations/{github,gitlab,bitbucket}/` implementing `GitService` (`get_user`, `search_repositories`, `get_branches`, `get_suggested_tasks`, `get_microagents`, PR creation). The resolver (`openhands/resolver/`) and the GitHub Action (`docs/usage/how-to/github-action.mdx`) are the self-hosted counterpart of the GitHub integration (see [13-Interfaces]).

### Slack (`slack-installation.mdx`)

Routes in `enterprise/server/routes/integration/slack.py`: `GET /slack/install` and `/install-callback` (OAuth app install), `/keycloak-callback` (link the Slack user to an OpenHands account), `POST /slack/on-event` (mentions in channels/threads) and `POST /slack/on-form-interaction` (repository picker). `SlackManager` authenticates the Slack user, builds a view with `SlackFactory` — `SlackUnkownUserView` (asks the user to log in), `SlackNewConversationView`, `SlackNewConversationFromRepoFormView` (when the repo must be chosen), `SlackUpdateExistingConversationView` (follow-up message in a thread continues the same conversation) — and replies in-thread using the workspace's bot token. Thread ↔ conversation mapping is stored by `storage/slack_conversation.py`.

### Project management (`project-management/*.mdx`)

Jira Cloud, Jira Data Center and Linear share one pattern: workspace admins register a workspace (`POST /integration/<x>/workspaces`, webhook secret), users link their account (`/workspaces/link`, OAuth `/callback`), and webhooks on `/events` start a conversation when an issue is labeled/commented for OpenHands. Models: `jira_workspace.py`, `jira_user.py`, `jira_conversation.py`, `jira_dc_*`, `linear_*` in `enterprise/storage/`.

## Other SaaS features

- **Solvability analysis** (`enterprise/integrations/solvability/`): a classifier with prompts and models that estimates whether an issue is solvable before starting; toggled by `Settings.enable_solvability_analysis`.
- **Proactive conversation starters**: `Settings.enable_proactive_conversation_starters`, `storage/proactive_convos.py`.
- **Billing and credits**: Stripe checkout sessions (`billing_session.py`), LLM usage via the LiteLLM proxy; `max_budget_per_task` is enforced per conversation.
- **Experiments** (`enterprise/experiments/`, `experiment_assignment_store.py`) for A/B testing agent settings.
- **Maintenance tasks** (`run_maintenance_tasks.py`, `server/maintenance_task_processor/`).
- **Monitoring**: `saas_monitoring_listener.py`, Prometheus metrics.
