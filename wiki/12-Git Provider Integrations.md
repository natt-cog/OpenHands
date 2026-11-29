12-Git Provider Integrations
# Git Provider Integrations

`openhands/integrations/` connects OpenHands to GitHub, GitLab and Bitbucket. It powers repository selection in the UI, cloning with credentials, suggested tasks, microagent discovery, PR creation and the issue resolver.

# Structure

| Path | Contents |
|---|---|
| `service_types.py` | `ProviderType` (`github`, `gitlab`, `bitbucket`), `GitService` protocol, `BaseGitService`, data models (`User`, `Repository`, `Branch`, `PaginatedBranchesResponse`, `SuggestedTask`, `Comment`), error types (`AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `MicroagentParseError`, `UnknownException`) |
| `provider.py` | `ProviderToken`, `CustomSecret`, `ProviderHandler` |
| `github/` | `GitHubService` assembled from mixins in `github/service/` (branches, features, PRs, repos, resolver) and GraphQL `queries.py` |
| `gitlab/`, `bitbucket/` | `GitLabService`, `BitBucketService` with the same protocol |
| `protocols/` | Shared HTTP client protocol |
| `templates/` | Jinja templates (e.g. suggested task prompts, resolver prompts) |
| `vscode/` | The OpenHands VS Code extension source |
| `utils.py` | Provider detection / token validation helpers |

```mermaid
classDiagram
    class GitService {
      <<protocol>>
      +get_latest_token()
      +get_user()
      +search_repositories()
      +get_all_repositories()
      +get_paginated_repos()
      +get_suggested_tasks()
      +get_repository_details_from_repo_name()
      +get_branches() get_paginated_branches() search_branches()
      +get_microagents() get_microagent_content()
      +get_pr_details() is_pr_open()
    }
    class BaseGitService {
      +get_microagents(repository)
      #_get_cursorrules_url()
      #_get_microagents_directory_url()
    }
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
    ProviderHandler o-- GitService : per ProviderType
```

# ProviderHandler

`ProviderHandler(provider_tokens, external_auth_id, external_auth_token, external_token_manager, session_api_key, sid)` is the facade used by routes, sessions and runtimes:

| Method | Purpose |
|---|---|
| `get_user()`, `get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)` | Aggregate across configured providers |
| `search_repositories()`, `search_branches()`, `get_branches()` | Search/pagination for the repo/branch pickers |
| `get_github_installations()`, `get_bitbucket_workspaces()` | Installation/workspace listing |
| `get_suggested_tasks()` | Open PRs with failing checks, review comments, merge conflicts, open issues assigned to the user |
| `verify_repo_provider(repository)` | Determine which provider hosts a repository |
| `get_authenticated_git_url(repo_name)` | Clone URL with embedded token (used by `Runtime.clone_or_init_repo`) |
| `get_microagents()`, `get_microagent_content()` | Remote microagent discovery |
| `set_event_stream_secrets(event_stream)` | Register token values for masking |
| `get_env_vars()`, `expose_env_vars()`, `get_provider_env_key()` | Map tokens to env vars like `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` |
| `check_cmd_action_for_provider_token_ref(action)` | Detect commands that reference provider tokens so the runtime exports fresh values |
| `is_pr_open()` | Used to decide whether a conversation's PR is still active |

Tokens can be refreshed: `_get_latest_provider_token()` asks the service (or an external token manager in SaaS) for a current token, so long-running sessions keep working.

# Customization

Each service class is resolved with `get_impl()` from an environment variable, e.g. `OPENHANDS_GITHUB_SERVICE_CLS` for GitHub (similar variables exist for GitLab and Bitbucket). A deployment can subclass the service to add enterprise authentication or caching.

# Where integrations are used

```mermaid
flowchart LR
    PH[ProviderHandler]
    GIT["/api/user/* routes"] --> PH
    SET["/api/add-git-providers"] --> SS[SecretsStore]
    AS[AgentSession] --> PH
    PH --> RT[Runtime: clone, env vars]
    MCP["/mcp create_pr / create_mr / create_bitbucket_pr"] --> PH
    RES[Issue resolver] --> IH[Issue handlers per provider]
    PH --> API[(GitHub / GitLab / Bitbucket APIs)]
    IH --> API
```
