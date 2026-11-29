13-Git Provider Integrations
# Git Provider Integrations

`openhands/integrations/` connects OpenHands to GitHub, GitLab and Bitbucket: listing repositories and branches, suggested tasks, microagents stored in repositories, authenticated clone URLs and PR status. It also contains the VS Code extension.

# Structure

```mermaid
classDiagram
    class ProviderHandler {
      provider_tokens
      get_user()
      get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)
      search_repositories() / search_branches()
      get_branches()
      get_suggested_tasks()
      get_microagents(repo) / get_microagent_content(repo, path)
      get_authenticated_git_url(repo)
      verify_repo_provider(repo)
      is_pr_open(repo, pr_number)
      set_event_stream_secrets(event_stream)
      get_env_vars() / expose_env_vars()
    }
    class GitService {
      <<Protocol>>
      get_user()
      search_repositories()
      get_all_repositories() / get_paginated_repos()
      get_branches() / get_paginated_branches() / search_branches()
      get_suggested_tasks()
      get_microagents() / get_microagent_content()
      get_pr_details() / is_pr_open()
    }
    class BaseGitService {
      <<abstract>>
      shared microagent discovery
    }
    ProviderHandler --> GitService : service_class_map
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
```

| Path | Content |
|---|---|
| `provider.py` | `ProviderToken(token, user_id, host)`, `CustomSecret(secret, description)`, `ProviderHandler`, `PROVIDER_TOKEN_TYPE` |
| `service_types.py` | `ProviderType` (`github`, `gitlab`, `bitbucket`, `enterprise_sso`), `Repository`, `Branch`, `User`, `SuggestedTask`, `TaskType`, `Comment`, errors (`AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `MicroagentParseError`, `UnknownException`), `BaseGitService`, `GitService` and `InstallationsService` protocols |
| `github/` | `GitHubService` composed of mixins in `github/service/` (`base`, `repos`, `branches_prs`, `prs`, `features`, `resolver`) plus GraphQL `queries.py` |
| `gitlab/` | `GitLabService` with mixins (`base`, `repos`, `branches`, `prs`, `features`, `resolver`) |
| `bitbucket/` | `BitBucketService` with mixins (`base`, `repos`, `branches`, `prs`, `features`) |
| `protocols/http_client.py` | `HTTPClient` — shared `httpx` request handling, token refresh and error mapping |
| `templates/suggested_task/` | Prompts for suggested tasks (`failing_checks_prompt.j2`, `merge_conflict_prompt.j2`, `open_issue_prompt.j2`) |
| `templates/resolver/github/` | Prompts for resolver-style conversations started from integrations |
| `utils.py` | `validate_provider_token(token, base_domain)` — detects which provider a token belongs to |
| `vscode/` | TypeScript VS Code extension (`src/extension.ts`) that launches OpenHands from the editor |

# ProviderHandler

`ProviderHandler(provider_tokens, external_auth_id, external_auth_token, external_token_manager, session_api_key, sid)` is the single entry point used by server routes, the runtime and conversation services.

- `service_class_map` maps `ProviderType` to `GithubServiceImpl`, `GitLabServiceImpl` and `BitBucketServiceImpl`. Each implementation class is replaceable through `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS` and `OPENHANDS_BITBUCKET_SERVICE_CLS` (the enterprise server uses this to add GitHub App and token-refresh support).
- Default hosts are `github.com`, `gitlab.com` and `bitbucket.org`; `ProviderToken.host` supports self-hosted instances.
- Aggregating methods (`get_repositories`, `search_repositories`, `get_suggested_tasks`) query all configured providers and merge results; `_deduplicate_repositories` removes duplicates.
- `get_authenticated_git_url(repo)` builds a token-embedded HTTPS URL used by `Runtime.clone_or_init_repo`.
- `get_env_vars(expose_secrets, providers)` returns tokens keyed by `get_provider_env_key` (e.g. `github_token`) for injection into the sandbox; `check_cmd_action_for_provider_token_ref` detects commands that reference them so the runtime refreshes tokens just in time.

# Data flow: starting a conversation from a repository

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as /api/user/*
    participant PH as ProviderHandler
    participant GS as GitHubService / GitLabService / BitBucketService
    participant AS as AgentSession
    participant RT as Runtime
    FE->>API: GET /repositories, /repository/branches
    API->>PH: get_repositories / get_branches
    PH->>GS: REST / GraphQL calls with user token
    GS-->>FE: Repository / Branch lists
    FE->>API: POST /api/conversations (repository, branch, git_provider)
    API->>AS: start(..., git_provider_tokens, selected_repository, selected_branch)
    AS->>RT: clone_or_init_repo(tokens, repo, branch)
    RT->>PH: get_authenticated_git_url(repo)
    RT->>RT: git clone + checkout (branch or new openhands-workspace branch)
    AS->>RT: get_microagents_from_selected_repo
```

# Suggested tasks

`get_suggested_tasks()` returns `SuggestedTask(git_provider, task_type, repo, issue_number, title)` where `TaskType` is one of failing checks, merge conflicts, unresolved comments, open issue or open PR. `SuggestedTask.get_prompt_for_task(...)` renders the matching template, and the frontend can start a conversation directly from a suggestion (`ConversationTrigger.SUGGESTED_TASK`).
