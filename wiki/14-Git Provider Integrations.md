14-Git Provider Integrations
# Git Provider Integrations

Package: `openhands/integrations/`

OpenHands supports **GitHub**, **GitLab**, and **Bitbucket** (plus `ENTERPRISE_SSO` as a provider type), including self-hosted instances via a custom `host`. These integrations let it list repositories and branches, clone with authentication, fetch remote microagents, suggest tasks, open PRs, and resolve issues.

## Structure

```mermaid
classDiagram
    class ProviderHandler {
        provider_tokens: MappingProxyType
        service_class_map
        get_repositories()
        search_repositories()
        get_branches() search_branches()
        get_suggested_tasks()
        get_microagents(repo)
        get_authenticated_git_url(repo)
        get_env_vars()
        set_event_stream_secrets(event_stream)
        verify_repo_provider(repo, provider)
        is_pr_open()
    }
    class GitService {
        <<Protocol>>
        get_user()
        search_repositories()
        get_all_repositories() get_paginated_repos()
        get_branches() get_paginated_branches()
        get_suggested_tasks()
        get_microagents() get_microagent_content()
        get_pr_details() is_pr_open()
    }
    class BaseGitService {
        <<abstract>>
        _make_request()
        microagent discovery helpers
    }
    class GitHubService
    class GitLabService
    class BitBucketService
    ProviderHandler --> GitService
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
```

Each provider service is assembled from feature mixins under `integrations/<provider>/service/`: `base.py`, `repos.py`, `branches.py` (or `branches_prs.py`), `prs.py`, `features.py`, and `resolver.py`. GitHub also uses GraphQL queries (`github/queries.py`). HTTP is handled by `protocols/http_client.py`.

## Key data types (`service_types.py`)

- `ProviderType`: `github`, `gitlab`, `bitbucket`, `enterprise_sso`.
- `ProviderToken(token: SecretStr, user_id, host)` and `CustomSecret(secret, description)` (in `provider.py`). `PROVIDER_TOKEN_TYPE` is an immutable `MappingProxyType[ProviderType, ProviderToken]`.
- `Repository`, `Branch`, `PaginatedBranchesResponse`, `User`, `Comment`.
- `SuggestedTask(git_provider, task_type, repo, issue_number, title)` with `TaskType`: `MERGE_CONFLICTS`, `FAILING_CHECKS`, `UNRESOLVED_COMMENTS`, `OPEN_ISSUE`, `OPEN_PR`, `CREATE_MICROAGENT`. `get_prompt_for_task()` renders a Jinja template from `integrations/templates/suggested_task/`.
- `CreateMicroagent(repo, git_provider, title)`.
- Errors: `AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `UnknownException`, `MicroagentParseError`.

## Flows using ProviderHandler

| Flow | Where | Method |
|------|-------|--------|
| Repo/branch pickers, user info | `server/routes/git.py` | `get_repositories`, `search_*`, `get_branches`, `get_user` |
| Suggested tasks on the home page | `GET /api/user/suggested-tasks` | `get_suggested_tasks` |
| Validate repo on conversation creation | `POST /api/conversations` | `verify_repo_provider` |
| Clone with credentials | `Runtime.clone_or_init_repo` | `get_authenticated_git_url` |
| Sandbox environment | `Runtime.__init__`, `AgentSession` | `get_env_vars` → `GITHUB_TOKEN` / `GITLAB_TOKEN` / `BITBUCKET_TOKEN` |
| Mask tokens in events | `AgentSession.start` | `set_event_stream_secrets` |
| Token refresh (SaaS) | `Runtime._export_latest_git_provider_tokens` | `get_env_vars(get_latest=True)`. Uses `REFRESH_TOKEN_URL = https://$WEB_HOST/api/refresh-tokens` when external token management is on |
| Remote microagents browsing | `/api/user/repository/{repo}/microagents[...]` | `get_microagents`, `get_microagent_content` |
| PR creation via MCP | `server/routes/mcp.py` | provider services' `create_pr` / `create_mr` |

## Token storage

- **OSS**: tokens are entered in Settings → Integrations, stored in `UserSecrets.provider_tokens` (`FileSecretsStore`), and set via `POST /api/add-git-providers`. For headless and CLI use, `core/setup.py:get_provider_tokens()` reads `GITHUB_TOKEN`, `GITLAB_TOKEN`, and `BITBUCKET_TOKEN` from the environment.
- **Enterprise**: OAuth via Keycloak / GitHub App with refresh tokens (see [20-Enterprise Server](20-Enterprise%20Server.md)).

## Extending

Each service class is resolved with `get_impl` and can be replaced through environment variables:

| Env var | Base class |
|---------|-----------|
| `OPENHANDS_GITHUB_SERVICE_CLS` | `GitHubService` |
| `OPENHANDS_GITLAB_SERVICE_CLS` | `GitLabService` |
| `OPENHANDS_BITBUCKET_SERVICE_CLS` | `BitBucketService` |

The enterprise server uses this to swap in `SaaSGitHubService` and similar classes that fetch tokens from its token manager.

## VSCode extension

`integrations/vscode/` contains the OpenHands VSCode companion extension. `build_vscode.py` builds it into a `.vsix` during the Poetry build, and the CLI offers to install it. It can start a conversation in a terminal and send the current file or selection to OpenHands.
