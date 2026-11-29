13-Git Provider Integrations
# Git Provider Integrations

`openhands/integrations/` connects OpenHands to GitHub, GitLab and Bitbucket. It lists repositories and branches for the UI, injects tokens into the sandbox so the agent can push, fetches repository and organization microagents, suggests tasks, and backs the PR-creation MCP tools and the issue resolver.

## Components

```mermaid
classDiagram
    class ProviderHandler {
        provider_tokens
        get_user()
        get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)
        search_repositories()
        get_branches() / search_branches()
        get_suggested_tasks()
        get_microagents(repo) / get_microagent_content()
        get_authenticated_git_url(repo_name)
        set_event_stream_secrets(event_stream)
        get_env_vars(expose_secrets, providers)
        verify_repo_provider(repo)
        is_pr_open()
    }
    class GitService {
        <<Protocol>>
        get_user()
        search_repositories()
        get_all_repositories()
        get_paginated_repos()
        get_branches()
        get_suggested_tasks()
        get_microagents()
        get_pr_details()
        is_pr_open()
    }
    class BaseGitService {
        <<abstract>>
        microagent discovery helpers
    }
    ProviderHandler --> GitService : service_class_map
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
```

| Item | Location |
|---|---|
| `ProviderType` | `service_types.py`: `github`, `gitlab`, `bitbucket`, `enterprise_sso` |
| `ProviderToken` | `provider.py`: `token: SecretStr`, `user_id`, `host` (for self-hosted instances) |
| `CustomSecret` | `provider.py`: user-defined secret with description |
| `PROVIDER_TOKEN_TYPE` | `MappingProxyType[ProviderType, ProviderToken]` (immutable) |
| Data models | `Repository`, `Branch`, `PaginatedBranchesResponse`, `User`, `SuggestedTask`, `MicroagentResponse` in `service_types.py` |
| Errors | `AuthenticationError`, `RateLimitError`, `UnknownException`, `ResourceNotFoundError` |

Each provider service is split into mixins (for example `integrations/github/service/`: `base.py`, `repos.py`, `branches_prs.py`, `prs.py`, `features.py`, `resolver.py`). GitHub uses REST plus GraphQL (`github/queries.py`). The concrete classes can be replaced through `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS` and `OPENHANDS_BITBUCKET_SERVICE_CLS`.

## Token flow into the sandbox

```mermaid
sequenceDiagram
    participant UI as Settings UI
    participant SS as SecretsStore
    participant AS as AgentSession / setup.py
    participant PH as ProviderHandler
    participant ES as EventStream
    participant RT as Runtime
    UI->>SS: POST /api/add-git-providers (tokens)
    AS->>PH: ProviderHandler(provider_tokens)
    AS->>RT: clone_or_init_repo(tokens, repo, branch)
    RT->>PH: get_authenticated_git_url(repo)
    RT->>RT: git clone https://<token>@host/owner/repo
    AS->>PH: set_event_stream_secrets(event_stream)
    PH->>ES: set_secrets({github_token: ..., gitlab_token: ...})
    Note over RT: Before each CmdRunAction the runtime checks<br/>for $GITHUB_TOKEN-style references and exports<br/>fresh tokens (get_env_vars)
    ES-->>ES: secret values masked as <secret_hidden> in stored events
```

Environment variable names come from `ProviderHandler.get_provider_env_key` (`f"{provider.value}_token"`, for example `github_token`). `_get_latest_provider_token` can refresh short-lived tokens through a `get_latest_token` hook.

## Repository selection and initialization

`verify_repo_provider` decides which provider hosts `owner/repo`. `Runtime.clone_or_init_repo` clones into the workspace (using `selected_branch` or creating `openhands-workspace-<id>`), then `maybe_run_setup_script` and `maybe_setup_git_hooks` run. `core/setup.py:initialize_repository_for_runtime` wraps this for CLI and headless use; `AgentSession._create_runtime` for the server.

## Microagents from providers

`BaseGitService` implements microagent discovery used by the UI microagent management page: it reads `.openhands/microagents/` (or `microagents/` in `.openhands` and `openhands-config` organization repositories) and `.cursorrules`, parses frontmatter and returns `MicroagentResponse` objects. Runtime-side loading is described in [Microagents](7.2-Microagents.md).

## Suggested tasks and templates

`get_suggested_tasks()` finds open PRs with merge conflicts, failing checks or unresolved comments, and open issues assigned to the user (`TaskType`). `SuggestedTask.get_prompt_for_task` renders prompts from `integrations/templates/suggested_task/*.j2`. `integrations/templates/resolver/` holds prompt templates for resolver-style triggers (GitHub, GitLab, Jira, Linear, Slack).

## VS Code extension

`integrations/vscode/` is a separate VS Code extension (TypeScript) that launches the OpenHands CLI in an integrated terminal; `openhands/cli/vscode_extension.py` installs it when the CLI starts inside VS Code.
