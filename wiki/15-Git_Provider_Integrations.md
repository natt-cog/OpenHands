15-Git Provider Integrations

# Git Provider Integrations

`openhands/integrations/` connects OpenHands to GitHub, GitLab and Bitbucket. It is used by the server (repository pickers, suggested tasks, microagent management), by the runtime (cloning and token export) and by the MCP PR tools.

## Types

`openhands/integrations/service_types.py`:

- `ProviderType`: `github`, `gitlab`, `bitbucket`, `enterprise_sso`.
- Models: `User`, `Repository`, `Branch`, `PaginatedBranchesResponse`, `Comment`, `SuggestedTask`, `CreateMicroagent`.
- `TaskType`: `MERGE_CONFLICTS`, `FAILING_CHECKS`, `UNRESOLVED_COMMENTS`, `OPEN_ISSUE`, `OPEN_PR`, `CREATE_MICROAGENT`. `SuggestedTask.get_prompt_for_task` renders `integrations/templates/suggested_task/*.j2`.
- Errors: `AuthenticationError`, `RateLimitError`, `ResourceNotFoundError`, `UnknownException`, `MicroagentParseError`.
- `BaseGitService` and the `GitService` protocol: user info, repository search and listing, branches, suggested tasks, microagent listing (`.cursorrules`, `.openhands/microagents/`), microagent content, PR status.

## Service implementations

Each provider is a class composed of mixins under `<provider>/service/`:

| Provider | Class | Mixins |
|---|---|---|
| GitHub | `GitHubService` (`github/github_service.py`) | `base`, `repos`, `branches_prs`, `prs`, `features` (suggested tasks, microagents), `resolver`; GraphQL queries in `queries.py` |
| GitLab | `GitLabService` (`gitlab/gitlab_service.py`) | `base`, `repos`, `branches`, `prs`, `features`, `resolver` |
| Bitbucket | `BitBucketService` (`bitbucket/bitbucket_service.py`) | `base`, `repos`, `branches`, `prs`, `features` |

The HTTP layer is `protocols/http_client.py` (httpx, token refresh hook). Each service class can be replaced through environment variables (for example `OPENHANDS_GITHUB_SERVICE_CLS`), which is how the enterprise build adds app-installation tokens.

## ProviderHandler

`ProviderHandler` (`integrations/provider.py`) holds the user's `provider_tokens` (`ProviderToken`: token, user id, host) and fans calls out to the right service:

| Method | Use |
|---|---|
| `get_user`, `get_repositories`, `search_repositories`, `get_branches`, `search_branches`, `get_github_installations`, `get_bitbucket_workspaces` | REST `/api/user/*` |
| `get_suggested_tasks` | Home page task suggestions |
| `get_microagents`, `get_microagent_content` | Microagent management UI |
| `verify_repo_provider` | Find which provider hosts a repository |
| `get_authenticated_git_url` | Clone URL with embedded token, used by `Runtime.clone_or_init_repo` |
| `set_event_stream_secrets` | Register tokens on the event stream for masking |
| `get_env_vars`, `expose_env_vars` | Export `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` into the sandbox |
| `check_cmd_action_for_provider_token_ref` | Detects commands that reference a token env var; the runtime then refreshes the token (`_export_latest_git_provider_tokens`) before running them |
| `is_pr_open` | Used to show PR state on conversations |

```mermaid
flowchart LR
    UI[Frontend] -->|/api/user/...| GIT[routes/git.py]
    GIT --> PH[ProviderHandler]
    AS[AgentSession] --> PH
    RT[Runtime] -->|clone, token refresh| PH
    MCP[routes/mcp.py create_pr/create_mr] --> PH
    PH --> GH[GitHubService]
    PH --> GL[GitLabService]
    PH --> BB[BitBucketService]
    GH --> API1[(GitHub REST/GraphQL)]
    GL --> API2[(GitLab API)]
    BB --> API3[(Bitbucket API)]
```

Tokens are stored in `UserSecrets` and set through `POST /api/add-git-providers`.

## Other templates and the VS Code extension

- `integrations/templates/resolver/` contains prompts used by the enterprise resolver integrations (GitHub, GitLab, Jira, Jira DC, Linear, Slack).
- `integrations/vscode/` is a VS Code extension (TypeScript) that starts the OpenHands CLI from the editor. `openhands/cli/vscode_extension.py` installs it when the CLI runs inside VS Code-based editors.
