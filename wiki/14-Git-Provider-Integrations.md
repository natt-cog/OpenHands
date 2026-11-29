14-Git Provider Integrations
# Git Provider Integrations

`openhands/integrations/` connects OpenHands to **GitHub**, **GitLab** and **Bitbucket**. It is used to list repositories and branches, clone with authentication, suggest tasks, read remote microagents, open PRs (through MCP tools and the resolver), and supply tokens to the sandbox.

## Structure

```mermaid
classDiagram
    class ProviderHandler {
        PROVIDER_DOMAINS
        provider_tokens: MappingProxy[ProviderType, ProviderToken]
        get_user()
        get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)
        search_repositories(...)
        search_branches(...)
        get_branches(repo, ...)
        get_suggested_tasks()
        get_microagents(repo) / get_microagent_content(repo, path)
        get_authenticated_git_url(repo)
        verify_repo_provider(repo)
        get_env_vars(expose_secrets, providers, get_latest)
        set_event_stream_secrets(event_stream)
        check_cmd_action_for_provider_token_ref(action)$
        is_pr_open(repo, pr_number, provider)
    }
    class GitService {
        <<Protocol>>
        get_latest_token()
        get_user()
        search_repositories()
        get_all_repositories()
        get_paginated_repos()
        get_suggested_tasks()
        get_repository_details_from_repo_name()
        get_branches() / get_paginated_branches() / search_branches()
        get_microagents() / get_microagent_content()
        get_pr_details() / is_pr_open()
    }
    class BaseGitService {
        <<abstract>>
        shared microagent parsing helpers
    }
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
    ProviderHandler --> GitService
```

Each provider service is put together from **feature mixins** under `<provider>/service/`:

| Provider | Mixins | Transport |
|----------|--------|-----------|
| GitHub (`github/github_service.py`) | `GitHubBranchesMixin`, `GitHubFeaturesMixin` (suggested tasks, microagents), `GitHubPRsMixin`, `GitHubReposMixin`, `GitHubResolverMixin` (issue and PR data for the resolver) | REST v3 plus GraphQL (`queries.py`) |
| GitLab (`gitlab/gitlab_service.py`) | Branches, Features, PRs (MRs), Repos, Resolver | REST v4 plus GraphQL |
| Bitbucket (`bitbucket/bitbucket_service.py`) | Branches, Features, PRs, Repos | REST 2.0 |

Service classes can be replaced with `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS` and `OPENHANDS_BITBUCKET_SERVICE_CLS` (through `get_impl`). Enterprise uses this to add OAuth token refresh.

## Types (`service_types.py`)

* `ProviderType`: `github`, `gitlab`, `bitbucket`, `enterprise_sso`.
* `ProviderToken(token: SecretStr, user_id, host)`. `host` supports self-hosted GitHub Enterprise, GitLab and Bitbucket Server domains.
* `Repository`, `Branch`, `PaginatedBranchesResponse`, `User`, `Comment`.
* `SuggestedTask(git_provider, task_type, repo, issue_number, title)`, where `TaskType` is one of `MERGE_CONFLICTS`, `FAILING_CHECKS`, `UNRESOLVED_COMMENTS`, `OPEN_ISSUE`, `OPEN_PR`, `CREATE_MICROAGENT`. `SuggestedTask.get_prompt_for_task()` renders a Jinja template from `templates/suggested_task/`.
* `CreateMicroagent`, used by the microagent management UI.
* Errors: `AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `UnknownException`, `MicroagentParseError`.

## Token flow into the sandbox

```mermaid
sequenceDiagram
    participant UI as Settings UI
    participant API as /api/add-git-providers
    participant SEC as SecretsStore
    participant AS as AgentSession
    participant RT as Runtime
    participant ES as EventStream

    UI->>API: {github: {token, host}}
    API->>API: validate token against provider
    API->>SEC: store UserSecrets.provider_tokens
    Note over AS: on conversation start
    AS->>RT: ProviderHandler.get_env_vars(expose_secrets=True)
    RT->>RT: export GITHUB_TOKEN / GITLAB_TOKEN / BITBUCKET_TOKEN
    AS->>ES: set_event_stream_secrets (mask token values)
    RT->>RT: clone_or_init_repo: git clone https://<token>@host/owner/repo
    Note over RT: later, agent runs `git push` using $GITHUB_TOKEN
    RT->>RT: _export_latest_git_provider_tokens (refresh if referenced)
```

* `get_authenticated_git_url(repo)` builds an authenticated clone URL for the right provider and host (for example `https://<token>@github.com/owner/repo.git`, `https://oauth2:<token>@gitlab.com/...`, `https://x-token-auth:<token>@bitbucket.org/...`).
* `clone_or_init_repo` clones into `/workspace/<repo_name>` and checks out the selected branch, or creates `openhands-workspace-<random>`. With no repository and `init_git_in_empty_workspace`, it runs `git init`.
* `check_cmd_action_for_provider_token_ref` looks for `github_token` / `gitlab_token` / `bitbucket_token` in a command (case-insensitive). If found, the runtime gets the newest token first. With an external token manager (SaaS) it calls `{WEB_HOST}/api/refresh-tokens`.

## Resolver templates

`templates/resolver/` holds Jinja prompts used to start conversations from issues, PR or MR comments, Jira, Jira DC, Linear and Slack (used by the resolver and enterprise integrations), plus `summary_prompt.j2`.

## VS Code extension

`openhands/integrations/vscode/` is a separate TypeScript VS Code extension (`src/extension.ts`) that launches the OpenHands CLI from the editor. `openhands/cli/vscode_extension.py` can install it automatically when the CLI runs inside VS Code.
