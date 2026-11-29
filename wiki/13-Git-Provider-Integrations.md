13-Git Provider Integrations

# Git Provider Integrations

`openhands/integrations/` connects OpenHands to source-code hosting providers: **GitHub**, **GitLab** and **Bitbucket** (cloud and self-hosted). It is used to list and search repositories and branches, verify repository access before starting a conversation, build authenticated clone URLs for the sandbox, inject provider tokens into the runtime environment, discover repository microagents, generate "suggested tasks", and open pull/merge requests from the agent (through the embedded MCP server). It also contains Jinja templates for suggested-task and resolver prompts and a small VS Code extension.

Related pages: [Application and REST Routes](11.1-Application-and-REST-Routes.md) (the `/api/user/*` endpoints), [Authentication and User Context](11.3-Authentication-and-User-Context.md) (where tokens come from), [Runtime Base and Lifecycle](8.1-Runtime-Base-and-Lifecycle.md) (cloning and token export), [Microagents](7.3-Microagents.md), [MCP Integration](9-MCP-Integration.md), [Issue Resolver](14-Issue-Resolver.md), [Enterprise Server](18-Enterprise-Server.md).

## Package layout

| Path | Contents |
|------|----------|
| `openhands/integrations/provider.py` | `ProviderToken`, `CustomSecret`, type aliases `PROVIDER_TOKEN_TYPE` / `CUSTOM_SECRETS_TYPE`, and the `ProviderHandler` facade. |
| `openhands/integrations/service_types.py` | Enums (`ProviderType`, `TaskType`, `OwnerType`, `RequestMethod`), data models (`User`, `Repository`, `Branch`, `PaginatedBranchesResponse`, `Comment`, `SuggestedTask`, `CreateMicroagent`, `TokenResponse`), exceptions, `BaseGitService`, and the `GitService` / `InstallationsService` protocols. |
| `openhands/integrations/protocols/http_client.py` | `HTTPClient` ABC: shared request execution and HTTP error mapping. |
| `openhands/integrations/utils.py` | `validate_provider_token(token, base_domain)`. |
| `openhands/integrations/github/` | `GitHubService` (`github_service.py`), mixins in `service/`, GraphQL queries in `queries.py`. |
| `openhands/integrations/gitlab/` | `GitLabService` and mixins. |
| `openhands/integrations/bitbucket/` | `BitBucketService` and mixins. |
| `openhands/integrations/templates/suggested_task/` | Prompts for suggested tasks. |
| `openhands/integrations/templates/resolver/` | Prompts used by enterprise resolver integrations (GitHub, GitLab, Jira, Jira DC, Linear, Slack). |
| `openhands/integrations/vscode/` | TypeScript VS Code extension that launches the OpenHands CLI. |

## Core types

| Type | Definition |
|------|------------|
| `ProviderType` | `GITHUB='github'`, `GITLAB='gitlab'`, `BITBUCKET='bitbucket'`, `ENTERPRISE_SSO='enterprise_sso'`. |
| `ProviderToken` | Frozen model: `token: SecretStr | None`, `user_id: str | None`, `host: str | None` (custom domain for self-hosted instances). `from_value()` accepts a dict. |
| `CustomSecret` | Frozen model: `secret: SecretStr`, `description: str`. |
| `PROVIDER_TOKEN_TYPE` | `MappingProxyType[ProviderType, ProviderToken]` (immutable mapping; `ProviderHandler` rejects anything else with `TypeError`). |
| `CUSTOM_SECRETS_TYPE` | `MappingProxyType[str, CustomSecret]`. |
| `User` | `id`, `login`, `avatar_url`, `company`, `name`, `email`. |
| `Repository` | `id`, `full_name`, `git_provider`, `is_public`, `stargazers_count`, `link_header`, `pushed_at`, `owner_type`, `main_branch`. |
| `Branch` | `name`, `commit_sha`, `protected`, `last_push_date`. |
| `PaginatedBranchesResponse` | `branches`, `has_next_page`, `current_page`, `per_page`, `total_count`. |
| `SuggestedTask` | `git_provider`, `task_type: TaskType`, `repo`, `issue_number`, `title`; `get_prompt_for_task()` renders a template. |
| `TaskType` | `MERGE_CONFLICTS`, `FAILING_CHECKS`, `UNRESOLVED_COMMENTS`, `OPEN_ISSUE`, `OPEN_PR`, `CREATE_MICROAGENT`. |
| Exceptions | `AuthenticationError` (HTTP 401 in the server), `UnknownException`, `RateLimitError`, `ResourceNotFoundError`, `MicroagentParseError` - all `ValueError` subclasses. |

## Class structure

Each provider service is assembled from feature mixins over a provider-specific base that combines `BaseGitService` (generic microagent discovery) and `HTTPClient` (HTTP plumbing). The concrete class also satisfies the `GitService` protocol (and `InstallationsService` for GitHub and Bitbucket).

```mermaid
classDiagram
    class HTTPClient {
        <<abstract>>
        token
        refresh
        external_auth_id
        external_auth_token
        base_domain
        +get_latest_token()
        +_get_headers()
        +_make_request(url, params, method)
        +execute_request()
        +handle_http_status_error()
    }
    class BaseGitService {
        <<abstract>>
        +get_microagents(repository)
        +_determine_microagents_path()
        +_parse_microagent_content()
    }
    class GitHubMixinBase
    class GitLabMixinBase
    class BitBucketMixinBase
    HTTPClient <|-- GitHubMixinBase
    BaseGitService <|-- GitHubMixinBase
    HTTPClient <|-- GitLabMixinBase
    BaseGitService <|-- GitLabMixinBase
    HTTPClient <|-- BitBucketMixinBase
    BaseGitService <|-- BitBucketMixinBase
    GitHubMixinBase <|-- GitHubService : via mixins
    GitLabMixinBase <|-- GitLabService : via mixins
    BitBucketMixinBase <|-- BitBucketService : via mixins
    class ProviderHandler {
        service_class_map
        provider_tokens
        +_get_service(provider)
    }
    ProviderHandler ..> GitHubService
    ProviderHandler ..> GitLabService
    ProviderHandler ..> BitBucketService
```

### Mixins per provider

| Area | GitHub (`github/service/`) | GitLab (`gitlab/service/`) | Bitbucket (`bitbucket/service/`) |
|------|----------------------------|----------------------------|----------------------------------|
| Base | `GitHubMixinBase` (`base.py`): bearer header, `_make_request`, `execute_graphql_query`, `verify_access`, `get_user` | `GitLabMixinBase`: `_make_request`, `execute_graphql_query`, `get_user`, `_extract_project_id` | `BitBucketMixinBase`: headers (Basic for `user:app_password`, else Bearer), `_fetch_paginated_data`, `get_user`, `_parse_repository`, `get_repository_details_from_repo_name`, microagent URL helpers |
| Repos | `GitHubReposMixin`: `get_installations`, `get_paginated_repos`, `get_all_repositories`, `get_user_organizations`, `search_repositories`, `get_repository_details_from_repo_name` | `GitLabReposMixin`: `search_repositories`, `get_paginated_repos`, `get_all_repositories`, `get_repository_details_from_repo_name` | `BitBucketReposMixin`: `search_repositories`, `get_installations` (workspaces), `get_paginated_repos`, `get_all_repositories`, `get_suggested_tasks` (returns `[]`, TODO) |
| Branches | `GitHubBranchesMixin` (`branches_prs.py`): `get_branches`, `get_paginated_branches`, `search_branches` (GraphQL) | `GitLabBranchesMixin` | `BitBucketBranchesMixin` |
| PRs | `GitHubPRsMixin`: `create_pr`, `get_pr_details`, `is_pr_open` | `GitLabPRsMixin`: `create_mr`, `get_pr_details`, `is_pr_open` | `BitBucketPRsMixin`: `create_pr`, `get_pr_details`, `is_pr_open` |
| Features | `GitHubFeaturesMixin`: `get_suggested_tasks` (GraphQL), microagent URL helpers, `get_microagent_content` | `GitLabFeaturesMixin`: same | `BitBucketFeaturesMixin`: `get_microagent_content` |
| Resolver | `GitHubResolverMixin`: `get_issue_or_pr_title_and_body`, `get_issue_or_pr_comments`, `get_review_thread_comments` | `GitLabResolverMixin`: `get_issue_or_mr_title_and_body`, `get_issue_or_mr_comments`, `get_review_thread_comments` | - |

The resolver mixins are consumed by the enterprise webhook integrations (`enterprise/integrations/github/github_view.py`, `enterprise/integrations/gitlab/gitlab_view.py`).

### Base URLs and self-hosted instances

| Service | Default API | Custom `base_domain` |
|---------|-------------|----------------------|
| `GitHubService` | `https://api.github.com`, GraphQL `https://api.github.com/graphql` | `https://{domain}/api/v3` and `/api/graphql` (GitHub Enterprise Server) |
| `GitLabService` | `https://gitlab.com/api/v4`, `/api/graphql` | `https://{domain}/api/v4` (scheme kept if supplied) |
| `BitBucketService` | Bitbucket cloud API | `https://api.{domain}/2.0` |

### Pluggable service classes

Each module resolves its implementation at import time with `get_impl`:

| Variable | Env var | Default |
|----------|---------|---------|
| `GithubServiceImpl` | `OPENHANDS_GITHUB_SERVICE_CLS` | `openhands.integrations.github.github_service.GitHubService` |
| `GitLabServiceImpl` | `OPENHANDS_GITLAB_SERVICE_CLS` | `openhands.integrations.gitlab.gitlab_service.GitLabService` |
| `BitBucketServiceImpl` | `OPENHANDS_BITBUCKET_SERVICE_CLS` | `openhands.integrations.bitbucket.bitbucket_service.BitBucketService` |

The enterprise edition ships subclasses `SaaSGitHubService`, `SaaSGitLabService` and `SaaSBitBucketService` (`enterprise/integrations/*/`) intended to be plugged in through these variables (e.g. to fetch tokens from its token manager via `get_latest_token`).

## HTTP and token handling (`HTTPClient`)

- `execute_request` sends GET with query params or POST with a JSON body.
- `_make_request` (per provider) builds headers via `_get_headers()` (which calls `get_latest_token()` if no token is set), executes, and if `self.refresh` is true and the response is 401 (`_has_token_expired`), refreshes the token and retries once. It returns `(json, headers)`, keeping the `Link` header for pagination.
- `handle_http_status_error` maps 401 -> `AuthenticationError`, 404 -> `ResourceNotFoundError`, 429 -> `RateLimitError`, other -> `UnknownException`; `handle_http_error` maps transport errors to `UnknownException`.

## ProviderHandler

`ProviderHandler` (`openhands/integrations/provider.py`) is the facade used by the server, sessions and runtime. It holds the user's `provider_tokens` and creates a service per provider on demand with `_get_service(provider)`, passing `user_id`, `external_auth_id`, `external_auth_token`, `token`, `external_token_manager`, and `base_domain=token.host`.

Constructor: `ProviderHandler(provider_tokens, external_auth_id=None, external_auth_token=None, external_token_manager=False, session_api_key=None, sid=None)`. If `WEB_HOST` is set, `REFRESH_TOKEN_URL = https://{WEB_HOST}/api/refresh-tokens`.

| Method | Behavior |
|--------|----------|
| `get_user()` | First provider that returns a `User`; else `AuthenticationError`. |
| `get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)` | With `selected_provider`: paginated repos from that provider (requires `page`/`per_page`). Otherwise aggregates `get_all_repositories(sort, app_mode)` across all providers, logging per-provider failures. |
| `search_repositories(selected_provider, query, per_page, sort, order)` | Detects repository URLs (`_is_repository_url`, using default or custom host) to search public repos; aggregates or deduplicates results. |
| `search_branches(selected_provider, repository, query, per_page)` | Uses the given provider, or the provider found by `verify_repo_provider`. |
| `get_branches(repository, specified_provider, page, per_page)` | Paginated branches from the first provider that succeeds. |
| `get_suggested_tasks()` | Aggregates `SuggestedTask`s from all providers. |
| `get_github_installations()` / `get_bitbucket_workspaces()` | Installation / workspace ids for repository pickers. |
| `verify_repo_provider(repository, specified_provider)` | Returns the `Repository` from the first provider that can access it; raises `AuthenticationError('Unable to access repo ...')`. Used before starting a conversation and when cloning. |
| `get_authenticated_git_url(repo_name)` | Builds the clone URL: GitHub `https://{token}@{domain}/{repo}.git`, GitLab `https://oauth2:{token}@...`, Bitbucket `https://{user:app_password}@...` or `https://x-token-auth:{token}@...`; public `https://{domain}/{repo}.git` without a token. Domain from `PROVIDER_DOMAINS` or `token.host`. |
| `get_microagents(repository)` / `get_microagent_content(repository, file_path)` | Tries providers in order and returns the first non-empty result. |
| `is_pr_open(repository, pr_number, git_provider)` | Returns `True` if the status cannot be determined. |
| `get_env_vars(expose_secrets, providers, get_latest)` | Returns `{ProviderType: SecretStr}` or, with `expose_secrets=True`, `{'github_token': '...'}`. With `get_latest` and `REFRESH_TOKEN_URL` + `sid`, fetches fresh tokens via `_get_latest_provider_token` (GET with `X-Session-API-Key`, params `provider`, `sid`). |
| `expose_env_vars(env_secrets)` | Converts to plain strings keyed by env name. |
| `set_event_stream_secrets(event_stream, env_vars)` | Registers token values with `EventStream.set_secrets` so they are masked. |
| `get_provider_env_key(provider)` (classmethod) | `f'{provider.value}_token'.lower()`, e.g. `github_token`. |
| `check_cmd_action_for_provider_token_ref(event)` (classmethod) | Returns providers whose env key appears in a `CmdRunAction` command. |

## Data flows

### Token lifecycle

```mermaid
sequenceDiagram
    participant FE as Frontend Settings
    participant SR as POST /api/add-git-providers
    participant V as validate_provider_token
    participant SS as SecretsStore
    participant AS as AgentSession
    participant RT as Runtime
    participant PH as ProviderHandler
    FE->>SR: provider_tokens {github: {token, host}}
    SR->>V: GitHub verify_access / GitLab get_user / Bitbucket get_user
    V-->>SR: ProviderType
    SR->>SS: store UserSecrets
    Note over AS: on conversation start
    AS->>PH: get_env_vars(expose_secrets=True)
    PH-->>AS: github_token=...
    AS->>RT: runtime(env_vars, git_provider_tokens)
    RT->>PH: get_authenticated_git_url(repo)
    RT->>RT: git clone
    Note over RT: agent runs a command using $GITHUB_TOKEN
    RT->>PH: get_env_vars(get_latest=True)
    PH->>PH: GET WEB_HOST/api/refresh-tokens
    RT->>RT: add_env_vars + update masking
```

1. Users enter tokens in the frontend; `POST /api/add-git-providers` validates them with `validate_provider_token` and persists them in `UserSecrets` (see [Storage](12-Storage.md)).
2. On conversation start, `AgentSession._create_runtime` injects tokens as env vars (`github_token`, `gitlab_token`, `bitbucket_token`) and passes `git_provider_tokens` to the runtime; tokens are masked in the event stream.
3. `Runtime.__init__` (`openhands/runtime/base.py`) creates its own `ProviderHandler(external_auth_id=user_id, external_token_manager=True)`; `clone_or_init_repo` uses `get_authenticated_git_url`.
4. Before executing a `CmdRunAction` referencing a provider token, `Runtime._export_latest_git_provider_tokens` refreshes the token (SaaS) and re-exports it.

### Server routes (`openhands/server/routes/git.py`)

The `/api/user/*` router (OSS mode only) is a thin wrapper: each endpoint builds `ProviderHandler(provider_tokens, external_auth_token=access_token, external_auth_id=user_id)` from the request's `UserAuth` and calls one method (`get_repositories`, `search_repositories`, `search_branches`, `get_branches`, `get_user`, `get_suggested_tasks`, `get_github_installations` / `get_bitbucket_workspaces`, `get_microagents`, `get_microagent_content`). Missing tokens raise `AuthenticationError` (401); `UnknownException` becomes 500. Full endpoint table in [Application and REST Routes](11.1-Application-and-REST-Routes.md).

Other server uses:

- `POST /api/conversations` calls `verify_repo_provider` before creating a conversation with a repository.
- `GET /api/microagent-management/conversations` calls `is_pr_open`.
- The MCP tools `create_pr`, `create_mr`, `create_bitbucket_pr` (`openhands/server/routes/mcp.py`) instantiate the `*ServiceImpl` classes directly and record PR numbers in conversation metadata.
- `DockerNestedConversationManager` forwards tokens to nested servers via `/api/add-git-providers`.

## Repository microagents

`BaseGitService.get_microagents(repository)` provides a generic implementation built on provider hooks (`_get_cursorrules_url`, `_get_microagents_directory_url`, `_get_microagents_directory_params`, `_is_valid_microagent_file`, `_get_file_name_from_item`, `_get_file_path_from_item`):

1. Checks for a `.cursorrules` file and, if present, reports it as microagent `cursorrules`.
2. Lists `.md` files in the microagents directory chosen by `_determine_microagents_path`: `microagents/` if the repository is named `.openhands` or `openhands-config`, otherwise `.openhands/microagents/`.
3. Returns `MicroagentResponse(name, path, created_at)` entries without content.

`get_microagent_content(repository, file_path)` fetches the file and `_parse_microagent_content` uses `BaseMicroagent.load(path, file_content)` to return `MicroagentContentResponse(content, path, triggers, git_provider)`. See [Microagents](7.3-Microagents.md).

## Suggested tasks and templates

`get_suggested_tasks()` produces work items for the home screen:

- **GitHub** (`GitHubFeaturesMixin`): two GraphQL queries from `github/queries.py` (`suggested_task_pr_graphql_query`, `suggested_task_issue_graphql_query`). Open PRs authored by the user become `MERGE_CONFLICTS` (mergeable `CONFLICTING`), `FAILING_CHECKS` (status rollup `FAILURE`) or `UNRESOLVED_COMMENTS` (reviews `CHANGES_REQUESTED`/`COMMENTED`); plain open PRs are skipped. Assigned issues become `OPEN_ISSUE`.
- **GitLab** (`GitLabFeaturesMixin`): GraphQL over authored merge requests and assigned issues with analogous classification.
- **Bitbucket**: not implemented (returns `[]`).

When the user starts a conversation from a suggested task, `POST /api/conversations` calls `SuggestedTask.get_prompt_for_task()`, which loads one of `openhands/integrations/templates/suggested_task/` - `merge_conflict_prompt.j2`, `failing_checks_prompt.j2`, `unresolved_comments_prompt.j2`, `open_issue_prompt.j2` - and renders it with `issue_number`, `repo` and provider-specific terms from `get_provider_terms()` (`requestType`, `requestTypeShort`, `apiName`, `tokenEnvVar`, `ciSystem`, `ciProvider`, `requestVerb`). The conversation trigger is `ConversationTrigger.SUGGESTED_TASK`.

The `templates/resolver/` directory (`github/`, `gitlab/`, `jira/`, `jira_dc/`, `linear/`, `slack/`, `summary_prompt.j2`) holds prompts and conversation instructions used by the enterprise integrations; `enterprise/integrations/utils.py` points `OPENHANDS_RESOLVER_TEMPLATES_DIR` at it. The standalone [Issue Resolver](14-Issue-Resolver.md) has its own prompts.

## VS Code extension (`openhands/integrations/vscode/`)

A small TypeScript extension (`package.json` name `openhands-vscode`) that starts the OpenHands [CLI](15-CLI.md) in a VS Code terminal. It contributes three commands under an editor context submenu:

| Command | Action |
|---------|--------|
| `openhands.startConversation` | Runs `openhands` in a reused or new terminal. |
| `openhands.startConversationWithFileContext` | Runs `openhands --file <path>` (or `--task` with content for untitled files). |
| `openhands.startConversationWithSelectionContext` | Runs `openhands --task "<selected text>"`. |

`src/extension.ts` detects a Python virtual environment to prefix an activation command, tracks idle terminals to avoid interrupting running processes, and sanitizes task text (`buildOpenHandsCommand`). It does not use the Python integrations code.

## Extension points

| What | How |
|------|-----|
| Replace a provider service | Subclass `GitHubService` / `GitLabService` / `BitBucketService` and set `OPENHANDS_*_SERVICE_CLS`. |
| Token refresh | Override `get_latest_token()` and set `refresh = True`; or set `WEB_HOST` so `ProviderHandler` uses `/api/refresh-tokens`. |
| Add a provider | Add a `ProviderType`, implement a service satisfying `GitService`, register it in `ProviderHandler.service_class_map` and `PROVIDER_DOMAINS`, and handle it in `get_authenticated_git_url` and `validate_provider_token`. |
| New suggested-task types | Add a `TaskType`, a template under `templates/suggested_task/`, and a branch in `SuggestedTask.get_prompt_for_task`. |
