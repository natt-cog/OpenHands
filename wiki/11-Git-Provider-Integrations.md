11-Git Provider Integrations
# Git Provider Integrations

`openhands/integrations` connects OpenHands to Git hosting services.

# Structure

```mermaid
classDiagram
    class GitService {
      <<protocol>>
      get_user()
      search_repositories()
      get_all_repositories()
      get_paginated_repos()
      get_branches() / search_branches()
      get_suggested_tasks()
      get_microagents() / get_microagent_content()
      get_pr_details() / is_pr_open()
    }
    class BaseGitService {
      <<abstract>>
      microagent scanning helpers
    }
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    BaseGitService <|-- GitHubService
    BaseGitService <|-- GitLabService
    BaseGitService <|-- BitBucketService
    ProviderHandler --> GitService
```

- `ProviderType` (`service_types.py`): `github`, `gitlab`, `bitbucket`, `enterprise_sso`.
- `GitHubService` (`github/github_service.py`) is built from mixins in `github/service/` (`repos`, `branches_prs`, `prs`, `features`, `resolver`) over `GitHubMixinBase`. It uses REST and GraphQL. GitLab and Bitbucket follow the same pattern in their folders.
- The concrete classes can be replaced with environment variables such as `OPENHANDS_GITHUB_SERVICE_CLS` (loaded with `get_impl`). The enterprise edition uses this for GitHub App tokens.
- Errors are typed: `AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `UnknownException`, `MicroagentParseError`.

# `ProviderHandler`

`openhands/integrations/provider.py` is the single entry point used by the server and runtime:

| Method | Use |
|---|---|
| `get_repositories`, `search_repositories`, `get_branches`, `search_branches`, `get_suggested_tasks`, `get_user` | Back the `/api/user/*` routes |
| `verify_repo_provider(repo)` | Find which provider hosts a repository |
| `get_authenticated_git_url(repo)` | Clone URL with the token, used by `Runtime.clone_or_init_repo` |
| `get_microagents`, `get_microagent_content` | Read `.openhands/microagents` through provider APIs |
| `get_env_vars(expose_secrets)` | `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` for the sandbox |
| `check_cmd_action_for_provider_token_ref(action)` | Detect commands that use a token variable, so the runtime refreshes it first |
| `set_event_stream_secrets(event_stream)` | Register token values for masking |
| `is_pr_open(repo, pr_number, provider)` | PR status for conversation metadata |

Tokens are `ProviderToken(token: SecretStr, user_id, host)`. A custom `host` supports GitHub Enterprise and self-hosted GitLab. `_get_latest_provider_token` can refresh short-lived tokens through an external auth service.

# Prompt templates and VS Code

- `integrations/templates/suggested_task/*.j2`: prompts for suggested tasks (merge conflicts, failing checks, unresolved comments, open issues).
- `integrations/templates/resolver/<provider>/`: prompts used when a conversation is started from GitHub, GitLab, Jira, Linear or Slack.
- `integrations/vscode/`: a VS Code extension that starts OpenHands in a terminal with the current file or selection as context.
